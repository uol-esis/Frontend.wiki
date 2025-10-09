As the name suggests, the Th1nk Frontend provides a GUI for the use with the Th1nk app (also known as `the backend`). The Frontend provides a clean overview of the features provided by the backend. In order to make use of the Frontend, you first need to deploy the backend. Please refer to the [backend documentation](https://github.com/uol-esis/TH1/wiki/Deployment) for further information in that regard. This guide will only focus on how to set up the frontend given, the backend is already up and running.

> [!NOTE]
> You may combine the deployment of frontend and backend into one stack and make use of docker networking features, but this is out of scope for this guide.

## Requirements

In order to get started you need the following
- Backend up and running
  - URL:PORT
- Metabase host up and running
  - URL:PORT
- Keycloak up and running (if auth is configured with the backend)
  - OAUTH_URL
  - OAUTH_REALM (preferably `th1`)
  - OAUTH_CLIENT_ID (preferably `th1`)

## Getting started

Clone the Repository and provide the following environment variables either via `export` or via `.env`

```text
METABASE_HOST=https://viz.example.de
API_HOST=https://api.example.de
OAUTH_URL=https://auth.example.de
OAUTH_REALM=th1
OAUTH_CLIENT_ID=th1
OAUTH_ENABLED=true
```

With this done, you may simply start the frontend by running `docker compose up`.

> [!NOTE]
> The Backend is not required to be accessible via the internet. All requests done via the frontend are send to the nginx server of the frontend. API calls are then forwarded to the backend container, while the static html files are served from within the nginx server. This means, only the nginx server inside the container needs access to the backend. Putting the frontend and backend container in the same docker network could be a good measure to increase the security of the whole application.