# Task Description

Set up the application to use router to provide 3 routes (list/view/edit).
Have each route use a dedicated component to bind data to the view file.
Call a service to retrieve and pass back data from a REST endpoint. Use these sample endpoints:

* http://jsonplaceholder.typicode.com/users - list of users.
* http://jsonplaceholder.typicode.com/users/1 - specific user’s data

Display data from the endpoint on the view (Resolves should be used)
Create a list view with links to a view that shows individual records
The individual record view should allow the ability to edit that information in a form(Reactive Forms
are preferable) and send it back to an endpoint with some basic client validation.
Feel free to use Angular CLI.
