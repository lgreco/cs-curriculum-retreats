## Teaching practice

I draw on three courses: COMP 306/406 (Data Mining), Network Science (an interdisciplinary honors course), and COMP 271 (Data Structures I). Students in each vary widely in preparation and in how well they grasp the material, and COMP 271 students seem the least engaged of the three. Getting students to buy into a course and its content is something I worry about, and my success with it has varied.

In COMP 271, the programming assignments tell students to turn on AI autocomplete in VS Code. Otherwise, AI has changed my preparation more than my classroom. I use Claude to update slides from earlier offerings, draft new ones where a concept was missing, and build think-pair-share handouts, often themed around Star Wars, Harry Potter, or The Lord of the Rings. I check everything for correctness and citations before students see it.

For study guides, quizzes, and exams, I give Claude my slides, handouts, problem sets, and past assessments as reference, then have separate agents attempt the material as an A student and a B student. Where the B student stalls shows me ambiguous questions or material I never taught.

Claude works best on narrow, well-specified tasks, and its main value has been helping me organize my own thinking about a lecture or an assessment.

My syllabi all say "cite it if you use it." A few students comply, most don't, and I haven't pursued any cases, partly because I can rarely prove use. We should decide whether an unenforced disclosure policy is worth having, or whether to design assessments where disclosure matters less.

## Assessment and integrity

I do all grading by hand or with Gradescope's autograder. I avoid uploading student work to AI tools, and when I do, I strip names and IDs first.

I have shifted grade weight toward in-class handouts and low-stakes quizzes and away from take-home work, especially programming assignments. A correct take-home submission tells me less than it used to about what a student can do alone.

I tried oral exams once, in COMP 271, on a take-home midterm. A full class period covered six or seven students. At that pace it is hard to run for a full section without more time or TA support, and I'd like to hear from anyone who has made it work.

## Content and learning outcomes

In Data Mining, I now emphasize decisions over procedures. A model can run Apriori, but choosing a minimum support for an unfamiliar dataset, or a rule quality measure for a given question, takes judgment about the data. We work through those choices on real OpenAlex data, where students have to defend their answers.

Without AI, students must be able to reason about the concepts: tell when something is broken, such as a centrality ranking that contradicts the graph, and interpret what the numbers mean for the question at hand. How far students get with this varies a lot. Working small examples by hand helps.

In advanced courses, they should also understand how the pieces of a pipeline fit together and how an early error compounds downstream. AI tools make it easier to put a pipeline together, so knowing where one can fail seems more important to teach.

I have no good evidence on workplace readiness, only scattered anecdotes. Structured input from employers and alumni would help.

## The curriculum as a whole

From downstream, the gaps I see are less about programming than about basic probability and judging whether a table of numbers makes sense. More of that in the foundational sequence, especially in 163 and 363, would let my courses start further along, as would more practice reading, testing, and debugging code someone else wrote.

I also want more computer and AI literacy: working in the shell, managing software packages, and navigating directory structures. We don't want to graduate button pushers.

I don't know how much AI policies vary across sections. If they vary a lot, a shared baseline with a common disclosure format, which courses could tighten or loosen, might give students a more consistent experience.

I don't know whether all students have equal access to the AI tools our courses assume. If a course expects AI use, the department should consider providing the tool.

To make these changes, I would need time and TA support: a semester to redesign assessments, and TA hours to run oral exams for a full section.

Disclosure: I used Claude to help organize and assemble my thoughts for this reflection.
