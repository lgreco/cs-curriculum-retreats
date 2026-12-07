## 1. Teaching practice

AI changed my preparation more than the way I work in the classroom. This term I ran each course with standing AI agents. One keeps a course log from recordings of my voice; the log gives students summaries of what we discussed and helps me draft assignments that are better aligned with class. Another does a first pass on grading. A third compares the course log with the course outline and gives me weekly reviews of what I missed. Students never interact with these three, and I review everything before it goes out. Finally, a team of agents conducts the final oral interviews. For transparency, the instructions for all of these agents are published on GitHub, where students can inspect them.

- **Time savings are real.** A task that took days now takes hours. That time went back into feedback: every student got individual written comments on every assignment, plus a class-wide technical note.
- **Keeps me honest.** A midpoint review of my recordings against my published outlines showed, in all three courses, topics silently dropped, promises to students left open, and assignments that had drifted from "implement" to "extend or measure". I might not have seen that on my own.
- **It (still?) needs a human gate.** Assignment feedback is not written until I have read a preliminary report the agent produces, and given my own editorial direction. The agent's drafts also had errors I caught only by checking (the cause was typically poorly worded prompts or conflicting information such as dates).

My policy, in place from the first day, allowed a transition from "attempt this without AI" on selected exercises to "use it, disclose it, and submit your prompts and responses". Disclosure worked: students volunteered it once it carried no penalty. Collecting the full prompts afterward did not; I had to chase them.

## 2. Assessment and integrity

Take-home code no longer measures whether a student can write code. Mechanical correctness was high across the board. What separated students was evidence: hand traces, measured numbers next to claims, a defended design choice. In one COMP 363 assignment about a quarter of the class answered from theory rather than from their own measurements (they plotted $n\log n$ instead of measuring performance with `time_ns()` or similar; the fault is probably mine, because I could have worded the experimental requirement more clearly).

What I tried:

- **Ungrading with reflections** at midterm and at the end, where students propose a grade and I check it against attendance and submission records. The gap between self-assessment and the record is itself informative.
- **Prompt as the deliverable.** The final assignment (in effect a take-home final exam) in all three courses asks for a prompt that gets an AI to produce a specified program, with the prompt evaluated.
- **Oral exams** conducted by agents in all three courses, which are working well. Students can opt out and have their final oral with me instead. Of about 55 students this term, only 5 asked for the "real Leo" oral interview.
- **Measure-and-explain assignments** (timing studies, hand traces of the class's own example) in place of implement-from-scratch.

## 3. Content and learning outcomes

Without AI, students must still be able to trace an algorithm by hand, read code and say what it does, and tell whether an answer is right. I use the pilot and autopilot analogy with them. In a live demo, a naive prompt for Borůvka's algorithm returned plausible code that broke every convention of the course, and a second prompt with the full assignment specification still returned Kruskal's. Only students who had written Borůvka themselves could tell.

What has become more important: specification, testing, reading and judging tool output, and writing. Docstrings and comments are now also prompts. When the required content was done, COMP 363 students chose to spend the remaining time on prompt writing and agent harnesses.

Evidence of workplace readiness: I have student testimony, not employer data. Students told me candidly that they skim AI output under deadline, triage courses they consider easy, and fear hidden gaps in what they know.

## 4. The curriculum as a whole

- **Sequence:** move specification, testing and code reading earlier (COMP 170), and treat hand-tracing as a standing skill through 271 and 363. In 363, I would compress the breadth of algorithms implemented and expand verification and analysis.
- **What I want from upstream:** students who arrive in 363 with Big-O vocabulary and both graph representations already in hand; I found myself assuming things no earlier class of mine had taught. This is also an argument for merging COMP 272 and 363.
- **Consistency:** my own three courses have had an AI policy since the first day of the term, but it may differ from what students experience elsewhere. They see different rules in every course, and they told me so. A common departmental baseline (disclose, keep the log) would help.
- **Equity:** my finals say "your preferred AI system", which assumes every student has a capable one. I have no evidence they do. The department should recommend or standardize a tool. We are catastrophically late with the BYOD policy; let's not fall behind on BYOA[gent] as well.
- **Support:** new assessment practices (such as oral exams) do not scale with instructors' available time. We need to look at new tools such as oral exam agents. The university is considering investing in an outside tool for oral exams, when one is already available on campus.

## 5. Blue sky

Fewer courses organized around writing code, more around specifying, verifying and explaining it. More work done in the room and less at home: I asked students to imagine one full day on campus per course with no homework, and they took the idea seriously. Assessment by conversation and demonstration rather than by submitted artifacts.