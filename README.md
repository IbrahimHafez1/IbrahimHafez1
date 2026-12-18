<!-- Profile media lives in this repository. The header animation plays once. A static alternate is available as banner.png. -->
<div align="center">

<img src="./assets/profile/banner-motion.gif" width="760" alt="Decorative diagram of a backend request flowing through a database to a response">

# Ibrahim Hafez

**Backend Software Engineer** · Egypt · Open to remote backend roles

<a href="https://ibrahimhafez1.github.io/"><img alt="Explore my portfolio" src="https://img.shields.io/badge/Portfolio-126B65?style=for-the-badge&logoColor=white"></a>
<a href="https://ibrahimhafez1.github.io/assets/Ibrahim-Hafez-CV.pdf"><img alt="Download my CV" src="https://img.shields.io/badge/Download%20CV-37476C?style=for-the-badge&logo=readthedocs&logoColor=white"></a>
<a href="https://linkedin.com/in/ibrahim-hafez-923307254"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logoColor=white"></a>
<a href="mailto:ibrahimhafez24@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-98483A?style=for-the-badge&logo=gmail&logoColor=white"></a>
<a href="https://wa.me/201011094565"><img alt="WhatsApp" src="https://img.shields.io/badge/WhatsApp-17684D?style=for-the-badge&logo=whatsapp&logoColor=white"></a>

</div>

---

I build **TypeScript backends for multi-tenant SaaS**, with a focus on data integrity and reliability. I’m also a licensed dentist, and the appointment and follow-up workflows in my own clinic shaped how I built Intelladent. At Taqdum I owned four client backends, working with NestJS and PostgreSQL.

## Featured open source

### <img src="./assets/profile/loadwise.png" width="25" height="25" align="absmiddle" alt=""> <a href="https://github.com/loadwise-dev/loadwise">Loadwise</a>

Static analysis for JavaScript and TypeScript. I built and maintain its 488 rules, which catch issues like N+1 queries, dropped promises and unsafe transactions. It runs as a CLI, editor language server, MCP server and GitHub Action.

