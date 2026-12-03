# Raju Kaif MD V4 — Heroku Deployment

## 1. Create / prepare the Heroku app

- Create a Heroku app.
- Connect the GitHub repository or deploy this V4 ZIP from your local Git repository.
- Use the Node.js buildpack.
- The included `Procfile` starts the bot with `npm start`.
- Choose the paid **Basic** dyno and scale the `web` process to **1**.

## 2. Set Config Vars

In Heroku → Settings → Config Vars, set:

| Key | Value |
| --- | --- |
| `MONGODB_URI` | Your MongoDB Atlas connection URI |
| `SESSION_ID` | `rajukaifmdv4` |
| `OWNER_NUMBER` | Your WhatsApp number with country code, digits only (example format: `923xxxxxxxxx`) |
| `DASHBOARD_USER` | A dashboard username, e.g. `admin` |
| `DASHBOARD_PASSWORD` | A long, unique password |
| `NODE_ENV` | `production` |

Do not paste your MongoDB URI or dashboard password into public GitHub files or share them in screenshots.

## 3. Connect WhatsApp

- Open `https://YOUR-APP-NAME.herokuapp.com`.
- Sign in using `DASHBOARD_USER` and `DASHBOARD_PASSWORD`.
- Scan the QR code using WhatsApp → Linked devices.
- Wait until the dashboard shows Connected.

## 4. Configure forwarding

- Add the bot account to every source and target group.
- In each group, send `.jid` to get that group's JID, or send `.gjids` to list groups the bot can see.
- In the dashboard, enable Global Auto Forward.
- Turn Pictures, Videos, and Documents ON.
- Keep Audios and Text OFF.
- Add all source group JIDs in Source JIDs, comma-separated.
- Add all destination group JIDs in Target JIDs, comma-separated.
- Save Configuration.

## 5. Important uptime and session notes

- MongoDB is required on Heroku because dyno filesystems are temporary.
- Keep the same `SESSION_ID` across deployments so the bot reads the same MongoDB auth records.
- A Basic dyno helps keep the web process running, but no hosting provider can guarantee uninterrupted 24/7 connectivity. WhatsApp, MongoDB, Heroku maintenance, and network interruptions can still cause downtime.
- Do not deploy multiple active dynos using the same WhatsApp session. Run one `web` dyno for this session.
- `/ping` is intentionally public for platform health checks; the dashboard and its APIs are password-protected.
