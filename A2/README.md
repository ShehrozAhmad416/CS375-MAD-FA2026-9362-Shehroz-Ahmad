# A2 – Restaurant App with Backend (Node.js + Express + MongoDB)

The A1 app connected to a real REST API and database.

- **Code:** https://github.com/ShehrozAhmad416/restaurant-app-mvp (app in `src/`, server in `server/`)
- **Backend:** Express 5, Mongoose, MongoDB Atlas, JWT authentication, bcrypt password hashing,
  role-based access (customer / manager), input validation, server-side price calculation
- **Payment (Quiz 4):** JazzCash Mobile Wallet / Safepay hosted checkout, **sandbox**
  (`server/services/`, switch with `PAYMENT_GATEWAY` in `server/.env`)
- **Docs in this folder:** [`docs/SRS_v2.pdf`](docs/SRS_v2.pdf), Postman collection,
  Newman test run, sequence / deployment / state diagrams
- **YouTube demo (30 s):** _add link_
- **APK:** _add link or file_
- **Screenshots:** `screenshots/` (taken on my phone)

## Run the server
```
cd server
copy .env.example .env      (then fill MONGO_URI and JWT_SECRET)
npm install
npm run seed
npm run dev
```
