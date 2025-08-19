# 0) Topology (who talks to whom)

```
Client ⇄ API Gateway  →  Auth
                       →  User Profile
                       →  Itinerary
                       →  Journal
                       →  Weather
```

**Service → Service (internal only):**

* **Itinerary → Weather** (get snapshot for a trip)
* **Journal → Weather** (get temperature at activity creation)

> That’s it. No other service-to-service calls needed.

All traffic from users enters via **Gateway**. Internal calls happen on the Docker network by service name (e.g., `http://weather:8084`).

---

# 1) JWT & security model (simple + consistent)

* **Auth** issues JWT (`sub` = userId, `roles` = USER/ADMIN).
* **Gateway** just **forwards** `Authorization: Bearer …` to downstream services.
* **All services** (except Auth) are **resource servers**:

  * **Write** endpoints (POST/PUT/DELETE) require JWT.
  * Selected **read** endpoints may be public (e.g., `GET /weather?city=…`), or also protected—your call.
* For the two internal calls (**Itinerary→Weather**, **Journal→Weather**), use one of:

  * Easiest: allow `GET /weather` without auth but rate-limit at Gateway, **or**
  * Add a shared **internal token** (env var) sent as `X-Internal-Token` and validated by Weather.

---

# 2) Route map (Gateway → services)

Suggested path prefixes:

```
/auth/**          → auth:8081
/users/**         → user-profile:8082
/itinerary/**     → itinerary:8083
/journal/**       → journal:8085
/weather/**       → weather:8084
```

**Spring Cloud Gateway example (application.yml):**

```yaml
spring:
  cloud:
    gateway:
      default-filters:
        - RemoveRequestHeader=Cookie
        - DedupeResponseHeader=Access-Control-Allow-Origin Access-Control-Allow-Credentials
      routes:
        - id: auth
          uri: http://auth:8081
          predicates: [ Path=/auth/** ]
        - id: users
          uri: http://user-profile:8082
          predicates: [ Path=/users/** ]
        - id: itinerary
          uri: http://itinerary:8083
          predicates: [ Path=/itinerary/** ]
        - id: journal
          uri: http://journal:8085
          predicates: [ Path=/journal/** ]
        - id: weather
          uri: http://weather:8084
          predicates: [ Path=/weather/** ]
```

> Turn on CORS at the Gateway only (keep it strict on the services).

---

# 3) Minimal contracts (endpoints that matter)

## Auth

* `POST /auth/login` → `{ jwt }`

## User Profile (Postgres)

* `GET/PUT /users/me` (name, avatarUrl, locale, preferredCurrency)

## Itinerary (Postgres)  ⟶ **calls Weather**

* `POST/GET/PUT/DELETE /itinerary/trips`
* `GET/POST/PUT/DELETE /itinerary/trips/{id}/packing` (packing list per trip)
* `POST /itinerary/trips/{id}/weather/snapshot` → **Itinerary → Weather** then store & return snapshot

## Journal (Mongo + GridFS for photos)  ⟶ **calls Weather**

* `POST/GET/DELETE /journal/activities`
* `POST /journal/activities/{id}/photos` (multipart)
* On `POST /journal/activities` → **Journal → Weather** to enrich with `{temp, summary}` at creation

## Weather (external API wrapper + tiny cache)

* `GET /weather?city=Berlin`  or `GET /weather?lat=..&lon=..`
* Caches last result per (city or lat/lon) with TTL; returns cached on provider timeout

---

# 4) Call flows (text “diagrams”)

### A) Create trip + weather snapshot

1. Client → **Gateway** → **Itinerary**: `POST /itinerary/trips` (JWT)
2. Client → **Gateway** → **Itinerary**: `POST /itinerary/trips/{id}/weather/snapshot`
3. **Itinerary → Weather**: `GET /weather?city=…`
4. Itinerary stores snapshot in Postgres and returns it to client.

### B) Create activity with photo + embedded temp

1. Client → **Gateway** → **Journal**: `POST /journal/activities` (JWT, body has city/date)
2. **Journal → Weather**: `GET /weather?city=…` (2s timeout, 1 retry, else cached)
3. Journal saves `{ ... , weatherAtCreation }` to Mongo and returns activity
4. Client uploads photo: `POST /journal/activities/{id}/photos` (multipart) → stored in GridFS

### C) Packing list from templates (inside Itinerary)

* `POST /itinerary/trips/{id}/packing` creates items; no remote calls.

---

# 5) Docker Compose wiring (names = hostnames)

```yaml
services:
  gateway:
    image: jetcity/gateway:latest
    ports: [ "8080:8080" ]
    environment: [ JWT_PUBLIC_KEY=..., CORS_ORIGINS=... ]
    depends_on: [ auth, user-profile, itinerary, journal, weather ]

  auth:
    image: jetcity/auth:latest
    environment: [ JWT_SECRET=... ]

  user-profile:
    image: jetcity/user-profile:latest
    environment: [ SPRING_DATASOURCE_URL=jdbc:postgresql://postgres:5432/app, ... ]
    depends_on: [ postgres ]

  itinerary:
    image: jetcity/itinerary:latest
    environment:
      - SPRING_DATASOURCE_URL=jdbc:postgresql://postgres:5432/app
      - WEATHER_BASE_URL=http://weather:8084
      - INTERNAL_TOKEN=changeme
    depends_on: [ postgres, weather ]

  journal:
    image: jetcity/journal:latest
    environment:
      - SPRING_DATA_MONGODB_URI=mongodb://app:app@mongo:27017/app?authSource=admin
      - WEATHER_BASE_URL=http://weather:8084
      - INTERNAL_TOKEN=changeme
    depends_on: [ mongo, weather ]

  weather:
    image: jetcity/weather:latest
    environment:
      - WEATHER_API_KEY=...
      - INTERNAL_TOKEN=changeme

  postgres:
    image: postgres:15
    environment: [ POSTGRES_USER=app, POSTGRES_PASSWORD=app, POSTGRES_DB=app ]

  mongo:
    image: mongo:6
    environment: [ MONGO_INITDB_ROOT_USERNAME=app, MONGO_INITDB_ROOT_PASSWORD=app ]
```

---

# 6) Data hand-off & IDs

* **userId** comes from JWT (`sub`) and is persisted in Trip/Activity rows—no need to call User Profile from other services.
* **tripId** is local to Itinerary; **journal** may store `tripId` as an optional foreign key (string) for convenience (no cross-service validation necessary).
* **weatherAtCreation** is a **copy** embedded in Activity; don’t re-query Weather when reading.

---

# 7) Resilience rules (tiny but effective)

* **Weather client**: `connectTimeout=1s`, `readTimeout=2s`, **1 retry** on network errors; fallback to cache.
* **Idempotency**: For `POST /weather/snapshot` and Activity creation, accept an optional `Idempotency-Key` header; if repeated, return the first result.
* **Error shape**: uniform JSON `{timestamp, path, code, message}` across all services.

---

# 8) What *not* to connect (on purpose)

* **Services do not call User Profile** (avoid coupling).
* **Journal does not call Itinerary** to “validate trip”; keep it relaxed and client-driven.
* **No service registry (Eureka)**; Compose DNS + Gateway routing are enough.

