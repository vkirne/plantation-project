# Project 1 — Plantation Inventory Web App (Node.js + MongoDB)

## Purpose
CRUD web app to manage plants, species, and locations. Useful for recording planting/harvest dates, notes, geolocation, and images.

## Files
- `app/Dockerfile` - container build
- `docker-compose.yml` - bring up app + mongo locally
- `k8s/app-deployment.yml` - Kubernetes deployment for app

## Local run (docker-compose)
1. Build app image (if code present):
   ```bash
   cd project1/app
   docker build -t plantation-app:local .
   ```
2. Start services:
   ```bash
   docker-compose up -d
   ```
3. Visit http://localhost:3000

## Kubernetes deploy (simple)
1. Ensure mongo service + pvc applied.
2. Replace `image: your-registry/plantation-app:latest` with your pushed image.
3. `kubectl apply -f k8s/app-deployment.yml`

