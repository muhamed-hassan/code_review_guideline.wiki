. Multi-branching strategy is used alongside Git over (Github, Gitlab, ...)
. New copy is made of source code using a new branch forked from `master-branch` named `feature-branch_jira-ticket-number`
. A pull request shall be made upon completion from juniors or seniors, and point this PR to `master-branch`
. Code review SHOULD BE DONE via a Senior Java developer [backend]

Guide [production code only, AKA money]:
. Validating the `feature-branch` correctness as a black box, using jira ticket as a reference. [Have a local copy on your machine as a reviewer for full control]
. Check the written code to see, is it well formatted via the IDE's formatter for the future readability purposes.
. Check the written code to see, is it well structured as the [Java Architect] planned or not, to eliminate the code pattern anamolies.
. Check the written code to see, if a better way of something can be used or not.
. Use a polite way to give a reasonable amount of time to your teammates to think/reasoning about what you have found so far, and your way from the original references [docs] to prove it before declaring it to them. 