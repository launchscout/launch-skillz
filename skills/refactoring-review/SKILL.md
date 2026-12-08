---
name: refactoring-review
description: This skill reviews code for potential refactoring opportunities and suggests improvements.
---

Please review all of the code in this PR (or a larger set of code if so directect). We want all of our code to clearly express it's intent, be easy to read and understand, and be as concise as possible. All code should live in the most appropriate file or module, following the project and community conventions to arrive and the most obviously guessable location. What, if any of the code needs improvement? Focus on the most complex sections of code. Note any names of variables or functions that don't clearly convey their purpose. For any comments, ask yourself if there is a way to refactor the code in such a way that the code itself became so obvious and clear that the comment was no longer needed. Be sure to read both tests and implementation, as readability and maintainablity of both is equally important. We want only the amout of tests necessary to specify the behaviour of our code, if there are more tests than necessary suggest ways to consolidate or eliminate them. 

When you've come up with the list of ideas, narrow them to the top 5 (or other number if so directed) and implement them. When finished, follow the usual process of running tests or required precommit checks from the project-workflow, and commit and push your changes either to the current PR if you are working in one, or start a new one if not. Add a comment to the PR with your findings, what changes you made, and why.

