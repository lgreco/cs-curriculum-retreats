# Survey Responses: AI, Teaching, and the Computer Science Curriculum

## 1. Teaching Practice

**How has AI changed the way you run your classroom: lectures, labs, office hours, communication with students?**

In general, even before AI, I was spending considerably more time doing things interactively in class.

Very few students have been coming to office hours over the years. Unless something is particularly sensitive, students prefer to discuss things with me directly in class or immediately before or after class.

As for how AI has changed things, this is highly course-specific. In my writing-and research-focused courses, we have been talking about the continued importance of libraries and trusted resources. We use tools that support retrieval-augmented generation (RAG) to work from reliable sources and engage in proper evidence extraction and synthesis.

**Do you have a stated AI policy for your courses? What has worked, and what hasn't?**

AI has primarily changed the speed at which students can take shortcuts.

My policies, which predate AI, have always emphasized that I can determine whether students have acquired the requisite knowledge through written exams.

I also have clear language in my course policies stating that, if I have any doubts about a student's participation in or knowledge of the work performed, I reserve the right to interview the student and adjust the grade on the spot, potentially to zero. I rarely have occasion to conduct such interviews.

Again, AI has changed very little for me in this regard, as I have long had to contend with resources such as Stack Overflow and sites that facilitate academic dishonesty.

**Have you used AI yourself to prepare materials, give feedback, or support students? What did you learn?**

Absolutely. Although I have developed my own instructional materials for decades, I continue to refine them. AI has helped me streamline these materials, edit them for consistency, and incorporate more modern elements, such as live coding within the lecture materials themselves.

## 2. Assessment and Integrity

**How has AI changed the way you evaluate student work and engagement?**

It has not fundamentally changed how I evaluate student work and engagement.

**Which of your assessments still measure what you intend them to, and which no longer do?**

This is a complex question. Assessment is fundamentally about measuring learning outcomes.

Not all of my courses require formal assessment through examinations, especially since many are project-based. The appropriate means of assessment depends on the learning outcomes of the individual course.

**Have you tried alternative formats (oral exams, in-class work, process logs, code walkthroughs, version-history review)? With what results?**

In most of my courses, nearly everything is done in class. Even the last time I taught COMP 170 (many years ago), we did everything in class: a little bit of lecture, a little bit of lab work, a little bit of presenting, and a bit of live critique to help students improve on the spot.

A part of me wishes we could follow a model used in music, which I am studying at Loyola. You can either play or not play your instrument. You can either read or not read music. You are expected to be able to memorize and perform. Interestingly, this discipline does not seem to have the same magnitude of AI-related challenges that we do, in large part because of its emphasis on mastery of instruments and musicianship.

Unfortunately, we cannot make everyone audition for computer science (and would likely have a much smaller student population if we did), but we should think about how we could incorporate some of these elements into our program as an annual expectation of students. There is something to be learned from disciplines in which students are regularly expected to demonstrate their abilities through actual performance.

## 3. Content and Learning Outcomes

**Have you changed the deliverables or emphasis of your courses in response to AI developments in your field? How?**

We spend considerably more time on activities in class that emphasize human engagement and participation. Programming assignments have always presented a challenge when completed entirely at home. We simply do not know what students are actually working on or the extent of their individual contributions.

**What must students still be able to do without AI by the end of your course, and why?**

Students in my courses must be fully accountable for their work and be able to explain it.

We follow the updated ACM standards on authorship, which emphasize that human authors must be accountable for their work.

Students will ultimately be expected to assume this accountability when they enter industry or pursue academic careers, where work generated entirely by AI may be subject to even greater scrutiny.

**What has become more important to teach because of AI (reading and evaluating code, specification, testing, debugging, judgment about tool output)?**

My lecture notes emphasize that reading and understanding code will become increasingly important going forward. Writing clear specifications will be even more important. We also emphasize engineering judgment and producing systems that actually work.

This is one area where I think our department needs improvement. I would like to see every course incorporate some form of mini-capstone experience so that students can confidently say, “I built this.” If they can also say, “I know how it is built,” that is even better.

A culture of provenance and reproducibility remains elusive. These are important practices that we should be cultivating throughout our curriculum.

**Do your courses, as currently planned, prepare students for an AI-mediated workplace? What evidence do you have, from employers, alumni, or students?**

