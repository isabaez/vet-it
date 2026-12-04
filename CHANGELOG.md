# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); releases are named by the date they reached production,
and each entry says why the change was made.

## [Unreleased]

## [2021-02-11]

### Changed

- The database moves from mLab to MongoDB Atlas, connecting with Mongoose's new URL parser and unified topology; the MongoDB shell and server binaries are committed in `bin/` (3247878)
- Dependencies are locked with `npm-shrinkwrap.json` instead of `package-lock.json` (3247878, a477dbc)

## [2020-06-24]

### Changed

- `seed.js` reads the connection string in `mlab` from `.env` and logs whether it connected, and `routes/index.js` loads `.env` as well (15d602a, d60d73a)

## [2019-03-06]

### Changed

- The Node.js engine pin moves from 4.4.3 to 11.11.0 (ffe6322)

## [2019-03-05]

### Changed

- `npm start` runs `bin/www` instead of `app.js` (dbf98fe)

## [2019-03-04]

### Added

- Veterans sign up with email, Facebook or LinkedIn, verify their account by email, and keep a profile with their service background (dfc8ea1)
- Company, interview and education reviews with star ratings, pay and feedback, shown on each company or school profile (dfc8ea1)
- Questions and replies on company profiles, upvotes, and following companies and schools from a personal dashboard (dfc8ea1)
- Companies and schools claim their profiles and post job openings and programs (dfc8ea1)
- Search and A–Z browsing of companies and schools, plus FAQ, feedback, terms of use and cookie policy pages (dfc8ea1)

### Changed

- Configuration loads from a `.env` file through `dotenv`, and the database connection string is read from `mlab` (6d75b87, ccb04af, 10bca07, 6a4d95a)

### Security

- Dependencies are updated after `npm audit`: `debug` to 2.6.9 or later, Express to 4.16, Mongoose to 5, hbs to 4 and others (9bb20f3, 6ebb268, 02257f7)
