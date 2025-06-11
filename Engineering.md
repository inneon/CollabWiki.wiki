Here are the best engineering practices that we use. Specific topics are covered in specific sub-pages, but here is some general good advice:

1. TDD. All changes must be accompanied by the appropriate level of testing. Follow the principles of the test pyramid and favour unit tests and API tests over E2E tests

  * TDD encourages good and simple design

  * TDD gives us confidence to refactor and improve code

2. [First make the change easy, then make the easy change](https://www.adamtal.me/2019/05/first-make-the-change-easy-then-make-the-easy-change)

  * There are lots of examples where existing code is complex,  difficult to understand and untested. Look for opportunities to rename functions, split them, align with the domain model

  * Refactor and simplify code before you make your change 

  * Refactor and simplifying code is part of your day job

3. Code and [[Domain model]]s MUST align

  * Changes to the code should follow from the models
  * If the code changes outside of the models then the documentation must be updated
4. Focus on small slices of value. This applies not just to the stories themselves but in the subtasks, as a rule:

  * Focus on functionality first

  * Focus on the simplest, and most basic happy paths first

  * Then performance requirements

  * Be kind to yourself, A lot of this comes naturally out of the TDD approach. Don’t think about two things at once. Do one thing, and create a subtask for another.

5. Favour [dark launches](https://martinfowler.com/bliki/DarkLaunching.html) and [branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html) over feature flags

  * Feature flags are often a sign that you are not delivering a thin slice
  * Feature flags should be reversible. If it isn’t it's either a “release” flag or most likely a bad decision. Release flags should be used sparingly and approved by a tech lead or staff engineer.
6. Do something to make the code better every day. 