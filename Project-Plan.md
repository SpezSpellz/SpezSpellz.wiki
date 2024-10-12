Author:  Pawat Sarnchawanakit  
Created: 28 Sep 2024

## Statement of Work
The project will produce a web application for sharing rituals and spells that satisfies 
the requirements as specified in [Requirements](./Requirements).  
The application will be written in Python and runnable on Windows, Linux, or MacOS hosts containing the required dependencies.  

## Development Process
Development will use an iterative process with as many iterations as needed.  
Each iteration has a length of 7 days, on Monday to Sunday every week.  

## Workflow
Each iteration starts on Monday and ends on Sunday. 

- At the start of each iteration, the Vision, Project Plan, and Requirements are reviewed and may be updated.  
- Online meeting may be conducted online via Discord daily and at the start and end of each iteration.  
- Communication between team members are done via a private text channel in a Discord server.  
- A goal for the iteration and at least 1 milestone are defined and written in the Iteration Plan.  
- Major work for the iteration is defined and recorded in the Iteration Plan.  
- The application design is reviewed and revised (if needed) for new features to be added. 
- The Iteration Plan, including the goal, milestone(s), and major work, is added to the wiki.
- Tasks are defined and written in the Project Backlog on Github. 
- A Github *Task Board* for this iteration is created to track work in this iteration. 
- *Github Flow* is used to manage code. 
  - For each iteration a new branch is created from `main` and work is committed to that branch. 
  - At the end of the iteration, after the work is tested a Pull Request is opened to initiate a final review.  
  - When the work is satisfactory, the branch is merge into `main` and the Pull Request is closed. 
- Defects and other issues are recorded in a Github [Issue Tracker](../issues).

## Technology and Tools

- The application is written in Python using the Django web framework.
- Git is used for version control.  
- Github is used for issue tracking, and automated testing.
- Github Wiki for project documents.
- Github Project for backlog, task planning, and iteration task boards.
- Neovim, VSCode, or PyCharm for coding and running tests.
- Discord app for discussion, online meeting, and daily scrum.

## Coding Guidelines

- Use snake_case for naming conventions.
- Use TitleCase for class names.
- Choose meaningful names for variables to make it easy to understand and to minimize unnecessary docstrings and comments.
- Focus on the code readability.
- 2 empty lines after class and function.
- Use PEP8 for coding style (with an exception below).
- Use python docstrings to document the class and functions, only use # comment for something more specific that requires clarification.
- Commit messages must start with a capital letter, is in imperative mood and present tense. For example: "Add user data to README.md"

### Exception to PEP8 coding style
For long string calls PEP8 wanted this:  
```py
foo = long_function_name(var_one, var_two,
                         var_three, var_four)
```
However, this impacts readability as well as requiring a lot of spaces so we do this instead:  
lining up `)` with the same indentation as start of the statement:  
```py
foo = long_function_name(
    var_one,
    var_two,
    var_three,
    var_four
)
```

## Timeline

|   Week    | Major Work and Features |
|:---------:|-------------------------|
|     1     | Design database schema for storing spells. |
|           | Design UI for list of all spells. |
|           | List of all spells page. |
|           | Spell details page. |
|     2     | Design login/register page. |
|           | Login/register page. |
|           | Profile page. |
|           | View history of spell visited, bookmarks, and uploaded spells for a user. |
|     3     | Add reviews for each spell. |
|           | Add comments for those reviews and the spell itself. |
|           | Add tags and categories, allow upvoting and downvoting a tag/category for a spell. |
|           | Add profile picture. |
|     4     | Add searching via keywords with tags and categories filter and sorting via rating or views. |
|           | Add notification system. |
|           | Notification will be received when someone leave a review or comment on your spell. |
|           | Implement viewing other people profiles. |
|     5     | Finalizing the project, finding and fixing bugs, adding additional QOL features. |

### Milestones

| Iteration | Milestone |
|:---------:|-----------|
|     1     | Can upload spell |
|           | Can view spell |
|           | Can view all spells uploaded |
|     2     | Can login/register. |
|           | Can view created spell in profile page. |
|           | Can view spell history in profile page. |
|           | Can view bookmarks in profile page. |
|     3     | Can leave a review for a spell. |
|           | Can leave a comment for a spell and review. |
|           | Can give the assigned tags and categories a rating. 
|           | Can see profile pictures. |
|     4     | Can search via keywords, filter via tags and categories, and sort via rating or views. |
|           | Notification received when someone comment or leave a review on your spell/review. |
|           | Can see other people profiles, or see it as private. |