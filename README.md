# Lab: Task Manager

## Overview
In this lab, we’ll build a Task Manager application that allows users to add, complete, and search tasks. Utilizing the hooks of `useRef` to persist values without re-rendering, `useId` to generate unique IDs for accessibility and controlled components, and `useContext` for global state management.

##  Set Up

- Install all necessary dependencies.
```sh
npm install
```

- Open React application in browser

```sh
npm run dev
```

- Run the included backend
```sh
npm run server
```

- Run test suite
```sh
npm run test
```

## Pending

I noticed that after adding a new task, the toggleComplete does not update the state of the new task. Yet TaskContext is used globally, including in the TaskForm.jsx file.