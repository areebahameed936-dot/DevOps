
# Lab 10: Build and Manage Multi-Container Applications with Docker Compose

**Student Name:** Areeba Hameed  
**GitHub Username:** areebahameed936-dot  
**Execution Environment:** Ubuntu Server  

## Overview

This lab demonstrates how to build, run, and manage multi-container applications using Docker Compose. It covers fundamental Compose operations, developing with Compose Watch, connecting services (Flask + Redis), splitting configurations with `include`, running a full WordPress stack, and deploying a Node.js app with MongoDB and Mongo Express.

---

## Task Breakdown

### Task 1: Start Ubuntu and NGINX with Compose
- Created `compose.yaml` to start an Ubuntu container (`sleep infinity`) and an NGINX container.
- Mapped NGINX to host port `9000`.
- Verified connectivity from inside the Ubuntu container using `curl` and `ping`.
- Verified browser access to the NGINX welcome page at `http://<server-ip>:9000`.

**Files:** `Task1/compose.yaml`

### Task 2: Build and Run Flask with Compose
- Created a Python Flask application, `Dockerfile`, and `compose.yaml`.
- Built the image and mapped port `8000` on the host to `5000` in the container.
- Verified the message "Flask inside Docker!!" in the browser.

**Files:** `Task2/app.py`, `Task2/requirements.txt`, `Task2/Dockerfile`, `Task2/compose.yaml`

### Task 3: Update Flask Code with Compose Watch
- Added `develop.watch` to the Compose file.
- Started the service with `docker compose up --watch`.
- Updated `app.py` while the container was running and verified the change synced automatically.

**Files:** `Task3/app.py`, `Task3/requirements.txt`, `Task3/Dockerfile`, `Task3/compose.yaml`

### Task 4: Count Page Visits with Flask and Redis
- Updated the Flask app to increment a visit counter in Redis on each page load.
- Added a Redis service to the Compose file.
- Verified the counter incremented correctly in the browser.

**Files:** `Task4/app.py`, `Task4/requirements.txt`, `Task4/Dockerfile`, `Task4/compose.yaml`

### Task 5: Split Flask and Redis into Two Compose Files
- Split the configuration into `infra.yaml` (Redis) and `compose.yaml` (Flask).
- Used the `include` directive in `compose.yaml` to load the Redis service.
- Verified the counter functionality remained intact.

**Files:** `Task5/app.py`, `Task5/requirements.txt`, `Task5/Dockerfile`, `Task5/infra.yaml`, `Task5/compose.yaml`

### Task 6: Run WordPress and MariaDB with Compose
- Created a Compose file with WordPress and MariaDB services.
- Configured named volumes (`db_data`, `wp_data`) for persistence.
- Completed the WordPress installation in the browser and captured the dashboard.
- Cleaned up with `docker compose down -v`.

**Files:** `Task6/compose.yaml`

### Task 7: Run the Node.js App with MongoDB and Mongo Express
- Cloned the `staging` branch of the provided Node.js app repository.
- Started the `my-app`, `mongodb`, and `mongo-express` services.
- Verified Mongo Express on port `8080` and the profile page on port `3000`.
- Inspected logs and cleaned up with `docker compose down -v`.

**Files:** Cloned separately into `~/nodejs-app-staging` (screenshots included in `screenshots/`)

---

## Screenshots

All 25 required screenshots are located in the `screenshots/` directory:

- `task1_compose_yaml.png`
- `task1_compose_ps.png`
- `task1_nginx_curl.png`
- `task1_nginx_ping.png`
- `task1_nginx_webpage.png`
- `task2_compose_ps.png`
- `task2_flask_webpage.png`
- `task2_compose_down.png`
- `task3_compose_watch.png`
- `task3_flask_updated_page.png`
- `task4_compose_ps.png`
- `task4_counter_first_visit.png`
- `task4_counter_after_refresh.png`
- `task4_compose_down.png`
- `task5_compose_files.png`
- `task5_counter_page.png`
- `task5_compose_down.png`
- `task6_compose_ps.png`
- `task6_wordpress_dashboard.png`
- `task6_compose_down_volumes.png`
- `task7_mongo_express_webpage.png`
- `task7_profile_webpage.png`
- `task7_compose_ps.png`
- `task7_compose_logs.png`
- `task7_compose_down_volumes.png`

---

## Solution Document

The full solution, including all screenshots and captions, is available in `Lab10_Solution.pdf`.
