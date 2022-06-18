# Design
***

##  App Component
It defines three routers
* /(Home Page) as User Component
* /#/:id (:id is User name) as Task Component 
* /* as NoPage Component (It renders when no User-name is found by CheckTaskUrl Component) 

## User Component
It takes the input from the user (by TakeUser Component) and adds it to the redux store

## Task Component
Before Rendering, CheckTaskUrl Component check URL to the User-Name if ok then render it.
It's a function that returns a form that takes in a task name, status, and due date, and then adds
that task to the user's task list and filter task's by SearchFilters Component.  