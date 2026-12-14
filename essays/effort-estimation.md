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

By **Milestone 3 (M3)**, my estimates for tasks I had done variations of before became super accurate. Building *Admin adds courses* (`#34`) followed almost the same pattern as my M2 offerings feature, so my **2.0-hour** estimate matched my **2.
