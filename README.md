# miniature-octo-doodle

Just an exercise to explore express, nodejs and sqlite together.

## Run

```
npm install
npm start
```

The server listens on port 3000. Posts are available at `GET http://localhost:3000/api/posts`.

## How the routes are registered

`src/bootstrap.js` scans `src/modules`. Every folder that has a `routes.js` file is mounted automatically under `/api/<folder>`. The `posts` module is mounted at `/api/posts`.

## Tests

```
npm test
```

Tests use Jest and live in `__test__`.

=)
