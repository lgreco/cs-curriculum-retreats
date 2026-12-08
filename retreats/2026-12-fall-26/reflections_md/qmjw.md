1. Teaching practice: how AI has changed your classroom, your AI policy, your own use of AI.

I don't use AI nearly enough, partly because Loyola provides no funding (except for copilot).

In Comp 317, I allow the use of AI in writing papers, but have seen limited use of it. I warn students that if they just feed the assignment into, say, chat-GPT, they will get a response that flip-flops between responses. When someone submits a paper that flip-flops between responses, it gets a mediocre grade. Most papers seem to have the kinds of errors that students typically make.

In Comp 343 and 312, I allow the use of AI. For 312, AI is just another development tool. In 343, there are two kinds of assignments: using the Mininet emulator and writing an actual protocol implementation. In the Mininet case, I strongly favor the use of AI. In the protocol case, what I receive almost always looks like it's hand-generated, but again it's hard to be sure.

---

2. Assessment and integrity: what you evaluate, which assessments still measure what you intend, and any alternative formats you've tried.

In summer 2025, in my online Comp 343, for the first time most students scored in the 90%'s. In past years the median has been in the high 70%'s. I changed several problems, but this did not change the score distributions in Fall 2025, leading me to suspect that AI use was the culprit.

I am still working on this.

---

3. Content and learning outcomes: what you've changed, what students must still do without AI, what has become more important to teach.

Concepts continue to be the most important thing to teach. But, that said, maybe in some courses those concepts are irrelevant?

In Comp 343, concepts are still important. Likewise in any course on complexity or cryptography or algebraic coding or logic (as in the halting problem). And most coursework on algorithms.

---

4. The curriculum as a whole: the foundational sequence (COMP 141, 163, 170, 264, 271, 272, 363), what would make your downstream courses more productive, consistency across sections, equitable access to tools, and the support you would need.

When Niklaus Wirth wrote "Algorithms Plus Data Structures Equals Programs", that's actually how one wrote software: one decided on the algorithms and the data structures, and that was 80% of the work.

No more. We should teach students how to use AI to generate code from early on. Maybe from 271, maybe from 170.

We now have two data structures courses. We don't need that. I would not object to keeping one, but covering only the core data structures: self-expanding arrays, linked lists, bucket hashing, binary trees, maybe tree balancing and Bayer trees. Or ditch B-trees for red-black trees.

Comp 272 should become a programming-project course. And probably stay in Java, versus Python. This course would use AI extensively to write code.

---

5. Blue sky: how you would redesign the curriculum if you were free of legacies and constraints.

I'd make major changes to Comp 271. O(n^2) vs O(n log n) is still important, and so are self-expanding lists, hashing, and simple binary trees. But the role of data structures in software engineering has passed a long long time ago. We should try not to let the door hit it on the way out.

I am not opposed to keeping 170 as it is.

I would also like to see more real-world examples in Comp 163, in particular Diffie-Hellman-Merkle key negotiation. This should not "feel" like a math course.
