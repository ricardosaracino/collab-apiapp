# Collab API

A NestJS and MongoDB API where users sign in with Azure AD to start discussions, post threaded replies, and vote on comments.

## Run locally

You need Node.js with npm and a running MongoDB instance. The configuration files below are tracked by Git. Keep your credentials out of commits.

1. Set the MongoDB URI and replace the signing-key placeholder with a randomly generated key in [constants.ts](constants.ts).

   ```ts
   export const DATABASE_CONNECTION = 'mongodb://127.0.0.1:27017/collab';
   export const JWT_SECRET_KEY = '<your-random-signing-key>';
   ```

2. For Azure AD sign-in, register `http://localhost:3000/auth/callback` as a web redirect URI. Set `tenant`, `clientID`, and `clientSecret` to your app registration's values in the [Azure AD strategy](src/auth/azure.strategy.ts).

3. From the repository root, install the dependencies and start the API.

   ```sh
   npm ci
   npm start
   ```

Check that `GET /` returns `Collab` at the [API root](http://localhost:3000/).

## Using the API

Open `http://localhost:3000/auth/login` in a browser to sign in. The callback redirects to the frontend at `http://localhost:4200` with an API access token and a refresh token.

Send `Authorization: Bearer <access-token>` with requests to `/topics`, including its comment and voting routes. Explore the endpoints and request bodies in [Swagger UI](http://localhost:3000/api).

## Tests

| Command | Purpose |
| --- | --- |
| `npm test` | Run unit tests. |
| `npm run test:e2e` | Run end-to-end tests using the configured MongoDB instance. |
| `npm run test:cov` | Run unit tests with coverage. |

The unit and end-to-end tests for the root endpoint still expect `Hello World!`. The handler returns `Collab`, so those assertions fail.

## License

[MIT License](LICENSE)
