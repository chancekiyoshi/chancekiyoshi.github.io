---
layout: essay
type: essay
title: "From 2018 to Gemini: How AI Shaped My Learning in ICS 314"
# All dates must be YYYY-MM-DD format!
date: 2026-12-14
published: true
labels:
  - AI
  - Software Engineering
  - ICS 314
  - Reflection
---

<img class="img-fluid rounded mx-auto d-block" width="500px" src="../img/wowAI.jpeg" alt="AI helping with software engineering">

## I. Introduction

It is wild to think that we are living in a time where AI is used for almost everything. When I started college back in 2018 for an Associate's Degree in Computer Information Systems, we did not use AI at all—it wasn't even a thing at the time. Comparing how I did homework and research back then to now, everything feels right in front of you instead of having to click through dozens of websites just to find one solution to debug a block of code. In software engineering and education today, AI has completely changed how students learn and troubleshoot. Lately, I have been using Gemini for everything from polishing my grammar and indulging my curiosity—looking up topics like Hawaiian history, the history of the American Mafia, Bonnie and Clyde, Joplin, Missouri (where I was born), and the population of my home country, Micronesia—to helping me understand my code in ICS 314 by explaining why a block of code isn't working and what steps I should take to fix it.

## II. Personal Experience with AI

**1. Experience quizzes e.g. E18**  
I did not use AI for the experience quizzes. Since these were based directly on the assigned readings and tutorials, I felt it was important for me to read through the material and answer the questions on my own to make sure I actually absorbed the basics before moving on to coding.

**2. Practice quizzes**  
At first, I did not use AI for the practice quizzes because I wanted to see how much I could figure out by myself. However, once the material got harder and I started running into repeated mistakes, I began turning to AI to help me understand what I was missing—which I explain more in the next section.

**3. Quizzes**  
During the regular quizzes, I struggled at first because I was making a lot of errors and didn't understand why my code was failing. After a few quizzes, I started using Gemini (since it was easy to access through my Google account) to figure out what I was doing wrong. I would paste my broken attempt along with the prompt and ask, *"What am I doing wrong here, and can you explain the instructions in simpler terms?"* The benefit was that breaking the prompt down into plain English helped me finally grasp what the question was asking, while the cost was realizing I needed to practice more on my own so I wouldn't rely on explanations under time pressure.

**4. Essays**  
English is not our first language at home, so my grammar is not as strong compared to many of my peers, and a lot of the formal vocabulary—what I call "high words"—isn't used when we speak English back on my home island. Because of that, I made good use of Gemini to review my essay drafts. I would write my thoughts in my own words first and ask, *"Can you point out my grammar mistakes and suggest clearer alternatives for my basic words without changing my voice?"* This was really helpful for building my confidence as a writer, though the cost was having to double-check its edits to make sure the final draft still sounded like me and didn't lose my original meaning.

**5. Final project**  
Using AI helped me a lot on the final project, especially when dealing with complicated task descriptions. Similar to how I used it for quizzes, I often pasted parts of our milestone requirements or issue descriptions into Gemini and asked, *"Can you explain what this requirement is asking us to build in simple, step-by-step terms?"* Having the instructions translated into straightforward language saved me from misunderstanding the requirements early on, though I still had to coordinate with my teammates to make sure our implementation matched our specific codebase.

**6. Learning a concept / tutorial**  
When learning new concepts and tutorials in ICS 314, I treated AI like a patient tutor I could ask basic questions to without feeling embarrassed. I spent a lot of time asking things like, *"What is this concept doing?"*, *"Can you explain this in simpler words?"*, and *"How do I apply this in a real example?"* Being able to ask follow-up questions like someone completely new to the topic made a huge difference in helping me understand unfamiliar frameworks, even though I sometimes had to slow down and verify the explanations against the official course tutorials.

**7. Answering a question in class or in Discord**  
I did not use AI when answering questions in class or on Discord. If I decided to jump in and help a classmate, I wanted my answer to come from my own actual experience and understanding of the assignment, rather than pasting an AI-generated response that I wasn't 100% sure worked in our course setup.

