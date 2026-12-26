# Task Manager

My first full-stack project, built in early 2025 while I was learning to code: a small to-do list with a REST API and a web page.

## What it does

- Creates, reads, updates and deletes tasks through a REST API
- Rejects a new task that has no title
- Shows the tasks on a React page, where you can add them, tick them off and delete them
- Stores the tasks in MongoDB

## What it doesn't do

- **There is no sign-in.** Every request is allowed, so anyone who can reach the API can read, change or delete the tasks. Spring Security is installed, but it doesn't protect anything.
- There are no user accounts or roles.
- It isn't running online at the moment.

An earlier version of this page listed user accounts, encrypted passwords and role-based access. None of that is in the code.

## Built with

Java 17, Spring Boot 3.4, MongoDB, React (Vite) and Docker. Five JUnit and Mockito tests cover the service layer. The API reads its database address from the `MONGODB_URI` environment variable.
