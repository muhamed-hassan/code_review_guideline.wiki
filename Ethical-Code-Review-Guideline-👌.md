# Plan 📒:

* Multi-branching strategy is used alongside [Git](https://en.wikipedia.org/wiki/Git) over ([Github](https://en.wikipedia.org/wiki/GitHub), [GitLab](https://en.wikipedia.org/wiki/GitLab), [Bitbucket](https://en.wikipedia.org/wiki/Bitbucket), ...)

* Configure the [SCM](https://en.wikipedia.org/wiki/Source_Code_Control_System) server ([Github](https://en.wikipedia.org/wiki/GitHub), [GitLab](https://en.wikipedia.org/wiki/GitLab), [Bitbucket](https://en.wikipedia.org/wiki/Bitbucket), ...) to make a mandatory pre-check to stop the merge to the `master-branch` until the approval of the [pull request](https://en.wikipedia.org/wiki/Distributed_version_control#Pull_requests)

* New copy is made of source code using a new branch forked from `master-branch` named `feature-branch_jira-ticket-number`

* A [pull request](https://en.wikipedia.org/wiki/Distributed_version_control#Pull_requests) SHOULD BE MADE upon completion from juniors or seniors, and point this [PR](https://en.wikipedia.org/wiki/Distributed_version_control#Pull_requests) to `master-branch` for merging later upon approval

* The reviewer (approver) shall merge the [pull request](https://en.wikipedia.org/wiki/Distributed_version_control#Pull_requests) to the `master-branch` upon approval 

* Code review SHOULD BE DONE via a **1** `Senior (Java | JavaScript) Developer [backend | web-frontend | mobile-frontend]`

*** 

# Guide for day to day work [over production code only, AKA money 🤑]:

* Under this directory `src/main/**` 🤑, but note that Test-code ([unit](https://en.wikipedia.org/wiki/Unit_testing) and [integration](https://en.wikipedia.org/wiki/Integration_testing) tests) will be in the future when a stable trusted verified complete software is made, also note that current stuff in our world are running via the mercy of Allah (Our GOD, the ONLY creator of this universe) and will always, just good intention mate 😇

* Validating the `feature-branch` correctness as a black box, using [Jira](https://en.wikipedia.org/wiki/Jira_(software)) ticket as a reference. [Have a local copy on your machine as a **reviewer** for full control]

* Check the written code to see, Is it well formatted via the [IDE's](https://en.wikipedia.org/wiki/Integrated_development_environment) formatter for the future readability purposes

* Check the written code to see, Is it well structured as the **[Java Architect]** planned or not, to eliminate the code pattern anomalies to deliver a  live documentation at the end without the need to waste time on handover sessions 🤮 because it's a bull shit

* Check the written code to see, Is it a better way of something can be used or not

* Use a polite way to give a reasonable amount of time to your teammates to think/reasoning about what you have found so far, and your way from the original references [docs] to prove it before declaring it to them