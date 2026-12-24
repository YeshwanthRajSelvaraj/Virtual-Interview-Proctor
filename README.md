# Interview event and reporting API

A Node.js backend for recording interview events and generating summaries. Use Node.js 20+ and npm. The repository provides an API and a small status page. It does not include a camera-based detector.

## Run locally

```sh
git clone https://github.com/YeshwanthRajSelvaraj/Virtual-Interview-Proctor.git
cd Virtual-Interview-Proctor
npm ci
npm start
```

Open [localhost:3000](http://localhost:3000). Check that [the interview list](http://localhost:3000/api/interviews) returns an empty array before events arrive.

## Runtime architecture

```mermaid
flowchart LR
    Client[Consenting test client] -->|HTTP| App[Express]
    Client -->|Events| IO[Socket.IO]
    App --> Data[In-memory interviews]
    IO --> Data
    Data --> Reports[JSON and CSV reports]
    App -->|Multer| Disk[Local uploads]
```

`app.js` registers the active handlers. The separate Mongoose schema and router drafts in `interview.js`, `api.js` and `reports.js` are not mounted. MongoDB is unnecessary for this entry point.

## Local development only

Use synthetic events and no personal recordings. There is no access control for reports. Restarting clears interview metadata, while uploaded files remain in `uploads/`. API clients supply focus and detection events. Those signals are not proof of misconduct.

---

If you find this project useful, please consider giving it a ⭐ star!
