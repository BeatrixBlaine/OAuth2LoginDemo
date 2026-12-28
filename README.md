\# OAuth2LoginDemo



A small Spring Boot app for learning how Spring Security handles \*\*OAuth2 / social login\*\*.

A visitor can sign in with \*\*GitHub\*\*, \*\*Facebook\*\*, or a classic \*\*username and password form\*\*,

then reach a protected page.



\## What I'm implementing



\- \*\*OAuth2 Login (Authorization Code flow)\*\*: the app acts as an OAuth2 \*client\*. It redirects

&#x20; the user to GitHub or Facebook, then receives the authorization code and exchanges it for the user's identity.

\- \*\*Form login\*\* next to social login on one auto-generated login page, with an in-memory user from `application.properties`.

\- \*\*Route protection\*\*: `/secure` requires authentication, everything else is public

&#x20; (`authorizeHttpRequests` in `SecurityConfig`).

\- \*\*Two kinds of principal\*\*: `SecureController` receives `Authentication` and tells apart

&#x20; `UsernamePasswordAuthenticationToken` (form login) from `OAuth2AuthenticationToken` (social login).

\- \*\*Provider setup two ways\*\*:

&#x20; - Config: `spring.security.oauth2.client.registration.\*` properties (active).

&#x20; - Code: a `ClientRegistrationRepository` bean using `CommonOAuth2Provider` (commented out, kept for reference).

\- \*\*Secrets from the environment\*\*: client ids and secrets are read from env variables, never committed.



\## Stack



Java 25 · Spring Boot 4.2.1 · Maven · `spring-boot-starter-security`,

`-security-oauth2-client`, `-webmvc` (authorization-server and resource-server starters are included for the next steps).



\## How it works



```

Browser → GET /secure → not authenticated → redirect to /login

&#x20;       → "GitHub" / "Facebook" / form

&#x20;       → provider login + consent → redirect back with ?code=...

&#x20;       → Spring exchanges the code for a token and loads the user

&#x20;       → session created → /secure

```



\## Run it



1\. Register an OAuth app at GitHub (Developer settings → OAuth Apps) and at Facebook (Meta for Developers).

&#x20;  Callback URL: `http://localhost:8080/login/oauth2/code/{github|facebook}`

2\. Set the environment variables:

&#x20;  `GITHUB\_CLIENT\_ID`, `GITHUB\_CLIENT\_SECRET`, `FACEBOOK\_CLIENT\_ID`, `FACEBOOK\_CLIENT\_SECRET`

3\. `./mvnw spring-boot:run`

4\. Open `http://localhost:8080/secure`



Form login (demo only): `icad` / `12345`.



\## Roadmap



\- Return the logged-in user's name and email on `/secure` instead of the placeholder page

\- Link social accounts to a local user table

\- Turn the app into a resource server (JWT) and then an authorization server

\- Remove the demo password and the `TRACE` security logging before any real deployment

