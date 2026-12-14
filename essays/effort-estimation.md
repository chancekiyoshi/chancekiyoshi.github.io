---
layout: essay
type: essay
title: "Estimating in the Dark to Shipping with Precision: What I Learned on Mānoa Notes Exchange"
# All dates must be YYYY-MM-DD format!
date: 2026-12-13
published: true
labels:
  - Software Engineering
  - Project Management
  - Effort Estimation
  - ICS 314
---

Before building **Mānoa Notes Exchange** in ICS 314, I thought estimating how long a coding task would take was pretty straightforward—you look at the requirements, guess a couple of hours, and start building. Working through Milestones 1, 2, and 3 quickly proved me wrong. Tracking my actual hours against my initial guesses showed me how much hidden work goes into full-stack features, and how much easier estimation gets once you actually pay attention to your own habits.

## Milestone 1: Flying Blind Without Numbers

During **Milestone 1 (M1)**, I worked on getting our team guides and mockup screenshots into our docs (`#3`) and building the Privacy page (`#14`). Looking back, my biggest mistake in M1 was that I didn't log any formal time estimates or actual hours on my issues. I was too caught up in learning the Next.js, Prisma, and Bootstrap stack, figuring out linting rules (`npm run lint`), and getting used to our Git workflow. Those early tasks ended up taking way longer than I expected because of all that setup overhead, and because I didn't write down the numbers, I went into Milestone 2 with zero baseline data to gauge how fast I actually work.

## Milestone 2: Starting to Track and Finding a Rhythm

To fix that in **Milestone 2 (M2)**, I started commenting my initial estimates before writing code and logging my coding vs. non-coding hours once a task was done. Here is how all of my tracked tasks across M2 and M3 played out:

| Milestone | Issue | Task | Estimated (hrs) | Actual (hrs) | Coding / Non-Coding |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **M2** | `#31` | Admin adds semester offerings | 2.50 | 2.50 | 1.50 / 1.00 |
| **M2** | `#37` | User Guide and Developer Guide on home page | 2.00 | 1.25 | 0.50 / 0.75 |
| **M3** | `#34` | Admin adds courses | 2.00 | 2.00 | 1.50 / 0.50 |
| **M3** | `#53` | Add real study materials & remove test entries | 1.00 | 1.80 | 0.00 / 1.80 |
| **M3** | `#55` | Playwright tests for remaining pages and forms | 2.00 | 2.00 | 1.50 / 0.50 |
| **M3** | `#64` | Allow users to edit their own uploaded materials | 1.00 | 5.50 | 3.50 / 2.00 |

My two M2 tasks went in opposite directions:

* **Nailing a Full-Stack Feature (`#31`):** For *Admin adds semester offerings*, I estimated **2.5 hours** and finished in **2.5 hours** on the dot. Breaking it down into the `addOffering` server action, admin role checks, `AdminDashboard.tsx` form, and Playwright tests kept everything predictable.
* **Overestimating Docs (`#37`):** For the *User Guide and Developer Guide*, I guessed **2.0 hours** but wrapped it up in **1.25 hours**. Already having our M1 docs to build off of—and using AI to help organize and clean up the Markdown—saved me a lot of time.

## Milestone 3: Familiar Patterns vs. Hidden Complexity

By **Milestone 3 (M3)**, my estimates for tasks I had done variations of before became super accurate. Building *Admin adds courses* (`#34`) followed almost the same pattern as my M2 offerings feature, so my **2.0-hour** estimate matched my **2.0-hour** actual time. Writing *Playwright tests for the remaining pages and forms* (`#55`) also hit **2.0 hours** right on target because I already knew how our test setup and locators behaved.

Where I got tripped up in M3 was underestimating tasks that looked simple on the surface:

* **Non-Coding Tasks Still Add Up (`#53`):** Adding real study materials and cleaning out test entries involved **zero code**, so I figured **1.0 hour** would be plenty. It ended up taking **1.8 hours**. Putting together four real UH Mānoa study guides (`ICS 311`, `ICS 111`, `ENG 100`, `MATH 241`), setting Google Drive permissions, waiting on a prerequisite issue (`#48`), and double-checking the live site took almost twice as long as I planned.
* **The Biggest Surprise (`#64`):** Letting users *edit their own uploaded materials* was by far my biggest underestimate of the project. I originally guessed **1.0 hour** (45 minutes coding, 15 minutes non-coding), thinking it would just be a quick tweak to our upload form. Instead, it took **5.5 hours** (3.5 coding, 2.0 non-coding). Building a pre-filled modal on the Profile page (`MyUploadsCard`), writing the `editMaterial` server action with ownership checks (`material.uploaderId === currentUser.id`), revalidating Next.js cache paths (`/profile` and `/courses/[id]`), and fixing strict Playwright selectors so tests looked specifically inside the Uploads list turned out to be way more involved than a simple form update.

## What I'm Taking Away From This

Overall, across M2 and M3, I estimated **10.5 hours** and actually spent **15.05 hours**—and almost all of that extra time came from `#64`. 

Using AI tools definitely helped me move faster on routine work like drafting guides, scaffolding server actions, and setting up Playwright boilerplate. At the same time, AI couldn't skip the real debugging work, like tracking down cache revalidation bugs or fixing strict test locators. The biggest lesson I'm taking into future projects is to always track time from day one—even during setup—and to never treat a full-stack feature with database edits, permissions, and end-to-end tests like a quick 1-hour UI change.

---

*Note: AI assistance (Google Gemini) was used to help grammatical errors and edit the structure of this essay.*