This is still a work in progress for me. However, given that I work on AI-driven software engineering and study the practice of it, I am known among employers in both industry and the national laboratories as someone who trains students in modern computing and software engineering practices.

This is something I have been doing for decades and is by no means limited to AI.

## 4. The Curriculum as a Whole

**For the foundational sequence (COMP 141, 163, 170, 264, 271, 272, 363): where should topics be added, compressed, reordered, or retired?**

I covered many of my thoughts on this in our recent faculty meeting through a strawperson proposal to the Computer Science Department.

- COMP 141:The case for this course is easy to make. As a developer, you can hardly work with an agentic system today without seeing Unix commands flying in your face. A lack of literacy in this area puts students at an immediate disadvantage.
- COMP 163:This is a tougher sell. The material isimportant, but it often feels disconnected from what we do throughout the rest of the major. We need to think about how to better integrate this material with the broader curriculum.
- COMP 264:The case for this course is also easy tomake. Much of what is happening in AI would not be possible without advances in computer systems. Systems is also one of the areas that is surprisingly future-proof. People continue to develop hardware with specialized capabilities for which supporting software, including embedded software, may not yet exist. Knowledge of computer systems, operating systems, and low-level programming techniques remains important. Even at the national laboratories, systems software and scientific software benefit greatly from this knowledge, particularly when it comes to performance tuning.
- COMP 271/272:It was a nice idea to create more roomfor advanced data structures.

However, this has also made it more difficult to attract students from other disciplines into our departmental offerings. Bioinformatics and data science went their own way with COMP 231 because COMP 271/272 do not necessarily contain the right material for their disciplines. If we are going to continue with a two-course sequence, I would seriously consider repositioning COMP 272 as a course on data structures for AI and machine learning, as opposed to what is effectively a lighter algorithms course focused on traditional computer science data structures.

- COMP 363:I have no specific comments about this courseat present, but rethinking COMP 272 could allow COMP 363 to take on a more distinct character.

**What changes do you want to see in the foundational sequence that will make your downstream courses more productive? (This is a question I ask at every retreat.)**

Make the foundational sequence as lean as possible and straightforward to complete within two years.

Make the 300-level curriculum more area-focused, with a uniform prerequisite of having completed the foundational sequence. This would give students greater flexibility in pursuing their interests while also making it easier for the department to develop and schedule upper-level offerings.

**Are we consistent enough across sections and courses (AI policies, expectations, tools) that students experience a coherent program?**

I do not know. I do not have sufficient visibility into practices across all sections and courses to make that determination.

**Do all students have equitable access to the AI tools our courses assume? Should the department provide or standardize tools?**

No, they do not. While Microsoft Copilot provides a common baseline of access, I do not consider equitable access to what I regard as an inferior tool to be a satisfactory solution.

We are working to build an AI inference service within the department, similar to what Argonne National Laboratory provides for its researchers:

https://www.alcf.anl.gov/ai-inference

Having such a service would also address many of the concerns about handing our data over to AI companies.

I would like to see the department provide its own free inference service. At the university level, I would like to see access to high-quality AI services from OpenAI, Anthropic, or other providers, with appropriate assurances regarding data privacy and usage.

Services such as Perplexity and Duck.ai are also worth exploring as possible models for providing broader access to multiple AI models with appropriate privacy protections.

**What support would you need (time, training, tools, etc.) to make the changes you think are necessary?**

I do not require additional personal support at this time. I am already several years into using AI, dating back to my first weeks as department chair.

## 5. Blue Sky

**If we were free of operational legacies and administrative constraints, how would you redesign the curriculum to best serve our students?**

I would focus on the following changes:

- Simplify the foundational sequence, making it more accessible and easier to complete within the first two years.
- Reduce the footprint of required 300-level coursework by emphasizing areas of computer science, as opposed to requiring specific courses that may no longer be necessary for everyone.
- Make it easier for the department to schedule a distinct 300-level undergraduate experience and a distinct 400-level graduate experience. Our ability to do this is presently limited by the structure and requirements of the undergraduate curriculum.
- Serve PhD students through a primarily seminar-based doctoral curriculum, while requiring the existing area-focused master's-level courses prior to qualification.

I realize that the focus of this survey is primarily on undergraduate education. However, simplifying and improving the undergraduate curriculum would also create the conditions necessary for our graduate education and research programs to flourish.

We should be thinking about the curriculum as a whole rather than treating undergraduate, master's, and doctoral education as entirely separate problems.
