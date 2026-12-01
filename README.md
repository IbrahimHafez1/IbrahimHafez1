<div align="center">

# Ibrahim Hafez

**Backend Software Engineer** · Egypt · Open to remote backend roles

<a href="https://ibrahimhafez.pages.dev/"><img alt="Explore my portfolio" src="https://img.shields.io/badge/Portfolio-126B65?style=for-the-badge&logoColor=white"></a>
<a href="https://ibrahimhafez.pages.dev/assets/Ibrahim-Hafez-CV.pdf"><img alt="Download my CV" src="https://img.shields.io/badge/Download%20CV-37476C?style=for-the-badge&logo=readthedocs&logoColor=white"></a>
<a href="https://linkedin.com/in/ibrahim-hafez-923307254"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logoColor=white"></a>
<a href="mailto:ibrahimhafez24@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-98483A?style=for-the-badge&logo=gmail&logoColor=white"></a>
<a href="https://wa.me/201011094565"><img alt="WhatsApp" src="https://img.shields.io/badge/WhatsApp-17684D?style=for-the-badge&logo=whatsapp&logoColor=white"></a>

</div>

---

## About

I build backends in TypeScript, NestJS, and PostgreSQL. At Taqdum I owned four client backends. I’m also a licensed dentist, and the appointment and follow-up workflows in my own clinic shaped how I built Intelladent.

## Open-source project

**[Loadwise](https://github.com/IbrahimHafez1/loadwise)** · Static analysis for JavaScript and TypeScript

I maintain a CLI that catches issues such as N+1 queries and dropped promises in application code. [Try it from npm](https://www.npmjs.com/package/loadwise) or [read the Playwright case study](https://dev.to/ibrahimhafez1/when-a-node-cli-exits-successfully-after-its-server-fails-to-start-354e).

## Selected work

**Auto Drop · Sign-in from ~6 seconds to under 1 second**

I traced the delay to bcrypt password verification. After a successful sign-in, the backend migrated the stored hash so returning users kept their passwords and subsequent sign-ins were faster. [Read the case study →](https://ibrahimhafez.pages.dev/case-studies/auto-drop-sign-in/)

**Intelladent · Managing access across clinics**

I built a multi-tenant dental platform with role-based permissions. Background jobs handle reminders and treatment follow-ups, and the waitlist can fill an appointment when a slot opens. [Explore Intelladent →](https://ibrahimhafez.pages.dev/#intelladent)

**MasrMart · Protecting seller payouts**

Order-time price snapshots preserve the amount a buyer agreed to pay. PostgreSQL advisory locks coordinate concurrent ledger updates. [Explore MasrMart →](https://ibrahimhafez.pages.dev/#masrmart)

<details>
<summary>More backend projects</summary>

- **Simbel AI** — Used a unique index to prevent duplicate campaign starts and BullMQ workers to resume interrupted campaigns. [Engineering notes](https://ibrahimhafez.pages.dev/#simbel)
- **Pupilera Admissions** — Indexed normalized Arabic and English school names for typo-tolerant search in PostgreSQL. [Engineering notes](https://ibrahimhafez.pages.dev/#pupilera)
- **The Cooking School** — Used a row lock to prevent two concurrent checkouts from booking the same remaining place. [Engineering notes](https://ibrahimhafez.pages.dev/#cooking)
- **Taqdum POS** — Built inventory, VAT, refunds, and receipt workflows for a multi-tenant point-of-sale backend.
- **EndahQR** — Built a QR-to-WhatsApp vehicle messaging backend with verified webhooks, duplicate-event handling, and durable queues.
- **Nugttah** — Designed MongoDB schemas and modernized legacy Node.js APIs for a Saudi platform. [Product](https://nugttah.com)

</details>

## Merged open-source contributions

I’ve contributed 15 merged fixes across five repositories. Three examples show how ordinary backend operations can lose data.

- **NestJS** could disconnect its Kafka producer while replies were still being serialized or sent. I made shutdown drain those replies and added a regression test against a real broker. [Review the fix · #18535](https://github.com/nestjs/nest/pull/18535)
- **Mongoose** could lose pending writes when MongoDB retried a transaction after a transient commit error. I restored document state so the retry sends the inserts and updates again. [Review the fix · #16640](https://github.com/Automattic/mongoose/pull/16640)
- **TypeORM** could delete many-to-many links during a batch save when the relation hadn’t been loaded. I fixed the regression and added a test for that case. [Review the fix · #12711](https://github.com/typeorm/typeorm/pull/12711)

<details>
<summary>Twelve more merged fixes</summary>

**NestJS Schedule and node-mssql**

- [Wait for active cron callbacks configured to finish during shutdown](https://github.com/nestjs/schedule/pull/2400)
- [Let prepared statements and transactions finish while the SQL Server pool closes](https://github.com/tediousjs/node-mssql/pull/1959)

**Mongoose**

- [Finish cursor cleanup when initialization fails or middleware skips it](https://github.com/Automattic/mongoose/pull/16612)
- [Preserve pending writes after ordered batch errors](https://github.com/Automattic/mongoose/pull/16533)
- [Wait for driver cleanup when destroying a cursor](https://github.com/Automattic/mongoose/pull/16562)
- [Surface cursor initialization errors](https://github.com/Automattic/mongoose/pull/16563)

**TypeORM**

- [Release the query runner after failed cache removals](https://github.com/typeorm/typeorm/pull/12938)
- [Release SQL Server locks after subscriber errors](https://github.com/typeorm/typeorm/pull/12939)
- [Prevent composite-key grouping collisions](https://github.com/typeorm/typeorm/pull/12905)
- [Clean up failed connection initialization](https://github.com/typeorm/typeorm/pull/12704)
- [Release query runners on CockroachDB shutdown](https://github.com/typeorm/typeorm/pull/12891)
- [Remove stale ancestor links when moving a tree branch](https://github.com/typeorm/typeorm/pull/12907)

</details>

## Tools I work with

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
