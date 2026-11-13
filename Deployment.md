# Deployment

Live URL: https://trainermart-708419697431.us-west1.run.app

The app is deployed to Google Cloud Run from `project-2-dev`.

## How it runs

- Root `Dockerfile` builds `client/`, then starts Express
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

## Local run

- Backend: `cd server` then `npm run dev`
- Frontend: `cd client` then `npm run dev`