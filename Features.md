

## Agentic Todoist Completed features:

1.  [x] added a [dark mode](Feature-Dark-Mode.qmd) toggler as a web
    component.
2.  [x] added [import/export todos](Feature-Import-Export.qmd) as a
    reusable web component.

## Agentic Todoist Requested features:

1.  add editing of task text.

2.  add support for \#tags using a parser web component that emits
    normalized tags to the planner.

3.  add support for editing tags on existing tasks.

4.  add support for filtering by tags by clicking on them in the UI. a
    second click on the same tag removes the filter.

5.  add some todoist features to the app parsing:

    - p1-p4 priority levels via
    - tags +tag indicates a tag +kb-tag indicates `tag` is a kanban
      column name
    - projects
    - dates
      - parse \[today, tomorrow, **every** 3rd Tues for 6 months, Sept
        15 at 2 pm, this weekend\] etc.
      - color codes dates by urgency and proximity to the current date
        using Red (Overdue) Green (today but not overdue) Brown
        (tomorrow) Purple (2-7 days) and None (8 days+)
    - deadlines - {tommorrow}

6.  add filtering by clicking on tags, projects and dates in the app

    - clicking on a tag filters the todo list to show only. kb-tag
      navigates to the kanban view without changing the filtering.
      clicking again removes the tag filter.
    - clicking on a date filters the todo list to show only todos from
      that date, clicking again switches to till the data, clicking
      again removes the date filter
    - clicking on a project filters the todo list to show only todos in
      that project. clicking again removes the project filter.

7.  add a kanban view to the app

8.  add a calendar view to the app
