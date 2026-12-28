# Vercel deployment

This branch adds a Vercel Container Runtime deployment path for the existing Java 25 + Javalin application.

- `Dockerfile.vercel` builds the existing Maven application and runs it on the Vercel-provided `PORT` (defaulting to port 80).
- `App.java` binds Javalin to `0.0.0.0` and reads `PORT`, while retaining port 7070 for local runs.
- The existing HTML pages and HTTP routes are kept in the Java application.

## Important storage limitation

The application currently stores accounts and employees in `users.txt` and `employees.txt`. Vercel container instances are ephemeral and can scale down or run more than one instance. Files written inside a container are not durable shared storage. This deployment is suitable for checking the existing app's behavior, but data created on the hosted site must not be considered persistent. Use a persistent database before relying on hosted employee records or accounts.

## Deploy

Connect this repository to a Vercel project using the Container runtime. Vercel detects `Dockerfile.vercel` and builds the Java container. The Vercel Container Runtime is currently in beta and uses Fluid compute billing.
