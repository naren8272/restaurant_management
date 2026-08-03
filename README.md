# Restaurant Management App (conFusion)

A full-stack restaurant management application. The backend is a Node.js/Express REST API backed by MongoDB, and the frontend (in [frontend-main/](frontend-main/)) is a React single-page app that consumes it. The app lets visitors browse the menu, view daily specials and the leadership team, leave dish comments/ratings, save favorite dishes, and lets admins manage dishes, promotions, and leaders. Authentication supports local username/password (JWT-based) as well as Facebook login.

## Tech Stack

**Backend**
- Node.js, Express 4
- MongoDB with Mongoose (+ `mongoose-currency` for price fields)
- Passport.js — local strategy, JWT strategy, and Facebook token strategy
- Jade (Pug) view engine for a couple of server-rendered pages
- Multer for image uploads
- Runs both HTTP and HTTPS servers (self-signed cert in `bin/`) with automatic redirect to HTTPS

**Frontend** (`frontend-main/`)
- React 17, React Router
- Redux, Redux Thunk, `react-redux-form`
- Reactstrap / Bootstrap 4 for UI

## Prerequisites

- Node.js and npm
- MongoDB running locally (or update `mongoUrl` in `config.js` to point elsewhere)

### Backend

```bash
npm install
```

Update `config.js` with your own values before running in anything beyond local dev:

```js
module.exports = {
    "secretKey": "<your-jwt-secret>",
    "mongoUrl": "mongodb://localhost:27017/conFusion",
    "facebook": {
        clientId: "<your-facebook-app-id>",
        clientSecret: "<your-facebook-app-secret>"
    }
}
```

Start MongoDB, then run the server:

```bash
npm start
```

The API serves over both HTTP and HTTPS:
- HTTP: `http://localhost:3000` (redirects to HTTPS)
- HTTPS: `https://localhost:3443` (self-signed certificate — your browser will warn about this in dev)

### Frontend

```bash
cd frontend-main
yarn install   # or npm install
yarn start     # or npm start
```

The React dev server runs on `http://localhost:3000` by default (adjust `frontend-main/src/shared/baseUrl.js` to point at the API if the ports conflict with the backend).

## Notes

- `sessions/` contains file-based session store data (via `session-file-store`) — this is runtime state, not something to edit by hand.
- The `bin/` directory includes a self-signed TLS certificate and private key for local HTTPS testing only; generate your own for any real deployment.
