# JetCity Journal — 3-Week Study & Development Plan (Team of 3–4)

A compact roadmap to build **JetCity Journal**, a merged version of JetSetGo (trip planning/packing/currency/phrases + weather) and CityTrip Companion (city search + weather + activity journal with photos). Designed for **Spring Boot 3 (Java 17), Postgres + MongoDB, JWT/OAuth2, Docker, GitHub Actions, AWS EC2**.

---

## 1) Target Outcome (What “Done” Looks Like)

* Users authenticate (JWT).
* Create a **Trip** (city, dates) → fetch **live weather** for that city.
* Maintain **Packing List** per trip.
* Create **Activity entries** (date, note, city) with **photo upload** and store the temperature snapshot at creation.
* Optional utilities: **currency conversion** & **phrasebook** for the destination.
* All services **Dockerized**, runnable via **docker-compose** locally and on **EC2**.
* **OpenAPI/Swagger** docs live per service.
* **CI** (build + static checks) on PR; **CD** on tag to EC2.

> Keep scope tight. If time gets short, **drop optional utilities** first (currency/phrases).

---

## 2) Proposed Microservices (≈8)

1. **API Gateway** (Spring Cloud Gateway)

   * Routes `/auth/**`, `/trips/**`, `/journal/**`, `/media/**`, `/utility/**`, `/weather/**`, `/users/**` to proper services.
   * Central CORS/rate-limit; forwards JWT.

2. **Auth Service**

   * Endpoints: `/auth/login` (demo credentials → JWT), `/auth/introspect`.
   * Roles: `USER`, `ADMIN`. (Optional: OAuth2 Google login.)

3. **User Profile Service (Postgres)**

   * CRUD basic profile (name, avatar url, locale, preferred currency).
   * Links userId ↔ preferences used by other services.

