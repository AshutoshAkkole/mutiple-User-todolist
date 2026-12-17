# Shared To-do Lists (MERN)

A to-do app where lists are shared between users. Create a card, share it with other usernames, and everyone on it can add tasks and tick them off. Each task remembers who created it and who changed it last.

## Features

- Sign up, log in and log out (Passport local strategy)
- Sessions stored in MongoDB, so logins survive a server restart
- Create a card and share it with other users
- Add tasks to a card and mark them done
- Tracks `whoCreated` and `whoUpdatedLast` on every task

## Stack

**Frontend:** React · **Backend:** Node.js, Express, Passport, express-session · **Database:** MongoDB (Mongoose, connect-mongo)

## Run it

Backend (port 3001):

```bash
cd Nodejs
npm install
# create .env with:
#   URL=<your MongoDB connection string>
#   secret=<any long random string>
node server.js
```

Frontend (port 3000):

```bash
cd front-end
npm install
npm start
```

## API

| Route | Method | What it does |
|---|---|---|
| `/register` | POST | sign up |
| `/` | POST | log in |
| `/logout` | GET | log out |
| `/creatCard` | POST | create a card and share it |
| `/getCardIds` | GET | cards visible to the user |
| `/getOneCard` | POST | one card with its tasks |
| `/addTask` | POST | add a task to a card |
| `/updateTaskStatus` | POST | mark a task done or not done |