**8. Asking or answering a smart-question**  
When preparing to ask a smart-question, I used AI to make sure I fully understood what the prompt or error was actually asking before reaching out to the class or TAs. I would paste the confusing instructions or error message and ask, *"Can you break down what this is asking in simple terms so I know what I'm missing?"* This helped me narrow down my problem so I could ask a clearer, more specific question, while making sure I didn't just ask AI to hand me the final answer.

**9. Coding example e.g. “give an example of using Underscore .pluck”**  
In our recent project, I had issues implementing the feature that allows users to edit their own uploaded materials on the Profile page (Issue #64), specifically getting the server-side validation, cache revalidation, and Playwright end-to-end tests to work properly with seeded data. I asked Gemini to show me examples and help troubleshoot why my server action wasn't updating the UI right away, using prompts like: *"Why is my Next.js Server Action not updating the Profile page after editing a material, and how do I properly check ownership and revalidate the path in Prisma?"* and *"Help me debug why my Playwright test in profile-and-privacy.spec.ts is failing on a seeded upload."* Seeing concrete examples of how `revalidatePath` and ownership checks worked together was very useful for pointing me in the right direction, though I still had to spend time adapting the examples to fit our exact database schema.

**10. Explaining code**  
I used Gemini quite a bit to explain unfamiliar code, especially when working with frameworks and tools I was new to, like Next.js Server Actions, Prisma queries, and Playwright end-to-end tests. Whenever I ran into starter code or a teammate's pull request that I did not fully understand, I would paste the snippet and ask something like, *"Can you explain what this Prisma query and revalidatePath call are doing step-by-step in simple terms?"* This was very helpful because it broke down complex syntax without using overly academic terms, which made it much easier for me to follow as a non-native English speaker. The main benefit was saving time trying to decode documentation on my own, while the cost was that I had to be careful not to just accept the summary without verifying how the code actually behaved in our app.

**11. Writing code**  
At the beginning of the semester, I mostly used AI for boilerplate help to get started on assignments without staring at a blank screen. As the semester went on, I tried to avoid having AI write entire files for me from scratch, and instead asked it to guide me step-by-step through the logic—for example, prompting, *"Can you walk me through how to set up this server action step-by-step instead of writing the whole file at once?"* However, when a feature or assignment got really tough and complex, I sometimes let AI lead me through much longer blocks of code to get unstuck. The main benefit of this approach was that step-by-step guidance helped me actually learn the structure of Next.js and Prisma, whereas the cost of relying on AI for long, complex code was that it took extra time to debug and adapt everything to fit our project properly.

**12. Documenting code**  
I mostly avoided using AI to write inline comments or JSDoc blocks inside my code because I wanted to write comments in my own words to prove I actually understood how my functions worked. However, I did use Gemini occasionally to help clean up the English in my GitHub pull request descriptions and README notes—for example, prompting, *"Can you polish the grammar in this PR description so it clearly explains what I changed?"* The benefit was making my project documentation much clearer for my teammates, while the cost was making sure I still wrote the technical details myself so the notes stayed accurate to our codebase.

**13. Quality assurance e.g. “What’s wrong with this code” or “Fix the ESLint errors”**  
During Milestone 3 of our final project, I used AI to help debug quality assurance and end-to-end testing issues in `profile-and-privacy.spec.ts` while working on Issue #64 (allowing users to edit their own uploaded materials). Although the edit modal and server action worked manually in the browser, the new Playwright test kept failing on cached and seeded uploads, and I also ran into Airbnb ESLint formatting errors before pushing my branch. I prompted Gemini with: *"What's wrong with this Playwright test in profile-and-privacy.spec.ts? It keeps failing when selecting and editing the seeded upload on the Profile page"* as well as *"Fix the ESLint errors in my MyUploadsCard.tsx and dbActions.ts changes."* AI was very effective at quickly identifying and fixing Airbnb ESLint violations (such as missing trailing commas, line-length formatting, and unused variables) and suggesting more resilient user-facing locators instead of fragile CSS selectors. The main benefit was catching syntax and linting issues before opening a Pull Request, whereas for the Playwright test failure itself, AI struggled because it did not have direct visibility into our local seeded Prisma database state and cached browser fixtures—it took nearly four hours of manual debugging and help from my team lead to resolve the test setup.

**14. Other uses in ICS 314 not listed**  
Beyond coding and debugging, I used AI to learn about the history and real-world context behind the tools we used in ICS 314, such as TypeScript, Java, and Bootstrap. For example, I asked Gemini questions like, *"What is the history of TypeScript, and are Java and JavaScript actually related?"* as well as local industry questions like, *"Is TypeScript commonly used by popular Hawaii business websites?"* This was really helpful for connecting what we were learning in class to how software engineering actually evolved and where those skills apply locally. The benefit was gaining a broader understanding of the tech stack without having to dig through long articles, while the cost was needing to double-check specific claims about local companies since AI can sometimes generalize industry trends.

## III. Impact on Learning and Understanding

Incorporating AI into my workflow has helped me a lot in understanding things I didn't know before. Coming from a remote island in Micronesia where resources are limited—our local library is super small—having instant access to clear explanations feels like a huge shift. Whenever I ran into concepts in general or in coding that I didn't understand, I could just ask Google and get a breakdown from Gemini. In ICS 314, this improved my comprehension and problem-solving skills because instead of staying stuck on confusing documentation, I could ask follow-up questions in plain English until the logic clicked. At the same time, it challenged me to be disciplined: I had to make sure I was actually learning how Next.js, Prisma, and TypeScript worked rather than letting AI think for me.

## IV. Practical Applications

Outside of ICS 314, I have already found several practical ways to use AI in everyday life and personal tech projects. For communication, I use AI to practice writing clear, professional emails instead of sending ones with broken English. On the technical side, I have used it to walk me through practical setups like creating a server database and learning how to properly secure my family's home network. In both cases, AI proved very effective as a step-by-step guide for real-world tasks that would otherwise take hours of trial and error to research on my own.

## V. Challenges and Opportunities

One of the biggest challenges I encountered with AI in ICS 314 was when it hit a wall on complex, project-specific debugging—especially when I couldn't get it to fix why my Playwright end-to-end tests were failing during Milestone 3 of our final project. Because AI couldn't see our local seeded database or cached test environment directly, its suggestions sometimes sent me in circles until I debugged it manually with my team lead. Going forward, however, there is a big opportunity to integrate AI more intentionally into software engineering classes—for example, teaching students how to write better debugging prompts, verify AI-generated code against ESLint and TypeScript rules, and use AI to break down complex framework documentation.

## VI. Comparative Analysis

Compared to traditional learning methods—like digging through textbooks, small libraries, or dozens of forum threads—an AI-enhanced approach makes learning much more interactive and accessible. Traditional methods build strong independent research habits, which I experienced during my CIS degree in 2018, and they force you to retain information through struggle. On the other hand, AI keeps students engaged by giving immediate, personalized feedback when they get stuck. AI is going to help students out a lot, especially those coming from under-resourced backgrounds or non-native English households, as long as they use it correctly to support their learning rather than abusively to skip the work.

## VII. Future Considerations

Looking ahead, I think AI will become a standard part of software engineering education, acting as an on-demand pair programmer and personal explainer for every student. As AI tools improve at understanding entire repositories and local environments, they will get even better at catching bugs early. However, the biggest challenge for future classes will be preventing over-reliance. I believe AI is a great tool, but it shouldn't be used to do everything—I think of it as a tutor and not a robot cheat sheet. When used the right way, it helps ideas and learning flow freely instead of keeping students stuck for days, weeks, or months on a single roadblock.

## VIII. Conclusion

To conclude, I never thought AI would become such a major part of how I learn, write, and code when I first started studying computer information systems back in 2018. Throughout ICS 314, Gemini helped me bridge language barriers, understand unfamiliar frameworks, and troubleshoot bugs faster, while also teaching me the limits of relying on AI for complex testing. For future students and courses, my biggest recommendation is to treat AI like a tutor: ask it to explain *why* things work, use it to get unstuck, and always verify its answers yourself so you still grow into a confident software engineer.

*Note: Google Gemini was used to assist in brainstorming, organizing, and polishing the grammar and clarity of this essay based on my personal notes and experiences in ICS 314.*