4. **Itinerary Service (Postgres)**

   * Trips CRUD: `/trips` (city, dates, notes).
   * Packing items: `/trips/{id}/packing` CRUD.
   * Stores **WeatherSnapshot** records per trip (see #6).

5. **Journal Service (MongoDB)**

   * Activities CRUD: `/activities` (date, note, city, tripId?)
   * On create: calls Weather for temperature snapshot, stores with activity.

6. **Weather Service**

   * `/weather?city=` or `?lat=&lon=` → `{temp, summary, capturedAt}`.
   * Caches latest snapshot (short TTL) to reduce API calls; returns last snapshot on provider failure.

7. **Media Service (MongoDB GridFS)**

   * `POST /media` multipart upload → mediaId; `GET /media/{id}` download.
   * Used by Journal (photo attachments) and Profile (avatar).

8. **Utility Service**

   * `/currency/convert?from=&to=&amount=` (simple external API).
   * `/phrases/{lang}/{topic}` (static or simple external).
   * **Optional**: Drop if time is tight.

> Minimal inter-service deps: Gateway → {Auth, Users, Itinerary, Journal, Media, Weather, Utility}.
> Itinerary and Journal call **Weather**; Journal calls **Media** for uploads.

**Datastores**

* Postgres: **User Profile**, **Itinerary** (+ WeatherSnapshot table).
* MongoDB: **Journal**, **Media** (GridFS).
* In-memory/TTL cache inside **Weather** (no extra infra required).

---

## 3) Architecture & Security (Brief Analysis)

* **Boundaries** keep write models separate (Postgres for structured, Mongo for flexible media/logs).
* **JWT** protects all write endpoints; public reads allowed for limited GETs (e.g., phrases).
* **OpenAPI** per service for contracts; Gateway provides a landing API index.
* **Resilience**: Weather client uses small timeouts, basic retry, and returns cached snapshot on failure.
* **Config** via env vars & Spring profiles (`dev`, `prod`).
* **Containers**: multi-stage Dockerfiles for small runtime images.

---

## 4) 3-Week Plan (Sprints & Major Steps)

### Week 1 — Foundations & First Vertical Slice

**Goal:** skeletons, data models, auth, first end-to-end demo (Trip + Weather).

1. **Team setup & board (½ day)**

   * Create a **GitHub Project (Kanban)**: To do → In progress → In review → Done.
   * Roles (rotate weekly): **Tech Lead**, **DevOps/CI**, **DB Owner**, **Docs/QA**.
   * Repos: monorepo with folders per service (or separate repos if you prefer).

2. **Service bootstrapping (Day 1–2)**

   * Create **API Gateway**, **Auth**, **User**, **Itinerary**, **Weather**, **Journal**, **Media**, **Utility** with Spring Boot starters.
   * Add Springdoc OpenAPI UI in each service (`/swagger-ui.html`).

3. **Security baseline (Day 2)**

   * **Auth**: simple `/auth/login` that issues JWT signed with `JWT_SECRET`.
   * Other services: Resource server config, protect **POST/PUT/DELETE**; allow specific GETs.

4. **Data models (Day 2–3)**

   * Postgres: `UserProfile`, `Trip`, `PackingItem`, `WeatherSnapshot`.
   * Mongo: `Activity`, `Media` (GridFS metadata).
   * Seed minimal dev data; Flyway for Postgres.

5. **First vertical slice (Day 3–4)**

   * Create a Trip in **Itinerary**, call **Weather** to save a snapshot for the trip, read it back.
   * Swagger demonstrates the flow.

6. **Docker & compose (Day 4–5)**

   * Multi-stage Dockerfiles per service (Temurin 17 JRE).
   * `docker-compose.yml` with **postgres**, **mongo**, and all services on distinct ports.
   * Verify `docker compose up` runs everything locally.

**Deliverables (end of Week 1)**

* Running stack locally (compose).
* Auth + Trip + Weather works end-to-end.
* Swagger published for at least Auth/Itinerary/Weather.

---

### Week 2 — Journal + Media + Utilities, CI/CD

**Goal:** complete core features (activities with photos) and introduce CI/CD.

1. **Journal + Media integration (Day 1–2)**

   * Journal `POST /activities`: on create, call **Weather** for temperature; store with activity.
   * `POST /activities/{id}/photos` → upload to **Media**; Journal stores mediaId reference.
   * `GET /activities` filter by city/date/tripId.

2. **User Profile & preferences (Day 2)**

   * Simple CRUD; optional avatar upload via Media.
   * Store `preferredCurrency` for Utility.

3. **Utility service (Day 3)** *(optional if time short)*

   * Currency convert using free API.
   * Static phrases (JSON) by language/topic.

4. **CI in GitHub Actions (Day 3–4)**

   * Workflow on PR: checkout → setup-java 17 → `mvn -DskipTests package` for each service.
   * Add **Qodana/Checkstyle** step for basic code quality (optional).

5. **CD (Day 4–5)**

   * On tag `vX.Y.Z`, build & push Docker images (to Docker Hub).
   * (Alternative beginner path: build on EC2; see Week 3.)

**Deliverables (end of Week 2)**

* Activities with photo upload working locally.
* Optional currency/phrases ready.
* CI green on PR; basic CD building images on tag.

---

### Week 3 — Hardening & AWS EC2 Deployment

**Goal:** production-like run on EC2 with minimal friction.

1. **Resilience & polish (Day 1–2)**

   * Weather client: short timeouts, 1 retry, cached snapshot fallback.
   * Consistent error format (e.g., a simple `{code,message,timestamp}` JSON).
   * Actuator health endpoints exposed (readiness/liveness).

2. **Docs & runbooks (Day 2)**

   * Root **README**: architecture diagram (ASCII), env vars, quick start, demo script.
   * Per-service README: ports, endpoints, env vars.

3. **EC2 setup (Day 2–3)**

   * Ubuntu EC2 (t2.micro OK), install Docker & Compose plugin.
   * Security Group: open port **80** (and **443** if you add a reverse proxy).
   * Copy `.env` and **compose.prod.yml** (prod profiles, strong secrets).
   * **Option A:** pull images from Docker Hub and `docker compose -f compose.prod.yml up -d`.
   * **Option B (beginner):** `git clone` on EC2, build & run on the instance.

4. **Gateway exposure (Day 3–4)**

   * Expose only **Gateway** to the internet (port 80).
   * Internal services stay on the private network.

5. **Final demo script (Day 4–5)**

   * Login → Create Trip (Berlin) → Get Weather → Add Packing Items.
   * Create Activity (Museum), upload photo → see stored temperature & photo retrieval.
   * (If implemented) Currency convert “EUR → USD 100”; phrases “de/travel”.

**Deliverables (end of Week 3)**

* System running on **EC2** behind Gateway.
* Updated docs + demo checklist.
* Tag release created; pipeline archived artifacts/images.

---

## 5) Student Workflow & Roles

* **Board:** GitHub Projects (Kanban). Every PR must link to an issue.
* **Ceremonies (short):** Planning at start of each week, 10-min daily stand-ups, end-week review/retro.
* **Code reviews:** At least **one review** per PR.
* **Roles:**

  * *Tech Lead*: keeps boundaries clean, reviews contracts.
  * *DevOps*: CI/CD, Docker, EC2.
  * *DB Owner*: Postgres schemas & Flyway; Mongo collections & GridFS.
  * *Docs/QA*: Swagger accuracy, README/runbooks, manual smoke checks.

---

## 6) Acceptance/Readiness Criteria (mapped to our course criteria)

* **Architecture:** ≥8 services above; contracts exposed via OpenAPI; Gateway routes verifiable.
* **Security:** JWT enforced on all writes; roles present; secrets via env vars.
* **Data:** Postgres (trips/users/snapshots), Mongo (activities/media); Flyway migrations applied.
* **Integration/Resilience:** Weather calls have timeouts & fallback; Journal enriches activities with temperature.
* **Build & Packaging:** Maven builds; multi-stage Docker images; compose works locally.
* **CI/CD:** GitHub Actions builds on PR; tag builds images (and pushes if set up).
* **Cloud Deploy:** EC2 up with Docker; Gateway public; services reachable via Gateway paths.
* **Observability:** Actuator health/info; basic structured logs.
* **Documentation:** Root README + per-service READMEs; simple architecture diagram; demo script.
* **Team Process:** GitHub board used; PR reviews present.

> **Testing note:** keep it **lightweight**: smoke the main flows manually and (if time allows) add a couple of simple integration checks or a Postman collection. Focus on shipping a working system.

---

## 7) Suggested Folder Layout (monorepo)

```
jetcity-journal/
  gateway/
  auth-service/
  user-service/
  itinerary-service/
  journal-service/
  media-service/
  weather-service/
  utility-service/
  docker-compose.yml
  compose.prod.yml
  README.md
```

**Ports (suggested)**
Gateway: 8080 (public) • Auth: 8081 • Users: 8082 • Itinerary: 8083 • Weather: 8084 • Journal: 8085 • Media: 8086 • Utility: 8087

---

## 8) Environment Variables (example)

```
JWT_SECRET=super-long-random
POSTGRES_URL=jdbc:postgresql://postgres:5432/app
POSTGRES_USER=app
POSTGRES_PASSWORD=app
MONGO_URI=mongodb://app:app@mongo:27017
WEATHER_API_KEY=your-key
CURRENCY_API_KEY=optional
PROFILE_ACTIVE=prod|dev
```

---

## 9) First Issues to Create (copy to your board)

* Bootstrap Gateway + route stubs
* Auth: `/auth/login` → JWT
* Users: CRUD profile
* Itinerary: Trips + Packing items
* Weather: GET by city; cache & fallback
* Journal: Activities + enrich with Weather
* Media: Upload/download via GridFS
* Docker: local compose with Postgres & Mongo
* CI: GitHub Actions build
* EC2 runbook & compose.prod.yml
* Docs: Swagger review + root README + demo script

---

### Final Advice

* Deliver **one polished vertical slice** early (Trip + Weather), then expand.
* Keep **utility features optional**.
* Aim for **simplicity**: fewer endpoints, clear contracts, solid docs.
* If blocked, reduce scope rather than rushing quality.

You’re set. Share this plan in your repo as `README.md`, open the issues, and start Sprint 1.
