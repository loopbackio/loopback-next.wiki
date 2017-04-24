# Installation

```
npm install -S @loopback/loopback
``` 

# Basic use

```
npm start
```

## Project layout

```
.
├── index.ts               # The application entry point
├── package.json           # Contains a list of components
├── datasources.ts         # A list of external systems available to the app
├── todo                   # An example component
    ├── TodoController.ts  # A class implementing all todo end points
    ├── TodoModel.ts       # The properties and validations of a single todo
    ├── TodoRepository.ts  # A collection of todos in a database table
    ├── bindings.ts        # A list of bindings for the component
    ├── index.ts           # The component entry point
    └── test               # Container for component tests
         └── todo.test.ts  # An example component test
```

## The application entry point

```
import {Application} from '@loopback/loopback'

const app = new Application();
```

---

Next: [Overview](https://github.com/strongloop/loopback-next/wiki/Overview)