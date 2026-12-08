# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Study material for the course 7VBAP (back-end/front-end web development): a GitBook text plus the example source code it explains. There is no root build; the two halves are independent.

- `gitbook/` — the book content (Markdown), synced with GitBook (commit messages like `GITBOOK-102: ...` come from the GitBook UI, so expect upstream edits to land on `master`).
- `sources/` — the reference implementation the book walks through: a "favUrls" app (users save favourite URLs).
  - `sources/be-springboot/favUrls` — Spring Boot back-end (Java 23, Maven wrapper, Spring Data JPA + MariaDB, Spring Security + JJWT, ModelMapper, Lombok, Flyway migrations, actuator, AOP). Bruno API requests are in `bruno/`.
  - `sources/fe-react/fav-urls` — React + TypeScript front-end (Create React App).

## Commands

Back-end (run from `sources/be-springboot/favUrls`):
- Run: `./mvnw spring-boot:run` (port `32123`; needs MariaDB at `localhost:3306/favUrlsDB`, credentials in `application.properties`)
- Test: `./mvnw test`; single test: `./mvnw test -Dtest=AppUserTest` (or `AppUserTest#method`)

Front-end (run from `sources/fe-react/fav-urls`):
- `npm start`, `npm run build`, `npm test` (react-scripts; single test: `npm test -- url-list`)

No lint or build step exists for the book itself.

## Book structure (`gitbook/`)

- `SUMMARY.md` is the table of contents and defines GitBook's navigation. When adding, renaming or removing a page, update it too. Sections: Concepts, BE - Spring Boot, BE - .NET (stub), FE - React, FE - Angular (stub). `page-2.md`, `page-3.md` and `page-4.md` are GitBook placeholder filenames.
- `concepts/` is technology-neutral theory (architecture, microservices, security). `be-spring-boot/` and `fe-react/` are tutorials that follow the code in `sources/`, so keep the text and code snippets consistent with the matching source files.
- The book intentionally teaches layer by layer (DB -> services -> API), and says in `README.md` that real agile projects go feature by feature. Keep that framing.
- GitBook-specific syntax is used (`{% hint style="danger" %}`, `{% embed url="..." %}`). Diagrams are fenced ```` ```mermaid ```` blocks.
- Images: GitBook's own export puts files in `gitbook/.gitbook/assets/`, and existing pages reference them as `../.gitbook/assets/<name>`. Newer per-section copies live in `concepts/imgs/`, `be-spring-boot/imgs/` and `fe-react/imgs/`. `.gitbook/assets` still holds duplicates (e.g. `csrf (1).jpg`). Check which path a page uses before adding or moving images.

## Back-end conventions worth knowing

- Package root `cz.osu.vbap.favUrls`; controllers in `controllers/` (with `dto/` views and a central `ApiExceptionHandler`), plus services, JPA entities in `model/db`, and tests mirroring that layout.
- `application.properties` has dev-only secrets (DB password, JWT `app.security.privateKey`) and very short token lifetimes (access 20 s, refresh 1800 s) on purpose for demos. `ddl-auto=create-drop` is set while the book also teaches Flyway migrations.
- Authentication is JWT-based with access/refresh tokens and CSRF handling. The book covers this in `concepts/security-*.md`, `be-spring-boot/security.md` and `fe-react/security.md` / `authentication.md`.
