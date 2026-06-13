# Markdown Agile

I want to develop rules / guidelines around maintaining Agile tooling (backlog, sprint boards, etc) as a collection of markdown documents based around the Mermaid Kanban board in markdown. The idea would be that an AI agent coule be used to assist in maintaining.

## Unique ids

I've designed a way of creating unique ids using javascript:

    (new Date()).getTime().toString(36).toUpperCase()

This will generate an 8-character alphanumeric sequence that can be parsed to a date/time.

## "epics.md"

An "Epic" is a broader, more medium term goal (like a "minimum viable product" or a new feature) under which stories are created. The "epics.md" file lists the "Epics" under which to classify each story. Each epic in the list contains

* ID (see above)
* Title
* Description
* Estimated effort (?)

## "backlog.md"

The backlog would be a Markdown document that lists each story to be worked on. This is a ***living document***; the central source of truth for all intended work.

Each story listed in the backlog should include the following:

* ID (see above)
* Title
* Description
* Epic Id and Title
* A list of related stories giving the id, title, and relationship type for each.
* Acceptance Criteria as a numbered list

Any attachments (additional documentation, images, etc) necessary should be put in a folder named for the story id that is itself a sibling of the backlog document.

## "agile.md"

The "agile.md" file should contain the following:

* The Length of the sprints
* the list of columns for the kanban board, starting with "To Do" and ending with "Done".
* The names, ids (see above), and roles of each of the team members.
* Any specifics around "Definition of Ready" and/or "Definition of Done"

The backlog should also contain an appendix with any additional rules / guidelines for the team around required documentation or actions.

## Sprints

Each sprint is, itself, a living markdown document. Each sprint document starts with a mermaid kanban board where each task on the board shows the ID and Title of the story. Below the kanban board is the list of stories being worked on as they had appeared in the backlog. Each sprint also has a start and end date, and the filename for that sprint should be this:

> "Sprint{start date: yymmdd}-{end date: yymmdd}.md"

This way when we look in our agile folder, the backlog is the first item, followed by each sprint in chronological order.

When we use the AI agent to close the old sprint and open the new one, any stories on the board of the old sprint will be copied over to the new sprint as "Carryover" and marked as such, and placed on the new kanban board in their columns from the old board.

## Stories

Each story will be given a folder for attachments. That folder will have the story id as the folder name. Within the folder, there should also be a "{id}_log.md" file where each of the following events is logged with a date/time:

* story moves to a sprint
* story moves to a different column within the sprint
* story is assigned to which team member ({id} and name of the team member)
* story carries over from one sprint to another.
* an attachment is added to the story.
* a relationship to another story is created/edited/removed

## Retros

When one sprint is closed to start the next sprint, a "retro" doc is created for the closed sprint ("Retro{start}-{end}.md").

The Retro will roll up stats on the stories in that sprint:

* Carryover vs completed.
* Completion times
  * overall and by column
* (suggestions?)

The document should also be used to facilitate the team's "retrospective" discussion.

## Rollup

At any given time, we should be able to have the AI agent review the previous sprints and story logs and build fuller, longer scoped metrics for the team around story completion, length, etc.
