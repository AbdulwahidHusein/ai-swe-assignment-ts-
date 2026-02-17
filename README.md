# AI Software Engineer Assignment (JS/TS)

## How to run tests locally

1. `npm install`
2. `npm test`

## How to build and run tests with Docker

1. `docker build -t assignment .`
2. `docker run assignment`

Tests run by default in the container via `CMD ["npm", "test"]`.
