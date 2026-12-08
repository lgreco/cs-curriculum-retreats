# Teaching Computer Science with a Frontier AI Collaborator

*What courses, assessment and grading could look like when built with the strongest available models, without relying on them blindly*

What could teaching look like if instructors worked with frontier AI models on nearly everything? The models could design and draft material, curate it across courses, help grade, and support students, with a local deterministic pipeline checking their work and every decision staying with the instructor. These notes sketch how that collaboration could work, and how it could answer the questions teaching now has to face.

## The central claim

**When answers are cheap, value moves from the product to the reasoning, and from the text to its verification.**

It holds on both sides of the desk. A polished handout no longer shows that anyone checked it. A correct submission no longer shows that its author understood it. The practices most likely to last do one of two things:

1. **make a claim checkable by running something**, not by reading it; or
2. **move assessment toward what only the student can produce**: predictions, explanations, and reasoning about their own work.

*An analogy:* a calculator made arithmetic cheap, and mathematics teaching moved toward setting up problems and judging whether an answer is plausible. Generative AI does the same for code and prose, only faster and more broadly.

## The collaboration at a glance

*[Diagram: three boxes in a row, with a return arrow from the last to the first.]*

| | AI model | Deterministic pipeline | Instructor |
|---|---|---|---|
| Role | *proposes* | *checks* | *decides* |
| What it does | drafts material, writes tools, reviews work | builds, runs, recomputes: facts, never opinions | holds the judgment, signs off every mark |

- AI model → Deterministic pipeline: output
- Deterministic pipeline → Instructor: facts
- Instructor → AI model: written rules, scope and corrections

The model is fast and broad, the pipeline is literal and repeatable, and the instructor holds the judgment. Each does what the others cannot, and none signs off its own work.

## Working with frontier models

- **An extraordinary collaborator, an unreliable authority.** The model works best as the first reader and writer, never the last. The model proposes, a deterministic check confirms, the instructor decides.
- **The editor-in-chief model of collaboration.** The instructor could act as editor-in-chief, the model as a gifted, fast staff writer and reviewer, and the pipeline as the fact-checking desk. The writer never signs off its own copy.
- **The multiplier is real.** One instructor could sustain a breadth, depth and consistency of material, practice and feedback across several courses that would otherwise be out of reach:
  - full lecture notes another instructor could teach from;
  - practice that replays the student's own change;
  - step-by-step models for first-time learners;
  - an individual report for every student.
- **Fluency is not correctness.** Several documents can agree on a wrong number, and a false claim can repeat faithfully across slides, worksheets and answer keys. Agreement between documents is not verification; only running something settles it.
  - *Example:* if a worksheet says `grep station data/log.txt | wc -l` prints 14, a script can run that command every time the material changes and fail the build if it prints anything else. Three documents agreeing on 14 proves nothing; the run does.
- **The best use of a model is often building the checks.** Models can write test harnesses, held-out cases and claim checkers quickly and well. That verification tooling could be the most valuable thing the collaboration produces.
- **A model fills whatever space it is given.** Setting the scope first (time, slides, words, one idea per artifact) and counting against it keeps a course teachable.
- **Models follow rules literally.** A rule can be applied to a case it was never meant for, and a metric's hidden definition can quietly exclude the case that matters. Piloting a few cases, reading them against the rules and writing the calibration down before the rest would catch most of this.
- **A fresh instance is a strong adversarial reviewer.** Given the evidence and asked what is wrong, it can find a great deal, as long as its findings are checked before anyone acts on them.
- **Memory has to be written.** A model starts each session fresh. A standards document, a findings log and written rulings could make the collaboration cumulative instead of repetitive.
- **Cheap change is its own risk.** When adjusting policy costs nothing, policy tends to drift. Prices, scales and rules announced to students would need to hold for the term, changing only going forward.

## The questions

### How could AI change the way a course runs?

Producing material would stop being the constraint; choosing, checking and pacing it would become the work. The abundance would be best spent on practice, not more lecture: formats where students commit to a prediction before seeing the answer, step-by-step models, short games that practice one rule. Class time could shift from "what is the answer?" to "explain this line" and "explain this number". A course built this way would be cheaper to produce and more demanding to run well.

### What AI policy could work?

- Students declare what a tool did and where its output went.
- A declaration never costs marks by itself, and using a tool to understand an idea or an error is free.
- Work a tool wrote caps only the marks that rest on it.
- Use is never inferred from style; the check is a short conversation in which the student explains their own work.
- The course discloses its own AI use with the same clarity it asks of students.

Such a policy is most likely to fail through inconsistency, not wording: copies that disagree, prices that change after work is submitted, or the same declaration read differently from one assignment to the next. One canonical text, fixed for the term, with named categories for what a tool did (*understood / drafted with help / wrote*), would prevent all three. No policy could rescue an assessment a tool can simply complete; that would need a redesigned task.

