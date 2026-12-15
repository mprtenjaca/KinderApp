<h1 align="center">KinderApp</h1>

<p align="center">
  <b>A web app that connects a kindergarten with parents.</b><br>
  My final degree project, built on the MERN stack.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white" alt="MongoDB">
  <img src="https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white" alt="Express">
  <img src="https://img.shields.io/badge/React-17-61DAFB?logo=react&logoColor=black" alt="React 17">
  <img src="https://img.shields.io/badge/Node.js-server-339933?logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/year-2021-lightgrey" alt="2021">
</p>

---

## Features

- **Accounts** for parents, with validation on the form and on the server, and JWT access and refresh tokens.
- **Children:** a parent adds a profile for each child. The API can also list a parent's children.
- **Profile** that can be edited, with a photo.
- **An API for posts** with pictures, likes and saved posts. Its screens are not finished.

## How it fits together

```mermaid
flowchart LR
  C[React client<br>Redux] -- REST /api --> S[Express server]
  S -- JWT check --> S
  S --> M[(MongoDB)]
  C -- photos --> CL[Cloudinary]
```

## Tech stack

| Part | Tools |
|---|---|
| Client | React 17, React Router 5, Redux with redux-thunk, axios |
| Server | Node.js, Express, Mongoose, bcrypt, jsonwebtoken |

## Getting started

You need Node.js and a MongoDB database.

**1. Server.** Put your own values into `server/.env`:

```env
MONGODB_URL=mongodb://localhost:27017/kinderapp
ACCESS_TOKEN_SECRET=a-long-random-string
REFRESH_TOKEN_SECRET=another-long-random-string
```

```bash
cd server
npm install
npm start            # http://localhost:5000
```

**2. Client**, in a second terminal:

```bash
cd client
npm install
npm start            # http://localhost:3000
```

Photos are uploaded to Cloudinary; set your own account in `client/src/utils/imageUpload.js`.

## Project structure

```
client/src/pages/        home, sign-in, registration, profile
client/src/components/   header, menu, alerts, child and profile forms
client/src/redux/        actions and reducers
server/controllers/      accounts, users, children, posts
server/models/           user, parent, child, post
```

## Status

A finished study project from 2021, no longer developed.
