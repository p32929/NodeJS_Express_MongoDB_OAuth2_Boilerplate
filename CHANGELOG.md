# Changelog

What changed in NodeJS_Express_MongoDB_OAuth2_Boilerplate, newest first. It has no releases or tags, and the version in `package.json` has stayed at 1.0.0 since the start, so changes are grouped by month.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## 2026-11

### Changed

- Docs: README rewritten in plain English, with a new share and support footer and a "You might also like" row of other apps. The hire and sponsor text was removed.

## 2026-09

### Added

- Docs: a Sponsor button (Buy Me a Coffee), a paid support section and a clearer README; a contact email that pointed nowhere was fixed.

## 2021-06

### Removed

- Dependencies the boilerplate did not use.

## 2020-07

### Added

- An MIT license.
- Docs: setup steps and the users API in the README.

### Changed

- Updated dependencies.

## 2020-05

### Changed

- Updated dependencies and the supported Node.js versions.

## 2020-01

### Changed

- Updated Mongoose and fixed the packages flagged by `npm audit`.

## 2019-08

### Fixed

- Starting with a fresh database on newer Mongoose versions, and seeding it.

## 2019-07

### Changed

- Updated all dependencies.
- The first admin user is created when the app starts, instead of by a separate seed script.

## 2019-05

### Added

- A 404 page for unknown routes.

### Changed

- Simpler user model and auth: scope checks were removed, and a user can be updated by email. Clearing users keeps the admins.

## 2019-04

### Added

- First version: a Node.js REST API starter with Express, MongoDB through Mongoose, and JWT login through Passport, with a users API (login, create, list, get, update, delete), Winston logging and Pug error pages.
- An `isAdmin` check for routes only admins may use.