### What would it take to trust AI-prepared material and AI-assisted grading?

The principle: trust what has been run, and find a way to run everything else.

- Every number, command and count in the material could be re-executed automatically whenever the material changes.
- Code would be built and tested on the students' platform.
- Examples would be held to the standard of production code, since students copy them.
- Interactive material could be tested before release by trying to solve it without understanding it.
- Every test suite could be proven to fail on the fault the assignment is about.

Grading could work in layers, each catching what the one before misses:

*[Diagram: a submission passes through four stages in order.]*

1. **Deterministic checks:** build, run, recompute every stated number.
2. **Model review:** against the written rules.
3. **Second marker:** each finding cites its line.
4. **Instructor:** reads the findings, signs off every mark.

An independent review that re-runs the work and reads its history would catch a different class of error from reading reports. Every new kind of assignment would deserve a rehearsal of the whole chain on fictional submissions. The work would not shrink; it would move from writing to specifying, checking and deciding.

### How could evaluation change?

Toward process and explanation:

- logged test runs, where a failure worked through to a fix becomes visible learning;
- predictions locked before measuring (*example:* "batching 16 writes will be about ten times faster", recorded before the benchmark runs; a wrong prediction honestly confronted afterwards costs nothing and shows real reasoning);
- inputs unique to each student (*example:* a dataset generated from the student's ID, so their numbers can be checked and cannot be copied);
- short conversations for the top marks and a random sample.

Full marks could mean flawless, every defect could carry a stated price, and the grading rules could be settled before any submission is read. In group work, individual credit would be best read from the repository history, not from self-declared contributions, with every student's work reviewed to the same depth.

### Which assessments would still measure what they intend?

**Likely to stay reliable:**

- exact invariants checkable from the student's own data;
- per-student inputs, and work that builds on the student's own earlier work;
- predictions locked in advance;
- live explanation;
- held-out tests.

**Unlikely to stay reliable:**

- step-by-step recipes (*specified tightly enough to grade mechanically means specified tightly enough to execute mechanically*);
- many rubric rows scoring the same small piece of work;
- "write a test" with no requirement that it catch anything;
- vague prose requirements;
- starter tests that cannot detect the fault the assignment exists for.

*Example of fixing the output, not the method:* instead of "loop over the file, add one to a counter for each line, then print the counter", ask for "a script that prints how many records are in any file it is given, and ends with status 1 if the file is missing". The first can be transcribed; the second has to be understood, and is just as easy to grade.

One question could audit any rubric row: *could a student lose this mark while a tool did the work?* If not, the row would need redesigning. For example, a row that gives full marks whenever the program runs fails the audit; a row that asks the student to explain why their result changed between two runs passes it.

### Which alternative formats would be worth trying?

- **Short oral explanations,** sampled to stay feasible.
- **Live demonstrations** in which each person answers for their own part. If a demonstration grade were combined with another score, the conversion should be stated in advance and checked so that it does not quietly lower students who met expectations.
- **Process logs,** treated as a reason to talk, never as proof.
- **Peer review** of each other's changes.
- **Practice games,** with fairness designed in: unmarked warm-ups, a free first hint, plain instructions.

No single signal is hard to fake. A process record, a locked commitment and a short conversation together would be, and would stay fair to students.

### Which deliverables could change?

The emphasis could move from implementing toward specifying, measuring, testing and defending:

- contracts in place of recipes;
- a defense of the approach chosen where several are legitimate;
- tests against named faults;
- reflections tied to a commit, an issue or a measured number;
- rules of evidence taught explicitly, such as "a difference counts only if it is larger than the spread".

### What should students still be able to do without AI?

- Read and trace code.
- Predict behavior before running it.
- Explain every line and every number in their own work.
- Debug from what they observe.
- Write a test that fails for the right reason.
- Judge whether a result is meaningful.

The reason is simple: an answer cannot be checked by someone who could not, in principle, have produced it.

### What could become more important to teach?

The skills it takes to work well with these models:

- reading fluent material critically;
- specification and testing;
- measurement and reproducibility;
- disclosure of tool use;
- review;
- carrying a rule from the scaffolded task where it was taught into open work.

### Could this prepare students for an AI-mediated workplace?

Partly, and largely by example. Students would work inside a process that mirrors professional practice: reviewed changes, automated checks, disclosed tool use. They would also see their own course run on verified collaboration. Alumni, employer and structured student feedback would be needed to show how well it works.

## In short

1. The model proposes, a deterministic check confirms, the instructor decides.
2. Make every claim executable.
3. Set the scope before generating.
4. Use the model to build its own checks.
5. Assess what only the student can produce.
6. Never let the material become the oracle.
7. Price understanding, not production.
8. Disclose AI use symmetrically.
9. Keep judgment in writing, and keep the promises made to students.
