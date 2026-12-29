# Beta-PMS API

The API for Beta-PMS, a property management system.

## Features

- `/api/users`: accounts and login
- `/api/properties`: properties and photos
- `/api/tenants`: tenants
- `/api/leases`: leases
- `/api/maintenance`: maintenance requests
- `/api/invoices`: rent invoices

## Built with

Node.js, Express, MongoDB (Mongoose), JSON Web Tokens, Nodemailer

## Getting started

**This version does not start as it is.** `middlewares/upload.js` uses ES module syntax while the other files use CommonJS, so it needs converting first. There is also no `package.json`, so you need to create one and install the packages that the code imports.

The server reads these variables from `.env`:

| Variable | What it is for |
| --- | --- |
| `MONGO_URI` | MongoDB connection string |
| `JWT_SECRET` | Secret for signing login tokens. Use your own long random value. |
| `EMAIL_USER` | Email address that sends messages |
| `EMAIL_PASS` | Password for that address |
| `PORT` | API port (default 4000) |

Keep your `.env` file out of Git.

## Project structure

| Path | Contents |
| --- | --- |
| `controllers/` | Request handling |
| `models/` | Database models |
| `routes/` | API routes |

## Related

- [pms-main-front](https://github.com/zeruhabesha/pms-main-front): the front end
