# GroupSplit
This web application allows you to see the amount of work each member does for a group project, and complete tasks.
## Audience
Anyone in need of evenly distributing work for a group or team project can use this app.
​
## Experience
A user opens the web app when they need to complete a group project, and they give a list of steps/tasks to be completed. In the end, you are able to see each member's progress and what they completed.

# Technical
## Models
- User
- Project
- Progress Bar
​
## Views
- Home
- Project
- Login/Signup
- User?

​
## Routes
- Home - GET `/`
- Project - GET `/:ID`
        - PUT `/:ID`
        - DELETE `/:ID`
- New Project - POST `/new`
- Login -  POST `/login`
- Signup - POST `/signup`

​

​
# Weekly Milestone
## Week 4 - Usable Build
- basic home page
- CRUD for User
- CRUD for Project
- making groups for projects

​
## Week 5 - Finish Features
- progress bar
- sharing projects with others
- optimizing routes
- styling with css
- rewrite as promises?
- get rid of bootstrap?
​
## Week 6 - Polish
- additional css styling
- push first build
- test everything
- try to break it
- fix anything that breaks