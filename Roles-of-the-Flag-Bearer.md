# Roles of the NuPIC Flag-Bearer

* [Open Source Community Manager](#open-source-community-manager)
* [Scrum Master](#scrum-master)
* [NuPIC User](#nupic-user)
* [NuPIC Trainer](#nupic-trainer)
* [Engineer](#engineer)
* [Event Planner](#event-planner)

## Open Source Community Manager

The OS Community Manager (OSCM) deals directly with individual personalities of the community of contributors and users within the NuPIC mailing lists, IRC channel, and Github. Within this role, the OSCM resolves conflicts between the OS community and the Numenta team. As users interact with each other, the OSCM should encourage them to properly report bugs and feature requests following the proper processes defined in the NuPIC Wiki.

Some other responsibilities of an Open Source Community Manager are below.

### Process Contributor Licenses

As new users sign the contributor license to become NuPIC contributors, the OSCM is responsible for processing their forms and taking the following actions:

1. Review the executed PDF to ensure the validity of all user-entered text (Github username, full name, email address, etc.).
1. Save the executed PDF into Google Docs (the "numenta.org" account), adhering to the current file name structure, which includes the contributor name.
1. Update the [contributor list](https://github.com/numenta/numenta.org/blob/gh-pages/resources/contributors.csv) with the new contributor information.
1. Invite the new contributor to the [nupic-hackers](http://lists.numenta.org/mailman/listinfo/nupic-hackers_lists.numenta.org) mailing list
1. Add the contributor to the [Open Source Contributors](https://github.com/orgs/numenta/teams/open-source-contributors) Github Team

### Handle Committer Promotions

1. Hold or moderate votes on [nupic-commit](http://lists.numenta.org/mailman/listinfo/nupic-commit_lists.numenta.org).
1. Update committer status on the [contributor list](https://github.com/numenta/numenta.org/blob/gh-pages/resources/contributors.csv).
1. Send email announcement to [nupic-discuss](http://lists.numenta.org/mailman/listinfo/nupic_lists.numenta.org).
1. Update [Github Teams](https://github.com/orgs/numenta/teams) to reflect change.
1. Send a care package to new committer with signed copy of On Intelligence.

### Manage Mailing Lists

It's important to read every message sent to each mailing list maintained by NuPIC:

- [nupic-discuss](http://lists.numenta.org/mailman/listinfo/nupic_lists.numenta.org)
- [nupic-theory](http://lists.numenta.org/mailman/listinfo/nupic-theory_lists.numenta.org)
- [nupic-hackers](http://lists.numenta.org/mailman/listinfo/nupic-hackers_lists.numenta.org)
- [nupic-commit](http://lists.numenta.org/mailman/listinfo/nupic-commit_lists.numenta.org)

Not all messages deserve a response, but open questions should be answered. Sometimes just directing someone else in the community to answer a question is sufficient. Some messages need to be turned into tickets, others should be directed to other mailing lists.

This also includes recognizing when a [VOTE](Contributor-Model#52-voting) needs to occur over a issues, monitoring votes carefully, and ruling over any contention involved in voting situations.

Mailing list management responsibilities also include [dealing with spam messages](Mailman-Spam-Filtering), helping people subscribe and unsubscribe from the lists, and helping them change their email addresses.

### Maintain Standard of Documentation

There are three main areas of documentation that are maintained and moderated by the OSCM:

- [numenta.org](http://numenta.org/)
- [NuPIC Wiki](https://github.com/numenta/nupic/wiki/)
- [Public APIs](http://numenta.org/docs/)

The numenta.org website needs to be kept up-to-date with respect to events, current news items, and blog posts. If there are any procedural or community changes that occur, other static content may need to be updated as well.

The NuPIC Wiki is probably the most important source of information and documentation available to NuPIC users and contributors, so it really needs to be continuously reviewed and kept updated. It almost always has areas where content needs to be added, and constant organization is necessary to fight away the chaos of a community-generated documentation system. The OSCM is responsible for moderating and maintaining the entire wiki, especially the most visible pages ([Home](Home) and one-level-down pages).

It is also the OSCM's responsibility to ensure the automated API docs for NuPIC and NuPIC.Core are rendered in HTML properly, visually appealing, and hosted and linked properly on <http://numenta.org/docs>.

### Publish As Much as Possible

This includes:
- [NuPIC Sprint Planning Meetings](https://www.youtube.com/playlist?list=PL3yXMgtrZmDrtAuw9jJCNbaJmW3nSD3hC)
- [Hackathon Videos](https://www.youtube.com/playlist?list=PL3yXMgtrZmDoHTTIqUYHT3pTrw0dbb1FQ)
- [NuPIC Open Office Hours](https://www.youtube.com/playlist?list=PL3yXMgtrZmDqsqo6hytKjhrkfFNEYDqfn)

### Social Media Marketing

The OSCM is responsible for the public interactions on multiple social media networks like [Twitter](http://twitter.com/numenta), [Facebook](https://www.facebook.com/pages/Numenta/321559142118), [Google+](http://plus.google.com/+NumentaOrg), [Flickr](https://www.flickr.com/photos/nupic/), [YouTube](http://www.youtube.com/channel/UC8-ttzWLgXZOGuhUyrPlUuA), [Meetup](http://www.meetup.com/Numenta-Platform-for-Intelligent-Computing-Events/), etc.

Important news, interesting developments, [blog posts](http://numenta.org/blog/), [news items](http://numenta.org/news/), etc. should be transmitted over these networks.

### [Contributor Recruitment](nupic-consumer-engagement-strategy)

## Scrum Master

A Scrum Master (SM) arranges work for NuPIC developers based upon feedback from the community and requirements defined by Numenta engineers building products upon NuPIC. The SM makes long-term plans to provide a vision for OS contributors, so they can understand what work most valuable for the project at any point in time. For example, based on community feedback, the current [NuPIC.Core extraction plan](nupic.core-Extraction-Plan) was created to help rally the community behind a commonly created goal.

As a part of this role, the SM also plans 2-week sprints of work for team members, prioritizing the most important tickets within the current or upcoming sprints. It also falls upon the SM to attempt to find contributors willing and capable of working on specific tasks, so a strong familiarity with the NuPIC community is necessary.

Sprint Planning meetings are hosted by the Scrum Master remotely, ensuring that anyone currently contributing to NuPIC are able to participate in the planning meeting. Currently, this is done using Google Hangouts, and supplemented by chat over IRC. These planning meetings are archived on YouTube for future reference, and the SM is responsible for transcribing important information from the sprint planning meetings to the [nupic-hackers mailing list](http://lists.numenta.org/mailman/listinfo/nupic-hackers_lists.numenta.org) to a broader audience if necessary.

As a part of general sprint maintenance, the SM must maintain the proper Milestones in Github to represent the current and upcoming sprints in all Github repositories maintained in support of NuPIC. The repositories required to be maintained by the SM are listed in the [NuPIC Repositories](NuPIC-Repositories) wiki page. These issue trackers associated with all these repositories need to be kept current when sprints change.

Sprint planning requires that all current pull requests for all monitored repositories be reviewed at the end of each sprint. During the Sprint Planning Meeting, the SM reviews all outstanding issues from the current sprint and moves them either to the backlog (if they are considered unimportant or unnecessary for the upcoming sprint) or into the upcoming sprint so work can continue. Conversations about ambiguous or confusing issues come up in the Sprint Planning Meetings, which should be moderated and initiated by the SM. After the planning meeting is complete, the SM should hold a retrospective of the ending sprint to see if any processed need improvement.

## NuPIC User

An important, yet overlooked, role of the Flag-Bearer is that of a NuPIC user. It is important that issues faced by typical users of the system are familiar to someone in this role, so using NuPIC is essential to make connections with the current community members trying to use NuPIC to solve their problems.

One great way to do this is to create tutorials and screencasts.

## NuPIC Trainer

The Flag-Bearer should attempt to create quality tutorials, screencasts, and example codebases for NuPIC users. This involves becoming a [NuPIC User](#nupic-user) and illustrating how to solve a particular problem with NuPIC. The NuPIC community expects the person in the Flag-Bearer role to be an expert with NuPIC (even if they are not!), so self-education is an important aspect to this role. The best way to learn something is to try to teach it.

## Engineer

Ideally, the Flag-Bearer will also have the ability to work within the NuPIC codebase as well. There are things that come up when attempting to put together tutorials that need to be fixed or improved. This is a good opportunity for this person to educate themselves about how NuPIC works and what it takes to make changes to the codebase. Especially with regards to the [Scrum Master](#scrum-master) role, it's important to empathetic to the plight for other contributors working on NuPIC, and there is no better what than to develop it as well.

Additionally, it is the Flag-Bearer's responsibility to ensure the tooling exists for NuPIC projects to run continuous integration, that problems within those pipelines are reported properly, and that the status of all repositories, PRs, and supporting services are easily available to the NuPIC development and user communities. This puts a log of engineering responsibility on the FB to ensure tooling is up-to-date and functional.

## Event Planner

Last, but certainly not least! The FB is responsible for planning, coordinating, and executing all NuPIC-related events such as Meetups, Hackathons, and Workshops. This is a big job, and should not be underestimated. There is an entire page devoted to [hackathon planning](Hackathon-Planning-Checklist). Meetups can also be very time-consuming to plan and coordinate.

As NuPIC is a global community of programmers and enthusiasts, it is important to try to make NuPIC events available in a live-streamed format, or at the very least to record, edit, and publish quality videos and audio events within a week after the event. This can take a lot of time when videos need to be edited.

This also includes any seasonal events we might end up putting on, like [Season of NuPIC](http://numenta.org/son/), which takes a lot of time to coordinate and assign students to mentors.