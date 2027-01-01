# BackEnd

My first Node.js servers, built during CodeTrain Africa's back-end course in March 2026.

**Each week is on its own branch.** This branch holds week 1. Use the links below for the others.

> This is learning work. I have kept the code as I first wrote it, to show my progress.

## My progress, week by week

| Week | Branch | What I built | What was new for me |
|---|---|---|---|
| 1 | [HTTP server](https://github.com/bkdandzo/BackEnd/tree/BackEnd-Week-One-Assignment) | A server using only Node's built-in `http` module | Checking the URL, setting status codes and headers, sending JSON |
| 2 | [Express server](https://github.com/bkdandzo/BackEnd/tree/Node-JS-Week-Two-Assignment) | The same idea, rebuilt with Express | Separate routes, with much less code for each one |
| 3 | [Express with pages and a form](https://github.com/bkdandzo/BackEnd/tree/Node-JS-Week-Three-Assignment) | A small website with a registration form | Serving HTML files, middleware, reading form data, and `POST`, `PUT` and `DELETE` |

## Routes

**Week 1, port 7000**

| Method | Route | Response |
|---|---|---|
| GET | `/`, `/about`, `/contact` | Text |
| GET | `/time` | The current date and time |
| GET | `/api/student` | JSON |
| GET | Anything else | 404 message |

**Week 2, port 3000**

| Method | Route | Response |
|---|---|---|
| GET | `/`, `/about`, `/contact` | Text |
| GET | `/products` | A JSON list of musical instruments |
| GET | `/api/user` | JSON |

**Week 3, port 3020**

| Method | Route | Response |
|---|---|---|
| GET | `/`, `/about.html`, `/form.html` | Web pages |
| POST | `/form` | Confirms the form was received |
| PUT | `/updated` | Confirmation message only |
| DELETE | `/deleted` | Confirmation message only |

## Built with

- Node.js
- Express 5 (weeks 2 and 3)
- Nodemon, which restarts the server when the code changes (weeks 2 and 3)

## Run it on your computer

You need [Node.js](https://nodejs.org/). Weeks 2 and 3 also need [Yarn](https://classic.yarnpkg.com/).

**Week 1**

```bash
git clone https://github.com/bkdandzo/BackEnd.git
cd BackEnd
node index.js
```

Then open `http://127.0.0.1:7000`.

**Weeks 2 and 3:** replace `BRANCH-NAME` with the branch you want.

```bash
git clone --branch BRANCH-NAME --single-branch https://github.com/bkdandzo/BackEnd.git
cd BackEnd
yarn install
yarn start
```

Then open `http://127.0.0.1:3000` for week 2 or `http://127.0.0.1:3020` for week 3.

## Current limitations

- There is no database, so nothing is saved.
- The week 3 form prints everything it receives in the terminal, including the password. Only use made-up details.
- In week 3, `/about` shows the file's location on the computer instead of the page. `/about.html` works.

## What I would do differently now

- Never log passwords, and hash them before saving
- Check form data before using it
- Use `res.sendFile` to send a page
- Save data in a database
- Add automated tests for each route

## Author

Bless Kojo Dandzo · [GitHub](https://github.com/bkdandzo)
