# Living Links

A real-estate web application for browsing properties and sending enquiries, with user accounts and an admin area. The front end is a set of HTML pages under `homeverse-master/Frontend`, served by a Node.js/Express back end that talks to a MySQL database.

## Features

- Property pages (`property-1.html` to `property-5.html`) and a neighbourhood page
- Add-listing and enquiry pages
- User registration and login with bcrypt-hashed passwords and sessions
- Enquiry submission for logged-in users
- Admin login, with admin pages for the dashboard, users and enquiries
- User profile endpoint

## Built with

- HTML, CSS and vanilla JavaScript (front end)
- Node.js with Express, `express-session` and CORS (back end)
- MySQL for users, enquiries and properties
- bcrypt for password hashing

## Project structure

```text
Living_Links/
└── homeverse-master/
    ├── Backend/
    │   └── server.js        Express server and API routes
    ├── Frontend/
    │   ├── index.html       Home page
    │   ├── login.html, profile.html
    │   ├── addlisting.html, enquiry.html, neighborhood.html
    │   ├── property-1.html … property-5.html
    │   ├── admin/           Admin dashboard, users, enquiries and login pages
    │   ├── authors/         Author pages
    │   ├── css/
    │   └── js/              auth.js, admin.js, properties.js, main.js
    └── assets/
```

## Setup and run

There is no `package.json` in this repository, so install the back-end dependencies by name:

```bash
cd homeverse-master/Backend
npm init -y
npm install express mysql cors express-session bcrypt
```

Then:

1. Create a MySQL database named `living_links` with the `users`, `enquiries` and `properties` tables the queries in `server.js` expect. No SQL schema file is included, so the tables need to be created to match those queries.
2. Update the database connection and session secret in `server.js` for your machine. The values currently in the file are hard-coded for local development — change them, and do not reuse them anywhere real. The server also creates a default admin account on startup; change or remove that before deploying anywhere.
3. Start the server:

```bash
node server.js
```

4. Open `http://localhost:3000`.

## Authors

Built by Priyansh Liya with Ravi Patel, Het Patel and Meet — see the author pages in `homeverse-master/Frontend/authors/`.

Priyansh Liya — [Priyansh-0-1](https://github.com/Priyansh-0-1)