Its findings led to merged fixes in [Playwright](https://github.com/microsoft/playwright/pull/44451) and Outline ([batched lookups](https://github.com/outline/outline/pull/14903), [non-blocking OAuth hashing](https://github.com/outline/outline/pull/14901)).

[Repository](https://github.com/loadwise-dev/loadwise) · [Documentation](https://loadwise.mintlify.app/) · [npm package](https://www.npmjs.com/package/loadwise) · [Playwright case study](https://dev.to/ibrahimhafez1/when-a-node-cli-exits-successfully-after-its-server-fails-to-start-354e)

![Loadwise finds repeated array lookups, previews a Set-based fix, applies it, and rescans the project](https://raw.githubusercontent.com/loadwise-dev/loadwise/main/docs/assets/cli-workflow.gif)

*Loadwise in action: find an issue, preview the fix, apply it, and rescan.*

## Selected work

### <img src="./assets/profile/autodrop.png" width="25" height="25" align="absmiddle" alt=""> <a href="https://ibrahimhafez1.github.io/case-studies/auto-drop-sign-in/">Auto Drop · ~6s → under 1s sign-in</a>

I traced the delay to bcrypt verification and migrated stored hashes on successful sign-in. Returning users kept their passwords and subsequent sign-ins were faster.

### <img src="./assets/profile/intelladent.png" width="25" height="25" align="absmiddle" alt=""> <a href="https://ibrahimhafez1.github.io/#intelladent">Intelladent · Multi-tenant clinic software</a>

I built role-based clinic access, queued reminders and treatment follow-ups, and a waitlist that can fill newly available appointments. [Case study: clinic permissions](./case-studies/intelladent-clinic-access.md)

### <img src="./assets/profile/masrmart.png" width="25" height="25" align="absmiddle" alt=""> <a href="https://ibrahimhafez1.github.io/#masrmart">MasrMart · Seller payouts</a>

Order-time price snapshots preserve what buyers agreed to pay. PostgreSQL advisory locks coordinate concurrent ledger updates. [Case study: checkout prices and payouts](./case-studies/masrmart-prices-and-payouts.md)

<details>
<summary>More backend projects</summary>

- <img src="./assets/profile/simbel.svg" width="18" height="18" align="absmiddle" alt=""> **Simbel AI** — Used a unique index to prevent duplicate campaign starts and BullMQ workers to resume interrupted campaigns. [Engineering notes](https://ibrahimhafez1.github.io/#simbel)
- <img src="./assets/profile/pupilera.svg" width="18" height="18" align="absmiddle" alt=""> **Pupilera Admissions** — Indexed normalized Arabic and English school names for typo-tolerant search in PostgreSQL. [Engineering notes](https://ibrahimhafez1.github.io/#pupilera)
- <img src="./assets/profile/cooking-school.svg" width="18" height="18" align="absmiddle" alt=""> **The Cooking School** — Used a row lock to prevent two concurrent checkouts from booking the same remaining place. [Engineering notes](https://ibrahimhafez1.github.io/#cooking)
- <img src="./assets/profile/taqdum-pos.svg" width="18" height="18" align="absmiddle" alt=""> **Taqdum POS** — Built inventory, VAT, refunds, and receipt workflows for a multi-tenant point-of-sale backend.
- <img src="./assets/profile/endahqr.svg" width="18" height="18" align="absmiddle" alt=""> **EndahQR** — Built a QR-to-WhatsApp vehicle messaging backend with verified webhooks, duplicate-event handling, and durable queues.
- <img src="./assets/profile/nugttah.svg" width="18" height="18" align="absmiddle" alt=""> **Nugttah** — Designed MongoDB schemas and modernized legacy Node.js APIs for a Saudi platform. [Product](https://nugttah.com)

</details>

## Merged open-source contributions

- **NestJS: Preserved Kafka replies during shutdown.** The server drains pending replies before disconnecting the producer. [#18535](https://github.com/nestjs/nest/pull/18535)
- **Mongoose: Prevented lost writes on transaction retry.** Restored document state so a retry reissues pending inserts and updates. [#16640](https://github.com/Automattic/mongoose/pull/16640)
- **TypeORM: Preserved many-to-many links in batch saves.** An unloaded relation no longer removes existing junction rows in this case. [#12711](https://github.com/typeorm/typeorm/pull/12711)

<details>
<summary>Twenty-seven more merged fixes</summary>

**Prettier**

- [Preserve escaped spaces and non-breaking spaces in CSS attribute selectors](https://github.com/prettier/prettier/pull/20748)

**Umami**

- [Require separate events for consecutive funnel steps](https://github.com/umami-software/umami/pull/4893)

**Hoppscotch**

- [Propagate query errors when loading a collection parent tree](https://github.com/hoppscotch/hoppscotch/pull/6818)

**OpenStatus**

- [Wait for Slack incident cards to finish posting](https://github.com/openstatusHQ/openstatus/pull/3215)

**fast-csv**

- [Preserve custom CSV escapes next to quotes and when quoting is disabled](https://github.com/C2FO/fast-csv/pull/1343)

**TaskDesk**

- [Keep scheduled jobs and their saved state when tasks are merged](https://github.com/taskdeskdev/taskdesk/pull/1663)

**Logto**

- [Cap breached-password lookups at five seconds and avoid retrying a stalled password reset](https://github.com/logto-io/logto/pull/10174)
- [Keep legacy PBKDF2 password verification off the main thread](https://github.com/logto-io/logto/pull/10175)
- [Close static-file handles when the tunnel encounters a read error](https://github.com/logto-io/logto/pull/10173)

**NestJS Schedule and node-mssql**

- [Wait for active cron callbacks configured to finish during shutdown](https://github.com/nestjs/schedule/pull/2400)
- [Let prepared statements and transactions finish while the SQL Server pool closes](https://github.com/tediousjs/node-mssql/pull/1959)
- [Keep named output parameters in array-row and streamed SQL Server results](https://github.com/tediousjs/node-mssql/pull/1999)

**Mongoose**

- [Apply defaults to sibling fields when an upsert filters by a dotted path](https://github.com/Automattic/mongoose/pull/16835)
- [Include model lookup failures in bulk write results](https://github.com/Automattic/mongoose/pull/16807)
- [Handle pending async validators when a later validator fails synchronously](https://github.com/Automattic/mongoose/pull/16809)
- [Finish cursor cleanup when initialization fails or middleware skips it](https://github.com/Automattic/mongoose/pull/16612)
- [Preserve pending writes after ordered batch errors](https://github.com/Automattic/mongoose/pull/16533)
- [Wait for driver cleanup when destroying a cursor](https://github.com/Automattic/mongoose/pull/16562)
- [Surface cursor initialization errors](https://github.com/Automattic/mongoose/pull/16563)

**TypeORM**

- [Preserve custom Oracle output binds on UPDATE RETURNING](https://github.com/typeorm/typeorm/pull/13080)
- [Avoid duplicating partially selected relation columns for each eager child](https://github.com/typeorm/typeorm/pull/13007)
- [Release the query runner after failed cache removals](https://github.com/typeorm/typeorm/pull/12938)
- [Release SQL Server locks after subscriber errors](https://github.com/typeorm/typeorm/pull/12939)
- [Prevent composite-key grouping collisions](https://github.com/typeorm/typeorm/pull/12905)
- [Clean up failed connection initialization](https://github.com/typeorm/typeorm/pull/12704)
- [Release query runners on CockroachDB shutdown](https://github.com/typeorm/typeorm/pull/12891)
- [Remove stale ancestor links when moving a tree branch](https://github.com/typeorm/typeorm/pull/12907)

</details>

## Core stack

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-316C37?style=flat-square&logo=nodedotjs&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-B21A42?style=flat-square&logo=nestjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169A1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-A93125?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-176CA6?style=flat-square&logo=docker&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2A7254?style=flat-square&logo=playwright&logoColor=white)

<details>
<summary>More tools I work with</summary>

**Backend**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-316C37?style=flat-square&logo=nodedotjs&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-B21A42?style=flat-square&logo=nestjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-41444B?style=flat-square&logo=express&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-765D00?style=flat-square&logo=javascript&logoColor=white)
![hapi](https://img.shields.io/badge/hapi-90512C?style=flat-square)

**Web and APIs**

![React](https://img.shields.io/badge/React-126580?style=flat-square&logo=react&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-202020?style=flat-square&logo=nextdotjs&logoColor=white)
![GraphQL](https://img.shields.io/badge/GraphQL-A12677?style=flat-square&logo=graphql&logoColor=white)
![OpenAPI](https://img.shields.io/badge/OpenAPI-496826?style=flat-square&logo=openapiinitiative&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-315782?style=flat-square&logo=zod&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-41444B?style=flat-square&logo=socketdotio&logoColor=white)

**Data and queues**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169A1?style=flat-square&logo=postgresql&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-534733?style=flat-square&logo=mariadb&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-17684D?style=flat-square&logo=mongodb&logoColor=white)
![TypeORM](https://img.shields.io/badge/TypeORM-A63328?style=flat-square&logo=typeorm&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-394E71?style=flat-square&logo=prisma&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-A93125?style=flat-square&logo=redis&logoColor=white)
![BullMQ](https://img.shields.io/badge/BullMQ-743C65?style=flat-square)
![Mongoose](https://img.shields.io/badge/Mongoose-880000?style=flat-square&logo=mongoose&logoColor=white)
![Drizzle ORM](https://img.shields.io/badge/Drizzle%20ORM-526D26?style=flat-square&logo=drizzle&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-355D75?style=flat-square)

**Delivery and testing**

![Docker](https://img.shields.io/badge/Docker-176CA6?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-32598C?style=flat-square&logo=githubactions&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-90405E?style=flat-square&logo=jest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2A7254?style=flat-square&logo=playwright&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-AD3E28?style=flat-square&logo=prometheus&logoColor=white)
![Sentry](https://img.shields.io/badge/Sentry-463A58?style=flat-square&logo=sentry&logoColor=white)

</details>
