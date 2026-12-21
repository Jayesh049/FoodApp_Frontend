# FoodApp meal plan storefront

Browse vegetarian meal plans, inspect a dish and build a cart in React. The browser shows an estimate. The [Express API](https://github.com/Jayesh049/FoodApp_Backend) calculates the amount charged and records payment confirmation.

[Demo](https://foodapp-frontend-z1zg.onrender.com/) · [Project origins](docs/BUILT_VS_TEMPLATE.md) · [Architecture](docs/ARCHITECTURE.md) · [CI workflow](.github/workflows/ci.yml)

![FoodApp storefront with vegetarian meal plans](screenshots/live-home.png)

## Follow a booking

```mermaid
flowchart TD
    Page["Plan details"] --> Cart["Cart provider"]
    Cart --> Gate{"Signed in?"}
    Gate -->|No| Login["Sign in"]
    Login --> Cart
    Gate -->|Yes| Booking["Booking page"]
    Booking --> API["Express API"]
    API --> RP["Razorpay checkout"]
    RP --> API
    API --> Status["Booking status"]
```

- [App.tsx](src/App.tsx) defines lazy routes, layout wrappers and access guards. Users can browse plans before signing in. An administrator can manage plans, sections and suggestion settings.
- The [cart provider](src/Components/Cart/CartProvider.tsx) holds the current selection. The API uses its own prices and discounts during booking.
- The [API client](src/utils/apiClient.ts) sends cookies with requests and adds the CSRF header when a token is available. [Admin navigation](src/Components/Auth/RequireAdmin.tsx) redirects users without the role. The server enforces access.
- Use the [API payment notes](https://github.com/Jayesh049/FoodApp_Backend/blob/main/docs/PAYMENTS.md) to understand retries. A success screen by itself cannot verify settlement.

![Meal plan detail and displayed price](screenshots/live-plan.png)

## Local setup

Use Node.js and npm. Start the [API](https://github.com/Jayesh049/FoodApp_Backend) against a disposable local database with synthetic plans. Set its `FRONTEND_URL` to `http://localhost:3001`. From the root of this client repository, run the following commands.

```sh
npm ci
npm start
```

Visit [the local storefront](http://localhost:3001/). [Vite](vite.config.ts) requires port 3001 to be free. The [API base](src/utils/apiBase.ts) defaults to `http://localhost:3000`. Set `VITE_API_ORIGIN` before starting or building to change the API origin. The local development proxy for uploaded images points to port 3000. Never place private keys in browser configuration.

## Verify a change

```sh
npm run typecheck
npm run build
```

The build runs TypeScript checks and writes the static site to `build/`. CI runs the build. For browser checks, keep the client and API running locally. In a second terminal, install Chromium and run a focused smoke test.

```sh
npm run test:e2e:install
npm run test:e2e -- e2e/smoke.spec.js
```

Read the [test specifications](e2e) before using `npm run test:e2e` for the whole suite. Some flows need seeded data or an account. Use a disposable local environment and payment test mode. The current `npm test` script prints a migration message and exits successfully without running tests.

## Contributing

Include the route, reproduction steps and a narrow test for each behavioral change. For UI changes add a keyboard walkthrough and desktop and mobile screenshots using sample data. Check the empty state and the API failure state as well as a successful request.

[Deployment](docs/DEPLOY.md) · [Accessibility checks](docs/LIGHTHOUSE_AXE.md) · [Threat model](docs/THREAT_MODEL.md) · [MIT license](LICENSE)
