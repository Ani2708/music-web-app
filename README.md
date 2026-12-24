# 🎵 Music Web App

A full-stack music catalogue built as a DBMS course project. It lets you browse songs, artists, albums, genres, comments and user-created playlists, all backed by a relational PostgreSQL schema.

**Live demo:** [music-web-app-1.onrender.com](https://music-web-app-zfut.onrender.com)

> The demo runs on Render's free tier, so the first load may take 30–60 seconds while the server wakes up.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Database](#database)
- [Running with Docker](#running-with-docker)
- [Deployment](#deployment)
- [Known Issues](#known-issues)
- [Future Improvements](#future-improvements)
- [Contributors](#contributors)
- [License](#license)

---

## Features

- Browse songs along with their artist, album and genre
- See the latest uploads
- Read comments on songs
- Browse playlists created by users
- View all songs by a given artist
- Delete songs, with cascading deletes that clean up related records

## Tech Stack

| Layer      | Technology                       |
| ---------- | -------------------------------- |
| Backend    | Node.js, Express 5               |
| Templating | EJS, HTML, CSS                   |
| Database   | PostgreSQL (`pg` driver)         |
| Config     | dotenv                           |
| Hosting    | Render (app), Neon (database)    |
| Tooling    | Docker, SonarQube configuration  |

## Project Structure

```
music-web-app/
├── backend/
│   ├── app.js             # Express server and routes
│   ├── db.js              # PostgreSQL connection
│   ├── views/             # EJS templates
│   └── public/            # Static assets (CSS)
├── music_system.sql       # Database schema and seed data
├── Dockerfile
├── sonar-project.properties
├── package.json
└── README.md
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) 18 or newer
- [PostgreSQL](https://www.postgresql.org/) 13 or newer

### 1. Clone the repository

```bash
git clone https://github.com/Ani2708/music-web-app.git
cd music-web-app
```

### 2. Install dependencies

```bash
npm install
```

### 3. Set up the database

```bash
psql -U postgres -c "CREATE DATABASE music_system;"
psql -U postgres -d music_system -f music_system.sql
```

### 4. Configure environment variables

Create a `.env` file in the project root (see [below](#environment-variables)).

### 5. Start the app

```bash
npm start
```

Then open [http://localhost:3000](http://localhost:3000).

## Environment Variables

Create a `.env` file in the project root:

```env
DB_USER=postgres
DB_HOST=localhost
DB_NAME=music_system
DB_PASSWORD=your_password
DB_PORT=5432
```

The `.env` file is git-ignored and should never be committed.

## Database

`music_system.sql` creates the schema and loads sample data. The data model covers:

- **Songs**, linked to an artist, an album and a genre
- **Artists**, **albums** and **genres**
- **Comments** on songs
- **Playlists** created by users, containing songs

Foreign keys use cascading deletes, so removing a song also removes its dependent rows (such as comments and playlist entries).

## Running with Docker

The repository includes a `Dockerfile`. A typical workflow:

```bash
docker build -t music-web-app .
docker run -p 3000:3000 --env-file .env music-web-app
```

When the database runs on your host machine, set `DB_HOST=host.docker.internal` in `.env`.

## Deployment

- **Application:** deployed on [Render](https://render.com/). Set the same environment variables from the table above in the Render dashboard.
- **Database:** hosted on [Neon](https://neon.tech/). Import `music_system.sql` into the Neon database and point the `DB_*` variables at its connection details.

## Known Issues

- Duplicate songs can appear because of SQL joins; this is currently handled in the backend logic.
- PostgreSQL must be set up and seeded before the app will run.

## Future Improvements

- User authentication and the ability to create or edit playlists from the UI
- Search and filtering
- Pagination for large song lists
- Automated tests

## Contributors

- Anirudh A S
- Karen P

## License

This project was created for academic purposes.
