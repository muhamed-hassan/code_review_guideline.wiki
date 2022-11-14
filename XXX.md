# Plan:

* Multi-branching strategy is used alongside [Git](https://en.wikipedia.org/wiki/Git) over ([Github](https://en.wikipedia.org/wiki/GitHub), [GitLab](https://en.wikipedia.org/wiki/GitLab), [Bitbucket](https://en.wikipedia.org/wiki/Bitbucket), ...)

* New copy is made of source code using a new branch forked from `master-branch` named `feature-branch_jira-ticket-number`

* A [pull request](https://en.wikipedia.org/wiki/Distributed_version_control#Pull_requests) SHOULD BE MADE upon completion from juniors or seniors, and point this [PR](https://en.wikipedia.org/wiki/Distributed_version_control#Pull_requests) to `master-branch` for merging later upon approval

* Code review SHOULD BE DONE via a **Senior Java Developer [backend]**

[Jira](https://en.wikipedia.org/wiki/Jira_(software))

*** 

# Guide for day to day work [over production code only, AKA money]:

* Validating the `feature-branch` correctness as a black box, using [Jira](https://en.wikipedia.org/wiki/Jira_(software)) ticket as a reference. [Have a local copy on your machine as a **reviewer** for full control]

* Check the written code to see, is it well formatted via the IDE's formatter for the future readability purposes

* Check the written code to see, is it well structured as the **[Java Architect]** planned or not, to eliminate the code pattern anomalies

* Check the written code to see, if a better way of something can be used or not

* Use a polite way to give a reasonable amount of time to your teammates to think/reasoning about what you have found so far, and your way from the original references [docs] to prove it before declaring it to them