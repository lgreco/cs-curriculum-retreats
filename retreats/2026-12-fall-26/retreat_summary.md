# Fall 2026 Curriculum Retreat: Summary and Action Items

Wednesday, December 9, 2026 · LSC, McCormick Lounge

> **Colleagues:** this summary is my best reconstruction of a long and rich day. If you
> think I missed something, misrepresented a point, or want to suggest edits, I will be
> happy to accept them, either directly by email or as pull requests on the
> [cs-curriculum-retreats](https://github.com/lgreco/cs-curriculum-retreats) repository.
> — Leo

## How to read this summary

- It is organized by theme rather than by the order of the day. It draws on my notes from
  the room, the [agenda and readings](README.md), the
  [digest of attendee reflections](reflections_digest.md), the
  [strawperson proposal](strawman_proposal.pdf), and material colleagues sent afterward.
- Per our ground rules ("candid thoughts stay in the room"), individual statements are not
  attributed. Names appear only for proposal authors, for a call to action the room adopted, and for people who took on follow-up.
- Items labeled *Leo's reflection* are mine, written after the retreat, and were not
  discussed in the room. Nothing here is a department decision; everything goes through our
  normal governance.

## At a glance

- The room was concerned but not defeatist. Most colleagues framed AI as a major
  transition, not an extinction event, and asked that we send students a hopeful message.
- There was broad agreement that the foundational sequence is too long and too heavy on
  data structures, and that **COMP 170, 271, 272, and 363 could likely become three
  courses**.
- Everyone present supported the **"kernel, then layers"** strawperson (George and
  Konstantin) in a straw poll, and agreed that **soft (life) skills belong in the kernel**.
  George will form a working group to develop it.
- The most repeated request at the close was for **accountability**: a tracker, an action
  plan, and a timetable.

## 1. Framing the moment: AI, enrollment, and our students

The opening statements set a tone of realism mixed with hope.

- **This is a transition, not the end.** Universities have weathered enrollment drops
  driven by market conditions before, and enrollment rebounded. This is a big transition,
  but a transition. People's appetite for building things is not going away just because
  AI does some of the building.
- **The "90% of tech jobs" prediction.** Responding to a student, a colleague observed
  that if 90% of tech jobs disappear, roughly 90% of all jobs disappear, a near-catastrophic
  scenario for every sector, not just ours. Humans will stay in the loop, and our priority
  is getting students to graduation with more experience than they have now.
- **A hopeful message, with urgency.** Students are bombarded with doom and gloom. We
  should protect the integrity and learning objectives of our courses, act with some
  urgency, and make clear that students are welcome to use AI in class: it is now a tool
  of the trade.
- **The cost of slowing junior hiring.** Companies that stop hiring juniors are hollowing
  out their future middle management. A colleague cited a public conversation about three
  tiers of work: human only, human augmented, and autonomous AI work with human
  stewardship. (This echoes the reading by Lovett on the "tragedy of the cognitive
  commons.")
- **"AI denial" and the need to leapfrog.** One colleague argued we underestimate how fast
  things are changing and that it is irresponsible to solve today's problems the old way.
  We should imagine everyone having "a country of geniuses" on their desktop and
  anticipate what that means for us and for higher education over the next one to three
  years.
- **A shared understanding of AI two years out.** Dima urged the department to build a
  common picture of what AI will be in two years and how it changes the university, given
  how inert and deliberative universities tend to be. No one can predict the future, but
  everyone recognized the invitation as critical. I asked how we avoid planning around a
  version of AI that is already outdated.
- **College in 2028 or CS in 2028?** A colleague asked which problem we are solving. Several
  noted the two are linked: what happens to the institution happens to us.
- **Enrollment beyond CS.** Enrollment is dropping across majors, not just CS, though
  engineering seems to be trending up at some schools for now. What is the next hot major
  we should anticipate?
- **Admissions.** We should do a better job communicating the viability and importance of
  our majors to admissions.

### A room temperature on AI use

To give the "shared understanding" a starting point, I took a show-of-hands poll of the
16 people in the room. Numbers are approximate (±1), overlap, and are not statistics.

| Question | Approximate count |
|---|---|
| Use free tiers of frontier models | 3 |
| Have paid subscriptions | 9 |
| Use only a web chatbot | 4 |
| Use models inside an IDE | 4–5 |
| Use CLI tools | 6 |
| Use APIs | at least 4 |

### Three bounds for any curriculum change

Students who start now graduate in 2030. Since we cannot predict three and a half years
out, I proposed that any curriculum change be tested against three scenarios:

1. **Plateau:** capabilities stay at today's level, but adoption widens.
2. **Steady growth:** the recent rate of improvement continues.
3. **Rapid growth:** agents do most of the work.

For example, a new course entirely about AI might pass the plateau bound, and perhaps
steady growth, but under rapid growth it could be obsolete before it is first taught.

## 2. Purpose, meaning, and the place of AI in our work

- **Leaning out.** One colleague explained a principled choice to lean out of AI in
  research and teaching, and noted that some students appreciate it. This view deserves to
  be heard and understood; it likely reflects views elsewhere on campus and belongs in
  institutional planning, not only ours.
- **"Are we training mercenaries?"** The same colleague offered a well-meant provocation:
  are we producing graduates who do what they must to survive until the next job, or
  preparing students for something bigger and more meaningful?
- **CS as a civic discipline.** People study their country's history to become good
  citizens. CS may be becoming similar: core knowledge for life in a technological
  society. That could make our programs more relevant, not less.
- **Coding as thinking.** A colleague with a background in the arts and performance
  described writing code line by line as a form of thinking and expression that slows us
  down and gives time to contemplate. Writing and evaluating one's own work remains a
  critical skill, and embracing the abstraction AI offers risks abandoning low-level
  skills closer to the hardware. We have a duty to help students think and lead, which
  calls for a more deliberative approach.
- **Students who do the work by hand.** Some students who choose not to use AI end up
  penalized, relative to peers, for a more manual and deliberative approach.
- **Reaching across disciplines.** Disciplinary boundaries seem less permeable here than
  elsewhere, and we were invited to reach across them.

## 3. Assessment and academic integrity

- **Supervised, in-class assessment.** Several colleagues see in-class supervised
  assessment as the only reliable way to evaluate students; otherwise "we end up grading
  AI slop." One colleague described closed-book paper exams that do not penalize small
  mistakes and reward effort.
- **AI-generated grade rebuttals.** Students now use AI to draft rebuttals to grades to see
  whether they can get a better one.
- **Online degrees.** AI erodes the value of an online degree, and that market may
  disappear. Staying relevant in online education will require radical thinking about how
  to show that AI does not undermine the integrity of an online program.
- **Performance as assessment.** Drawing on the performing arts, a colleague suggested
  inviting students to perform in class. A flawless performance is the visible end of a
  long process of practice, critical thinking, and frustration. This connects with the
  digest's theme that evidence of understanding is moving "from the artifact to the
  person."

## 4. The foundational sequence: what to compress, keep, or move

- **Four courses into three.** COMP 170, 271, 272, and 363 carry too much
  data-structures content and could likely be compressed into three courses. COMP 272
  (Java) and COMP 363 (Python) overlap, since both are somewhat algorithmic. COMP 170
  stays the introductory programming course. The two obvious compression points are
  **COMP 170 + 271** or **COMP 272 + 363**.
- **How much data structures?** There was some agreement that we need not follow textbooks
  through every kind of tree; few people use AVL or red-black trees. A basic understanding
  of trees (perhaps BSTs and complete binary trees) remains essential, because data
  structures are vehicles for problem solving: give students a well-defined, well-structured
  problem, then build more abstract problem-solving skills from there.
- **Object orientation.** A colleague suggested COMP 271 may teach too much OOP at the
  expense of problem solving and data structures, and that some OOP could move to COMP 170.
- **Vibe coding.** Are we still teaching programming in COMP 170, or introducing vibe
  coding, and where does it belong? Others pushed back that vibe coding may be a 2026
  infatuation that does not survive next year.
- **Math in the major.** Some math in the major may be unnecessary, yet some mathematical
  skills are essential. We need a conversation about the right mix.
- **Freeing ourselves from textbooks.** Instructors often become bound to a single
  textbook (discrete math was the example) and teach whatever it contains. We discussed
  moving toward online resources, our own notes, and cheaper, more modular sources.
- **Design over implementation.** For our majors (bachelor's and master's), if humans
  design and agents write code, we should emphasize system design over implementation.
  Industry has moved from user stories to epics as the unit of work. Bringing cloud
  operations (for example, Terraform) into the curriculum was also suggested.

> *Leo's reflection (not raised at the retreat):* should we teach OOP from day one and drop
> the pre-OO start (loops and arrays/lists first)? Or will programming paradigms change so
> much in the next few years that OO itself becomes less central?

## 5. A "kernel, then layers" curriculum

George and Konstantin presented their strawperson: organize the curriculum like an
operating system, with a lean kernel of foundational courses and layers of breadth areas,
practicum, and capstone above it (see the [proposal](strawman_proposal.pdf)).

- After a long discussion of concerns, I asked each person for a yes or no and one
  implementation question. **Everyone present supported the direction.**
- Questions raised:
  - How do we transition to the new curriculum?
  - How do we know it works, and who is accountable?
  - What is the rollout timetable?
- Modifying existing courses is more plausible than creating or replacing courses, because
  institutional approval for new courses may take too long.

## 6. Soft skills and life skills in the kernel

The room agreed that soft skills belong in the kernel, and then realized we had been
using the term without defining it.

### What we mean by soft skills

I asked each person for the first thing that came to mind. The list below organizes those
answers. Items marked * were added after the retreat with Claude's help and were not said
in the room; mentorship was added by me.

1. **Communication:** presentation; writing; listening; professional written communication
   (email, documentation)*; cross-cultural and interdisciplinary communication*; the
   ability to dodge the question.
2. **Working with others:** collaboration; connecting with people; networking and
   relationship building*; conflict resolution and negotiation*; running a productive
   meeting*; managing up and stakeholder expectations*.
3. **Care for others and candor:** mentorship; advocating for others; radical candor;
   giving and receiving feedback*; emotional intelligence and empathy*.
4. **Self-management:** time management; money management; accountability and
   follow-through*; adaptability and continuous learning*; asking for help and admitting
   uncertainty*.
5. **Professional identity and ethics:** professionalism; self-presentation in every
   professional setting; ethical judgment and integrity*.
6. **Thinking and practical literacies:** critical thinking; computer literacy; carpentry.

### Whose job is it?

- Our ability to communicate with each other may be what makes us truly human, so the
  classroom should put more weight on human participation.
- Counterpoint, unresolved: are soft skills a department's job, or the mission of the core
  curriculum and earlier education?
- My contribution in the room: our classroom presence, course management, conduct, and
  presentation are a daily lesson in soft skills. Students watch how we run our courses and
  offices and how attentive we are. We never stop teaching soft skills, so each of us
  should take an honest look at how we are doing as professionals, including any
  inconvenient truths worth improving, visibly, in the classroom.

### How we already teach time management

Asked how they model time management in kernel courses, colleagues described:

- Course projects with specific timelines.
- No late submissions, to keep students on schedule.
- Showing students how to use calendars with reminders.
- A single 24-hour extension per student, and that's it.
- Having students break a project into deliverables and checkpoints to show they can
  manage it over time.

## 7. What colleagues asked for at the close

Asked what would make the day time well spent, colleagues named:

- More on the "4 C's" (communication, critical thinking, creativity, collaboration) as
  life skills.
- A department tracker for curriculum issues. (I was surprised we don't have one.)
- An action plan for the department to consider.
- The working group for the kernel curriculum.
- An accountable timetable for planning and decisions.
- A later conversation about a departmental ethos on soft skills.
- Consistent, realistic recommendations for updating the curriculum, and a clear plan for
  how we change and improve the major (also raised in the opening statements).

## Action items

Owners in **bold** volunteered or were named at the retreat. Items marked *owner TBD* are
my reading of what the discussion calls for; please correct me.

| # | Action | Owner | Notes |
|---|---|---|---|
| 1 | Form a working group to develop the "kernel, then layers" proposal, including transition plan, success measures, accountability to the department, and rollout timetable | **George** (convenes) | Agreed outcome of the retreat. Favor changing existing courses over new ones. |
| 2 | Take a first pass at compressing COMP 170/271/272/363 into three courses (170 + 271 or 272 + 363), including data-structures scope and where OOP lives; bring it back to the department | **Karima and Leo** (tentative) | Should feed into item 1. |
| 3 | Organize a shared repository of the AI tools and experiences faculty develop individually | **Leo** | The room-temperature poll is a baseline. |
| 4 | Set up a department tracker for curriculum issues | Owner TBD | GitHub issues on this repository would work and are already open to PRs. |
| 5 | Draft a department action plan with an accountable timetable for planning and decisions | Owner TBD (chair and working group) | Combines several closing requests. |
| 6 | Build a shared understanding of where AI will be in 2–3 years, and adopt the three bounds (plateau, steady, rapid) as a test for proposed changes | Owner TBD | Responds to Dima's call. |
| 7 | Define the kernel's life skills (starting from the list above and the 4 C's) and schedule a later discussion of a departmental soft-skills ethos | Owner TBD (could sit with item 1) | Include how kernel courses model skills such as time management. |
| 8 | Start a conversation on the right math for the CS major and on moving away from single textbooks toward open, modular resources | Owner TBD | |
| 9 | Work toward a consistent department AI policy and assessment practice (supervised and oral assessment, disclosure), using the supplementary material below as a starting point | Owner TBD | Also covers the support requests in the addendum. |
| 10 | Improve how we communicate the viability and importance of our majors to admissions | Owner TBD | |
| 11 | Make room for the "leaning out" perspective and for cross-disciplinary partners in department and institutional planning | Owner TBD | |

## Supplementary material: AI maturity and tiered AI policy

After the retreat, Bob Yacobellis shared material on the "tragedy of the cognitive
commons" theme. Two of the three items were generated with a simple Gemini prompt, so their
course numbers and tier assignments are **a starting proposal, not department decisions**.

- **AI Adoption Maturity Model v1.0** (CMU SEI and Accenture, published). Five levels from
  Exploratory to Future Ready. Maturity means discipline, trustworthy capability,
  governance, and measurement, not the volume of AI deployed.
- **CS AI maturity self-assessment rubric** (Gemini-generated). A 1–5 scale scored per
  course or program on protecting foundational skills, preserving cognitive struggle,
  verification-based assessment (process grading, AI logs, oral defenses), ethics and
  Ignatian integration, data privacy, and shared faculty workflow.
- **Tiered syllabus AI policy template** (Gemini-generated). A common header ("you are 100%
  accountable") plus three tiers: human-only core (foundational courses and all exams),
  human-augmented co-pilot (upper division, practicum, MS), and a tier for doctoral and
  research seminars.

How it fits: the tiers mirror the three workplace tiers raised in the opening statements;
the rubric could give the working group (item 1) a way to measure success; the human-only
core and oral defenses align with the room's support for supervised assessment; and the
three bounds could stress-test the tier assignments.

## Addendum: a late written reflection

A colleague who could not share these thoughts in the room sent a written reflection
afterward, from an industry practitioner's perspective. It is summarized here without
attribution.

- **Premise.** Industry moves faster than curriculum cycles. The unit of work has moved
  from the story to the epic, and with agentic loops each person becomes their own
  "software factory." Standalone coding skill is losing value; design judgment and
  interpersonal skills are gaining. Much of what we teach and assess no longer carries the
  value it certifies, although the enterprise itself remains valuable. Schools survived
  teaching cursive because it was never the major; for CS, the at-risk skill *is* the
  catalog. "What are we a department of now?" is the right question.
- **Research.** Preserve and showcase our research, which sits at intersections that stay
  valuable, and get undergraduates into labs and projects early.
- **Majors, minors, and master's students (most affected).** Rework coursework in four
  directions: systems design over implementation; interpersonal skills taught deliberately;
  production rather than proof of concept (repeatedly shipping real projects with AI
  tooling, including deployment and operations); and earlier specialization, such as
  cloud-ops or data tracks.
- **Non-majors (COMP 150, 125, 317).** Treat these as knowledge-and-exposure courses and
  adapt gracefully rather than rebuild. One example: disclosed AI use carries no penalty,
  students build and operate a personal AI agent, and live assessments in which students
  explain and operate what they built give the real signal.
- **Support requested.** Equitable, department-level access to models and tools; a
  consistent AI policy across sections; and department GPU access for locally hosted models
  to protect student privacy.
