# Deployment

The app is deployed to Google Cloud Run from the `project-2-dev` branch.

## Live URL

https://trainermart-708419697431.us-west1.run.app

## How it runs

- `Dockerfile` builds the Vite app, then starts Express
- Express serves the production build and the `/api` routes
- Cloud Run sets `PORT` (8080)
- HashRouter is used so client routes work on refresh

## Required environment variables

- `MONGODB_URI`
- `MONGODB_DB`
- `SESSION_SECRET`
- `NODE_ENV=production`

## Atlas

Cloud Run needs Atlas Network Access to allow its traffic.
For this project, allow `0.0.0.0/0`.