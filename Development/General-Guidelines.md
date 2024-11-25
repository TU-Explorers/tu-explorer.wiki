---
title: General Guidelines
---

# Time tracking

We keep track of the time we spend on the project and its features or tasks. In order to transparently do so, create tickets in the provided Gitlab project corresponding to the tasks you perform.

To log time write a comment on this issue with the `/spend` slash command. For example to log 2 hours and 15 minutes create this comment:

`/spend 2h15m`

You should see a message stating that you have added the given amount to the spent time of the issue.

In the wiki a [[Timetracking]] site is automatically added containing a statistical overview of the spent time per user and week.

If you make a mistake, you can remove booked time with `/spend -2h` for example. NEVER use `/remove_time_spent`! It will delete every users time. While GitLab supports an optional date argument to `/spend`, we do not accept that. You have to book all time in a timely manner. Therefore all time will be counted at the day you enter it in GitLab.

Gitlab also offers a UI for this. When viewing an issue, the right sidebar has a section called 'Time Tracking'. Unlike the console command, the GUI option allows you to set the date you spent the time on (i.e., you can record time as spent earlier than today) and delete time records.

# Issue Workflow

1. An issue is created (and put into the backlog), estimated, assigned and described at the beginning of the sprint.
2. The developer moves the ticket into Doing and creates a branch for the task. 
3. The developer implements the task. 
4. The developer creates a merge request for the branch and moves the ticket into Review. 
5. The developer asks for a code review by assigning the merge request to a reviewer. 
6. The developer notifies the reviewer(s) that the merge request is ready for review. 
7. The developer waits for the reviewer(s) to approve the merge request.
8. The developer merges the branch into the develop branch, deletes the branch and closes the issue.

# Naming Convention

As part of the project we have agreed that will use the most common language specific naming conventions for the used programming languages. The following describes conventions for [Python](https://peps.python.org/pep-0008/), [Java](https://www.oracle.com/technetwork/java/codeconventions-150003.pdf) and [JavaScript](https://developer.mozilla.org/en-US/docs/MDN/Writing_guidelines/Writing_style_guide/Code_style_guide/JavaScript). 

For feature branches opened as part of an issue, we will use the branch that is automatically generated from an issue and will be in the format `<gitlab issue no.>-<feature-branch-name>`.


Organization/Meetings/Artifacts/... do not follow any conventions.
