As the name suggests, the Th1nk Frontend provides a GUI for the use with the Th1nk app (also known as `the backend`). The Frontend provides a clean overview of all the features provided by the backend. In order to make use of the Frontend, you first need to deploy the backend. Please refer to the [backend documentation](https://github.com/uol-esis/TH1/wiki/Deployment) for further information in that regard. This guide will only focus on how to set up the frontend given, the backend is already up and running.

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
  - OAUTH_REALM
  - OAUTH_CLIENT_ID

## Getting started

Clone the Repository and provide the following environment variables either via `export` or via `.env`

```text
METABASE_HOST=https://viz.example.de
API_HOST=https://api.example.de
OAUTH_URL=https://auth.example.de
OAUTH_REALM=th1nk
OAUTH_CLIENT_ID=th1nk
OAUTH_ENABLED=true
```