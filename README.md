# Node CRUD

A local Node.js, Express, and MySQL demo for listing, adding, editing, and deleting users through EJS forms.

## Set up the database

Start a local MySQL server and create a `node_crud` database with a `users` table. There is no schema or migration script in this repository. The app expects these columns:

| Column | Used for |
| --- | --- |
| `id` | Numeric primary key generated on insert; the app does not supply it. |
| `name` | User's name. |
| `email` | User's email address. |
| `phone_no` | User's phone number; use a text column to preserve formatting. |

The connection is configured directly in `app.js`, not through environment variables. Change the example credentials to match a dedicated local MySQL user with access to `node_crud`.

## Run locally

With Node.js and npm installed, run from the repository root:

```sh
npm install
node app.js
```

Open [http://localhost:3000](http://localhost:3000) for the user list. `/add` opens the creation form and `/edit/:userId` opens the edit form. This demo has no authentication and is not suitable for public deployment.
