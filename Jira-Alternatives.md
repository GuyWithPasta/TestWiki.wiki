# Jira Alternatives

In order to better understand the status of multiple sections of the game, we need what is essentially a virtual whiteboard containing said sections and their statuses. As such, below are a list of the potential services we could be using:

| Product Name | Link                          |
|--------------|-------------------------------|
| Backlog      | https://backlog.com/features/ |
| Trello       | https://trello.com/           |
| Asana        | https://app.asana.com         |

## Pricing

Probably the most important aspect about working with projects. Pre-existing restrictions **require** that this is "free", so not much to discuss there.

## Features

This will be extensive, so I've separated the features by category. Will the categories be remotely useful? Who's to say?

The software we use to manage this project must have the following traits:
1. Ability to fully define a task
2. Ability to organize tasks in a variety of methods, such as completion or sector of command
3. Ability to assign tasks to specific users
4. Ability to mark tasks and/or subtasks as blocking/being blocked by other tasks, or any other method of task-ordering

Anything additional to this is optional or frivolous.

### Task Defining and Organization

In Trello, "Cards" represent each task to be completed. Each Card has a few attributes, such as a subject, description, list of sub-tasks, colored Labels, due dates, and file attachments. Each Card can also be placed in a Label to define the current progress of said task. Each label is fully customization to include any sort of sub-status we desire. A collection of Cards and the labels they are in is called a Board, of which we can have 10. Cards can still be linked to card in other Boards.

In Backlog, "Issues" represent each task to be completed. Each Task has a Meta Type (such as Task or Bug), subject, description, personalize sections called Category and Milestone, Priority, Status, Resolution, and Due Dates. These tasks can be easily filtered out using the above attributes. 

### Assigning Tasks

All of them do it. It's kinda the point.

Trello allows users to Watch a Card without being assigned to it. This allows the Watchers to receive updates on a Card without being assigned to it.



### Task Linking

Trello has no native support for Card Linking. However, each Board can have one "Power-Up", or community-created add-on. We are currently considering "Card Dependencies by Screenful" to allow Cards to be considered Blocked By, Is Blocking, Is Related To, Is Child/Parent Of, and Is Duplicate To another Card. In our testing, this change is reflective, meaning that a change to one Card makes the appropriate change in the Target Card as well. In addition, this also adds links to the Card, allowing for quick navigation to see the Card responsible. Unfortunately, there does not appear to be a way to automatically resolve these dependencies if the card is moved to a "Complete" List, so each dependency needs to be resolved manually on one of the Cards upon Completion.

Backlog does have native support for this, but is locked behind a paywall.

Asana does have native support for this, but is locked behind a paywall.

### Others

Trello has the ability to set up "rules" to automatically manipulate Cards and the details therein based on actions taken by the users. Trello also has "Butler", a machine-learning AI to recommend additional rules to assist.

Backlog has GitHub, Slack, and Google integrations as well as its own Wiki page to edit. It also has some storage space for general files.

Asana can create subsubtasks for the subtasks. Asana also has numerous add-on that are unlimited as long as it isn't marked as premium.