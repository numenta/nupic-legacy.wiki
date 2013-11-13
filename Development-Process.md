* * *

#### WORKING DRAFT

* * * 

This page details the proper process for submitting code into the NuPIC codebase. 

> Change on the project SHALL be governed by the pattern of accurately identifying problems and applying minimal, accurate solutions to these problems.

### Defining the proposed change

- The user SHOULD seek consensus on the accuracy of their observation, and the value of solving the problem, using the [NuPIC mailing list](http://numenta.org/lists).
- To initiate changes, a user SHOULD log an issue on the project Platform issue tracker.
- The user SHOULD write the issue by describing the problem they face or observe.
- Users SHALL NOT log feature requests, ideas, suggestions, or any solutions to problems that are not explicitly documented and provable.

By following the guidelines above, the release history of the project SHALL be a list of meaningful issues logged and solved.

### Doing the work

- To work on an issue, a Contributor SHALL fork the project repository and then work on their forked repository.
- To submit a patch, a Contributor SHALL create a Platform pull request back to the project that references the originating issue using [keywords in commit messages or pull request descriptions](https://help.github.com/articles/closing-issues-via-commit-messages).
- A Contributor SHALL NOT commit changes directly to the project.
- To discuss a patch, people MAY comment on the Platform pull request, on the commit, or elsewhere. (Major discussions about the validity of the initial idea should have been vetted on the [NuPIC mailing list](http://numenta.org/lists).)
- To accept or reject a patch, a Reviewer SHALL use the Platform interface.
- Reviewers SHALL NOT accept their own patches.
- Reviewers SHALL merge correct patches rapidly.
- The Contributor MAY tag an issue as "[ready](https://github.com/numenta/nupic/issues?labels=ready)" after making a pull request for the issue.
- Reviewer SHOULD ask for improvements to incorrect patches and SHOULD reject incorrect patches if the Contributor does not respond constructively.
- Any Contributor who has value judgments on a correct patch SHOULD express these via their own patches.


* Much of the content for the page was borrowed from the [0MQ Collective Code Construction Contract](http://rfc.zeromq.org/spec:22).