![wp3082324](https://user-images.githubusercontent.com/17825804/219570835-70b01996-8d34-455a-a506-adcad49234d4.png)

***

# Plan 📒:

* [Multi-branching strategy](https://en.wikipedia.org/wiki/Branching_(version_control)) is used alongside [Git](https://en.wikipedia.org/wiki/Git) over [Github](https://en.wikipedia.org/wiki/GitHub)

* Configure the [SCM](https://en.wikipedia.org/wiki/Source_Code_Control_System) server as [Github](https://en.wikipedia.org/wiki/GitHub) to make a mandatory pre-check to stop the merge to the `master-branch` until the approval ✅ of the [pull request](https://en.wikipedia.org/wiki/Distributed_version_control#Pull_requests)

* New copy is made of source code using a new branch forked from `master-branch` named `feature-branch_ticket-number`

* You have to [validate](https://en.wikipedia.org/wiki/Software_testing) the `feature-branch` correctness ✅ as a black box, using the ticket as a reference before submitting the pull request

* A [pull request](https://en.wikipedia.org/wiki/Distributed_version_control#Pull_requests) SHOULD BE MADE upon completion from juniors or seniors, and point this [PR](https://en.wikipedia.org/wiki/Distributed_version_control#Pull_requests) to `master-branch` for merging later upon full approval ✅
  - The ticket state shall be changed according to this [flow](https://github.com/muhamed-hassan/safe_planet/wiki/Tickets-(Working-Item-%5BSmall-unit-of-work-known-as-task-to-be-done-via-a-human-resource%5D)-flow-since-planning-and-writing-till-starting-point) upon being ready for review
  - The **1st reviewer (approver)** shall [review 👀](https://github.com/muhamed-hassan/code_review_guideline/wiki/Guideline-%F0%9F%91%8C#guide-for-day-to-day-work-as-a-reviewer-over-production-code-only-aka-money-) and approve ✅ the [pull request](https://en.wikipedia.org/wiki/Distributed_version_control#Pull_requests) which is done via a [`Senior (Java | JavaScript) Developer [backend | web-frontend | mobile-frontend]`](https://github.com/muhamed-hassan/safe_planet/wiki/Legal-and-Ethical-Development-Specialization)
  - The **2nd approver** shall approve ✅ the [pull request](https://en.wikipedia.org/wiki/Distributed_version_control#Pull_requests) which is done via a **`Java Architect`** and merge it to the `master-branch`
    - [Codebase](https://en.wikipedia.org/wiki/Codebase) auditing. 

*** 

# Guide for day to day work as a REVIEWER [over production code only, AKA money 🤑]:

* Under this directory `src/main/**` 🤑, but note that Test-code ([unit](https://en.wikipedia.org/wiki/Unit_testing) and [integration](https://en.wikipedia.org/wiki/Integration_testing) tests) will be in the future 😂 🤣 😉 🤖 💩 ☠ when a stable trusted verified complete software is made, also note that current stuff in our world are running via the mercy of Allah (Our GOD, the ONLY creator of this universe) and will always. Just good intention mate 😇

* [Validating](https://en.wikipedia.org/wiki/Software_testing) the `feature-branch` correctness ✅ as a black box, using the ticket as a reference. 
  - Have a local copy on your machine as a **reviewer** for full control

* Check the written code to see: 
  - Is it well formatted via the [IDE's formatter](https://github.com/muhamed-hassan/code_review_guideline/wiki/IDEs-formatters-examples:) for the future readability purposes?
  - Is it well structured as the **[Java Architect]** planned or not, to eliminate the code pattern anomalies to deliver a live [documentation](https://en.wikipedia.org/wiki/Software_documentation) at the end without the need to waste time on handover sessions 🤮 because it's non-sense bull shit?
  - Is it a better way of something can be used or not?
    - Use a **polite** way to give a reasonable amount of time to your teammates to think/reasoning about what you have found so far, and your findings from the original references [docs] to prove it before declaring it to them

* When you identifies an issue, then you have to do it and take your time ⌛ to understand its [POV](https://en.wikipedia.org/wiki/Point_of_view_(philosophy)). Beside that it's better to have a look at [CODE-REFACTORING](https://en.wikipedia.org/wiki/Code_refactoring).

***

![o7tf2qluvso71](https://github.com/user-attachments/assets/502dd266-0646-4942-a71b-307aa201be30)

***

![characteristics-of-good-quality-code](https://github.com/user-attachments/assets/b979a869-6d4d-4bd3-8141-cab605151cfe)


