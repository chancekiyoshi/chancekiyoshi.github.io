---
layout: essay
type: essay
title: "Not Starting From Scratch: How Practice Reps and Design Patterns Solve Recurring Problems"
date: 2026-12-03
published: true
labels:
  - Software Engineering
  - Design Patterns
  - Web Development
summary: "Just like coding camps and tutorials turn tough coursework into repeatable workflows, software design patterns give developers battle-tested blueprints for building reliable applications."
---

<img width="650px" class="rounded mx-auto d-block" src="../img/design-patterns-diagram.jpg" alt="Diagram illustrating MVC, Observer, Singleton, and Composite design patterns">

## The First Day of a Tough Class

Walking into an upper-division computer science class for the first time can feel overwhelming. You go over the syllabus, see unfamiliar terms everywhere, and wonder how you're going to survive the semester. There isn't a magic cheat sheet on day one with all the answers. Instead, you get through it by working through code tutorials, pushing through coding camps, and doing hours of homework and practice problems until the patterns finally click.

In software engineering, **design patterns** come from that exact same process. Even when you are building a new team project on a tight deadline, you still run into the same problems developers deal with every day—like managing app state, handling database connections, and keeping the user interface separate from backend logic. Instead of making up a messy fix from scratch under pressure, developers use design patterns: proven, reusable blueprints built from years of real-world practice.

## Why Blueprints Beat Improvisation

Think about the difference between frantically Googling syntax at 2:00 AM during a coding camp versus using a practice template you've already mastered through repetition. Both might get a single assignment to pass, but only one gives you a reliable way to build bigger projects under pressure.

Writing code without clear patterns often leads to that same 2:00 AM mess—tangled files where changing one button accidentally breaks a database query somewhere else. Design patterns, first popularized in the 1994 "Gang of Four" book *Design Patterns: Elements of Reusable Object-Oriented Software*, keep your codebase organized in two main ways:

1. **They are adaptable frameworks, not copy-paste snippets:** Just like a coding tutorial teaches you *how* to structure a feature so you can apply that same workflow to a brand-new assignment, a design pattern gives you a flexible template (grouped into **Creational**, **Structural**, or **Behavioral** patterns) that you adapt to your own programming language and tech stack.
2. **They create a shared team vocabulary:** Students who have gone through the same labs and coding camps can reference shared workflows without explaining every basic step. In the same way, design patterns let teammates say, *"Let's use a Singleton for the database client"* or *"Let's keep the View separate from the Model,"* immediately putting everyone on the same page.

## Putting Patterns into Practice on Mānoa Notes Exchange

Knowing firsthand how much tutorials, practice reps, and shared resources helped me get through the semester, my team built **[Mānoa Notes Exchange](https://manoa-notes-exchange.vercel.app/)**—a web app where University of Hawaiʻi at Mānoa students can search courses by department and number, filter study materials by semester and instructor, upload their own notes, rate courses, and report spam or copied exams for admin review.

Building a multi-user site with live search, user accounts, and content moderation meant we couldn't rely on random, one-off code. Instead, several core design patterns showed up naturally across our project:

### Keeping Data Separate from the Screen (MVC / Component Architecture)
To let teammates build different features at the same time without breaking each other's work, we separated our data handling from our user interface—the modern web version of **Model-View-Controller (MVC)**. Our database schema and backend queries (the *Model*) handle courses, uploaded notes, ratings, and admin reports independently from our React components (the *View*). When a student opens *My Home Page* to check their saved materials, the screen simply displays the data sent down from the backend, keeping our code clean and easy to update.

### Live Search and Filtering (The Observer Pattern)
One of the main features on our home page lets students type a course like `ICS 314` into the search bar and filter results by semester or instructor without reloading the whole page. Under the hood, this uses the **Observer pattern**. In React, state hooks act like subjects being watched: whenever a student changes their search text or selects a filter, the UI components subscribed to that state automatically detect the change and re-render the matching study resources.

```typescript
// Simplified example of reactive state observation for course filtering
const [searchQuery, setSearchQuery] = useState('ICS 314');
const [semesterFilter, setSemesterFilter] = useState('Fall 2026');

// Components observing filteredMaterials automatically re-render on state updates
const filteredMaterials = useMemo(() => {
  return materials.filter(
    (item) =>
      item.course.toLowerCase().includes(searchQuery.toLowerCase()) &&
      (!semesterFilter || item.semester === semesterFilter)
  );
}, [materials, searchQuery, semesterFilter]);
'''

### Protecting Shared Connections (The Singleton Pattern)
Because students are constantly uploading notes, saving courses, and submitting reports, our backend talks to the database on almost every action. Opening a brand-new database connection for every single request would quickly overload the server during busy exam weeks. To avoid that, modern full-stack apps use the **Singleton pattern**—making sure only one shared database client instance is created and reused across requests.

### Reusable UI Building Blocks (The Composite Pattern)
Across Mānoa Notes Exchange—from the *Find / Share / Rate* cards on the landing page to individual study guide cards inside a search result list—our interface uses the **Composite pattern**. By building self-contained card components with consistent props and layouts, we can treat a single study guide card and a whole grid of course resources the exact same way, making the site easy for students to navigate and simple for us to expand.

## Leaving Better Notes for the Next Team

Building Mānoa Notes Exchange reinforced a lesson that applies just as much to software engineering as it does to surviving tough classes: great work rarely comes from starting completely from zero.

Uploading clear notes and guides to Mānoa Notes Exchange helps the next group of UH students start ahead instead of getting stuck on the same roadblocks. Using established design patterns does the exact same thing in code—turning messy one-off fixes into clean, readable software that future teammates can easily understand and build on.

---

---

*AI Disclosure: I used Gemini to assist with grammar and phrasing throughout this essay. All ideas, project descriptions, and architectural examples reflect the work my team and I built on Mānoa Notes Exchange.*
