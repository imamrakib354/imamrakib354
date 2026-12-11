<div align="center">

<img src="./Banner.png" alt="Imam Hossain — Full-Stack Web Developer" width="100%">

</div>

## 👋 About Me

I'm Imam Hossain, a Full-Stack Web Developer with a Computer Science and Engineering degree from BUBT. I build web applications end to end: responsive interfaces in React and Next.js, REST APIs in Node.js and Express, and data layers on MongoDB and PostgreSQL. My projects include authentication, role-based access, Stripe payments and the business rules behind them, such as seat-limited bookings and offer negotiation.

I'm open to frontend, backend and full-stack roles, including remote positions.

## 🧭 My Web Development Journey

| Stage | What I built with it |
| --- | --- |
| **HTML, CSS & JavaScript** | The fundamentals: semantic markup, layouts and DOM scripting |
| **React & TypeScript** | Typed, reusable component interfaces |
| **Next.js** | App Router applications with server and client components and English/Dutch localization |
| **Node.js, Express & REST APIs** | A separate API for every full-stack project, organized into routes, controllers and services |
| **MongoDB & PostgreSQL** | Atomic MongoDB updates and SQL transactions with row locking |
| **Auth, authorization & payments** | Better Auth, JWT/JWKS verification, role-based access and Stripe Checkout |
| **Full-stack delivery** | Client and API deployed separately on Vercel |
| **Engineering practices** | Request validation, centralized error handling, tests and technical documentation |

## 🛠️ Technical Skills

<p>
  <img src="https://skillicons.dev/icons?i=js,ts,html,css,react,nextjs,tailwind,nodejs,express,mongodb,postgres,git,github,postman,vercel&perline=15" alt="JavaScript, TypeScript, HTML, CSS, React, Next.js, Tailwind CSS, Node.js, Express, MongoDB, PostgreSQL, Git, GitHub, Postman, Vercel">
</p>

| Category | Skills |
| --- | --- |
| **Languages** | JavaScript, TypeScript |
| **Frontend** | React, Next.js (App Router), HTML5, CSS3, next-intl, Recharts |
| **Styling & UI** | Tailwind CSS, shadcn/ui, Base UI, DaisyUI |
| **Backend** | Node.js, Express.js, REST APIs |
| **Databases** | MongoDB, PostgreSQL |
| **Auth & Authorization** | Better Auth, JWT, JWKS, bcrypt, RBAC |
| **Payments & Validation** | Stripe Checkout, Zod |
| **Tools & Deployment** | Git, GitHub, Postman, Vercel, ESLint, Prettier |

## 🚀 Featured Projects

### Huurbaken — Bilingual Property Acquisition Platform

Built from a written brief in a 24-hour company recruitment challenge. Sellers submit properties in English or Dutch, and administrators review, price and publish them.

- Seller and admin dashboards with search, filters, pagination and Recharts summaries
- Versioned offers: the API checks ownership, status and offer version in one update and rejects stale responses with HTTP 409
- Express API split into routes, controllers, services and strict Zod validation, with JWTs verified against Better Auth JWKS
- Fixed intermittent MongoDB connection failures on Vercel and covered the fix with tests

**Stack:** Next.js · TypeScript · Tailwind CSS · next-intl · Better Auth · Node.js · Express · MongoDB · Zod

[Live demo](https://huurbakenimam.vercel.app/) · [Client](https://github.com/imamrakib354/huurbaken-client) · [Server](https://github.com/imamrakib354/huurbaken-server)

### EventHive — Event Booking REST API

A backend for community events, where organizers manage events and users book tickets.

- Ticket booking and cancellation run inside PostgreSQL transactions with `SELECT … FOR UPDATE` row locks, so seats can't be oversold
- Calculates the booking price automatically and stops organizers from booking their own events
- Event updates check ownership, and total seats can't drop below tickets already sold
- JWT access tokens, a refresh-token cookie and bcrypt password hashing, with organizer and attendee roles

**Stack:** TypeScript · Node.js · Express 5 · PostgreSQL (`pg`) · JWT · bcrypt

[Live API](https://event-hive-mocha.vercel.app/) · [Repository](https://github.com/imamrakib354/EventHive-booking-platform)

### MentorLagbe — Tuition Marketplace

A marketplace where students find and apply to tuition batches, tutors manage listings and applicants, and administrators moderate the platform.

- Separate student, tutor and admin dashboards with role-based redirects
- Stripe Checkout for one-time Pro plans, verified on the server, with a unique index so a payment can't be recorded twice
- Unique indexes on applications, saved tuitions and reviews to prevent duplicates
- URL-based search and filters, and image upload from a file or a URL

**Stack:** Next.js · TypeScript · Tailwind CSS · Better Auth · Stripe · Node.js · Express · MongoDB

[Live demo](https://mentorlagbeimam.vercel.app/) · [Client](https://github.com/imamrakib354/Mentor-Lagbe-Client) · [Server](https://github.com/imamrakib354/Mentor-Lagbe-Server)

### BookNook — Community Book Sharing Platform

A community library where readers share, borrow and return books.

- Borrowing uses a conditional MongoDB update (`copies > 0` with `$inc`), so available copies can't go below zero
- JWT-protected API with owner-only edit and delete
- Protected routes that return users to the page they requested after sign-in
- Title/author search, category filters and sorting by newest, oldest or most borrowed

**Stack:** Next.js · TypeScript · Tailwind CSS · Better Auth · Node.js · Express · MongoDB

[Live demo](https://booknookimam.vercel.app/) · [Client](https://github.com/imamrakib354/book-nook-client) · [Server](https://github.com/imamrakib354/book-nook-server)

## 🌱 Currently Exploring

- Advanced JavaScript and TypeScript
- Backend architecture and scalable application design
- Database design and optimization
- Software testing
- Data structures and algorithms
- AI-assisted software development

## 📊 GitHub Activity

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=imamrakib354&theme=tokyonight&hide_border=true">
  <img src="https://streak-stats.demolab.com/?user=imamrakib354&theme=default&hide_border=true" alt="GitHub streak statistics for imamrakib354">
</picture>

<br><br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-activity-graph.vercel.app/graph?username=imamrakib354&theme=tokyo-night&hide_border=true&area=true">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=imamrakib354&theme=minimal&hide_border=true&area=true" alt="GitHub contribution activity graph for imamrakib354" width="100%">
</picture>

</div>

## 🤝 Connect With Me

<p>
  <a href="https://imamhossainportfolio.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-7C3AED?style=flat-square&logo=vercel&logoColor=white" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/imam-hossain-rakib/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://codelab.programming-hero.com/u/imam-hossain"><img src="https://img.shields.io/badge/CodeLab-1F2937?style=flat-square&logo=codeforces&logoColor=white" alt="CodeLab"></a>
  <a href="mailto:rakibimam50@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
</p>
