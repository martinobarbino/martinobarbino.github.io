# Testing Before Trusting: Adopting AI for the Common Good

*CISC480-D01 Signature Work reflection · Martin Miller · Computer Science + Philosophy*

## The problem

Artificial intelligence is being adopted faster than almost any technology before it. Companies put AI into hiring, medicine and schools because it looks impressive in a demo, often before anyone has tested where it fails. The problem I care about is the responsible adoption of AI: how we decide when a new system has earned our trust, and who is responsible when it hasn't.

This matters to me because I am about to become one of the people who build these systems. It matters to the common good because the cost of trusting AI too early rarely falls on the developer. It falls on the patient who receives a wrong recommendation, the applicant who is screened out, or the student who learns something false. The St. Thomas mission asks us to become "thoughtful professionals committed to the common good." For a software engineer in 2026, I think that commitment starts with refusing to ship what I haven't tested.

## Two lenses: computer science and philosophy

I look at this problem through computer science and philosophy, and each showed me something the other couldn't.

Philosophy showed me that the problem is very old. In my PHIL 303 term paper on medieval philosophy, I studied thinkers like Avicenna, Averroes and Siger of Brabant, who adopted Aristotle's science as soon as it arrived because it was the most complete and convincing system of their day. They built whole worldviews on his argument that the world is eternal, even when it contradicted their own faith. Later science proved much of Aristotle wrong, and their positions fell with him. Thomas Aquinas, my university's namesake, took a different path. He engaged Aristotle seriously, admitted what reason could and could not prove, and refused to build on a conclusion that had not been settled. That paper gave me a name for what I want to practice: intellectual caution. It doesn't mean rejecting new ideas. It means testing them before you depend on them. I think AI is in Aristotle's position today: impressive, persuasive and still not well understood.

Computer science showed me what that caution looks like in practice, and I learned it by failing first.

## A failure that changed how I work

In spring 2026 I joined an undergraduate research project with Prof. Tommy Marrinan on AI frame generation, where an NVIDIA DLSS model invents a new frame between two rendered ones. I wrote C++ and OpenGL tests on a GPU on the University of Minnesota's Agate cluster. My first test passed, so I made the motion bigger. The generated frame came back as a smear. I was sure my motion vectors were wrong and spent a lot of time fixing code that was already correct. The real problem was my test: I had asked the model to guess across a jump far larger than it was designed for, and I trusted my own assumption instead of checking it.

Now I write the smallest test that can answer one question, change one variable at a time, and record every run so the result can be repeated. When I redesigned my tests around small, realistic motion, every generated frame was correct. If an interviewer asks, "Tell me about a time you failed," this is the story I'll tell. It also changed how I see AI. The model did what it was built to do. I used it outside those conditions without testing them first, and a lot of real-world AI harm happens the same way.

## Technology in service of people

Two projects built for specific people, a sustainability office and a friend's small business, also changed how I think about technology's role in society.

In my CISC480 capstone, Fridge Sort, my team built an app for the St. Thomas Department of Sustainability that tells students where each food keeps best, so less of it is thrown away. My part was the mini-fridge backend and a printable sorting guide, because most students in dorms do not have a full fridge, and an app they cannot take with them does not change their habits. In SOAR terms, the *situation* was food waste, the *obstacle* was a framework that redraws the page on every click and three people editing the same files, my *action* was a PDF guide and team coding standards, and the *result* was a 5/5 on our final demo and a tool students can tape to their fridge.

Outside of class, I built and maintain the website for Sit On That Thang, a friend's used-furniture business in Saint Paul. The owner is not technical and has no budget, so I designed everything around the owner's daily routine: listings sync from Facebook Marketplace twice a day, and hosting stays free. Every couch it resells stays out of a landfill. In both projects the right technical choice was whichever one fit the person using it, and both treated sustainability as part of the common good, the same way I now think about responsible AI.

## How my technical and human skills work together

Some of my most important skills did not come from a computer science class. Since 2024 I have directed a four-part a cappella choir at my church. Leading volunteers taught me to prepare carefully, explain clearly and stay calm when something goes wrong in front of people, and I use those same skills when I run a code review or explain a project to a client. In DIMA 256, a graphic design course, I redesigned a smelling salts box by starting from the target audience and justifying every choice with the MAYA principle. That is the same thinking as writing software requirements. During my internship at Tech Lockdown, I led a project to add Spanish to the company's site, and it made me notice how often technical work decides who gets included.

The moments I grew the most usually needed both kinds of skill at once. In Fridge Sort, I reverted my own push so a teammate's pull request could merge cleanly. The Git side was a routine revert. The harder part was choosing to back out my own work so the team could trust the shared branch.

## After graduation

I want to build things people can rely on, and that means testing them honestly. After I graduate in December 2026, I want to work as a software engineer where AI is being put into real products, and to be the person on the team who asks, "How do we know this works, and for whom?" I will keep developing both skill sets: technically, by learning formal evaluation methods for machine learning, and personally, by continuing to lead, explain and listen, in the choir and at work.

St. Thomas prepared me for this by refusing to let me study computer science alone. A philosophy course taught me to ask who is responsible when a system "decides." A research failure taught me to test before I trust. I plan to carry both into my career: stay curious about new technology, test it carefully, and keep in mind who it's for.

---

Portfolio site: https://martinobarbino.github.io
