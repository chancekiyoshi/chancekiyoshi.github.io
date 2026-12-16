---
layout: project
type: project
image: img/manoaNotesExchange.png
title: "Mānoa Notes Exchange"
date: 2026
published: true
labels:
  - Next.js
  - TypeScript
  - Prisma
  - PostgreSQL
  - React Bootstrap
  - Playwright
  - Software Engineering
summary: "A full-stack study material sharing platform for UH Mānoa students where I built admin management workflows, user upload editing, documentation, and end-to-end Playwright test coverage across three milestones."
---

<img class="img-fluid" src="../img/manoaNotesExchange.png" alt="Mānoa Notes Exchange landing page">

## Project Overview

**Mānoa Notes Exchange** is a full-stack web application built for University of Hawaiʻi at Mānoa students to share and discover course study materials. Students sign up with their `@hawaii.edu` email address, browse courses by semester and instructor, upload links to Google Drive or GitHub study guides, rate and bookmark helpful resources, and flag inappropriate entries. Administrators manage courses and semester offerings and moderate reported materials.

Our five-person team developed the platform iteratively across three milestones (M1, M2, and M3) in ICS 314 using **Next.js**, **TypeScript**, **React Bootstrap**, **Prisma**, and **PostgreSQL**, with automated **Playwright** end-to-end tests running on **GitHub Actions** and continuous deployment on **Vercel** backed by a **Neon** PostgreSQL database.

---

## My Contributions

Working within an **Issue Driven Project Management (IDPM)** workflow, I owned nine issues spanning UI mockups, server-side database actions, admin workflows, user profile features, live content curation, documentation, and automated end-to-end testing:

* **Admin Dashboard & Course/Offering Management (`#11`, `#31`, `#34`):** Built the `/admin` interface from our Milestone 1 mockup and connected it to PostgreSQL via Prisma. Implemented the `addOffering` and `addCourse` Next.js Server Actions in `src/lib/dbActions.ts` with Zod schema validation, server-side `ADMIN` role verification, inline instructor creation, and duplicate prevention. Used the live admin tools to populate core UH Mānoa courses (`ENG 100`, `ICS 111`, `ICS 211`, `MATH 241`, and `PHYS 170`) and semester offerings.
* **User Upload Editing (`#64`):** Added an **Edit** button and pre-filled **Edit Material** modal inside the *My Uploads* section on the Profile page (`MyUploadsCard`), enabling students to update titles, resource types, links, and descriptions without deleting and re-uploading. Implemented the server-side `editMaterial` action with strict ownership checks (`material.uploaderId === currentUser.id`), input validation, and cache revalidation (`revalidatePath`) for `/profile` and `/courses/[id]`.
* **Privacy Policy & Live Content Moderation (`#14`, `#53`):** Built the `/privacy` route explaining how student accounts, hashed credentials, and shared links are stored and wired it into the global footer. Created and uploaded four UH Mānoa study guides (`ICS 311`, `ICS 111`, `ENG 100`, and `MATH 241`) to the live site and used the Admin Reports queue to clean up placeholder test entries before final release.
* **End-to-End Testing with Playwright (`#11`, `#31`, `#55`, `#64`):** Authored and maintained Playwright test suites covering Admin pages and forms, Profile and Edit Profile flows, Privacy, Sign-up instructor options, and material editing permissions—ensuring `npm run lint` and GitHub Actions CI checks passed before merging each branch into `main`.
* **Team Guides & Documentation (`#3`, `#37`):** Added onboarding and development guides (`SETUP.md`, `BUILD-A-PAGE.md`, `MOCKUPS.md`) along with our Milestone 1 mockup screenshots to `docs/`, captured live Vercel demo screenshots for Milestone 2, and updated the User Guide, Developer Guide, Neon deployment instructions, and CI status badge on our project homepage and `README.md`.

---

## What I Learned

Coming into ICS 314, I was initially nervous about working on a large collaborative codebase, especially since English is not my first language and many of the full-stack tools were brand new to me. Building **Mānoa Notes Exchange** across three milestones turned that early hesitation into genuine confidence as a software engineer:

* **Full-Stack Ownership & Server-Side Security:** Working on admin forms (`#31`, `#34`) and material editing (`#64`) taught me how the frontend and backend fit together in Next.js and Prisma. More importantly, I learned that client-side form checks alone are never enough—the server must independently verify session identity, `ADMIN` roles, and record ownership (`material.uploaderId === currentUser.id`) before writing to PostgreSQL or revalidating cached pages.
* **Issue Driven Project Management & Coding Standards:** Breaking our milestones into small, well-defined GitHub issues kept all five teammates aligned without overwriting each other's work. Following strict Airbnb ESLint rules and branch-per-issue workflows made reading my teammates' pull requests and merging features into `main` much smoother.
* **Testing Real Environments & Using AI Responsibly:** Writing Playwright tests taught me how cached browser state and seeded Prisma databases behave in automated CI pipelines. Throughout the project, I used Google Gemini as a tutor—breaking down complex issue requirements into plain English and understanding unfamiliar Prisma queries and `revalidatePath` calls—while learning firsthand that automated tests still require careful manual debugging and teamwork to verify real application behavior.

---

## Links

* **Project Home Page & Documentation:** [manoa-notes-exchange.github.io](https://manoa-notes-exchange.github.io)
* **Source Code:** [github.com/manoa-notes-exchange](https://github.com/manoa-notes-exchange)
* **Live Application:** [manoa-notes-exchange.vercel.app](https://manoa-notes-exchange.vercel.app)
