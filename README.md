# The Data Alchemists - club website

The website of The Data Alchemists, the data science club at MIT Manipal. An Express app serves a static front end and one JSON API that the events grid is built from.

## What is in here

- `app.js` - the Express 4 app: JSON body parsing, cookie parser, static file serving from `public/`, routers mounted at `/` and `/api`, then a 404 handler and the Jade error page.
- `bin/www` - the HTTP server launcher; the port comes from `PORT`, default 3000.
- `routes/api.js` - two endpoints. `GET /api/event-list` reads `data/events.csv` once at startup, parses it with jquery-csv into an array of arrays and drops the header row. `POST /api/contact` builds a mail from `req.body.subject` and `req.body.body` and hands it to nodemailer.
- `routes/index.js` - the home route, commented out; the static `public/index.html` is what actually serves the site.
- `routes/users.js` - the Express generator stub, unused.
- `public/index.html` - the page: home, activity grid with year filters, about, domains, social, alumni, contact.
- `public/credits.html` - the credits page listing club members.
- `public/javascripts/home.js` - highlights the current navbar link by comparing `window.scrollY` against the offsets of the about, activity and contact sections.
- `public/javascripts/activity.js` - fetches `/api/event-list` and renders one card per event, filtering on the DATE column against the 2022 / 2023 / 2024 checkboxes.
- `public/javascripts/swiper-init.js` - builds the board-member carousel with Swiper from a hardcoded list of seven names.
- `public/javascripts/boards.js` - an empty file.
- `public/activity/`, `public/people/`, `public/jpg/`, `public/png/`, `public/svg/` - event photographs, member portraits, gallery images and logos.
- `data/events.csv` - the event list: status, image, name, description, dates, location.
- `views/error.jade`, `views/index.jade`, `views/layout.jade` - the Express generator's default templates; only the error page is reachable.

## Running it

```
npm install
npm start
```

Then open http://localhost:3000.

## Two things worth knowing

- The contact form endpoint cannot send mail as committed. `generateMailOptions()` returns an empty `from` and `to`, and the route never sends a response, so a request hangs until it times out. The SMTP user is a third-party address, not a club account.
- `public/jpg/` holds full-resolution photographs - `board-transfer.jpg` in `public/activity/` alone is 23 MB - which makes the repository heavy to clone.
