Usage:

```ts
// controlers/TodoController.ts

import {ModelRepositoryController} from 'loopback';
import {TodoRepository} from '../models/todo';

@controller('/todos')
class TodoController: ModelRepositoryController<TodoRepository> {
  constructor(@inject('models.TodoRepository') repo: TodoRepository) {
    super(repo);
  }

  // add custom remote methods here
}
```

Implementation:

```ts
class ModelRepositoryController<Repo> {
  protected constructor(protected readonly _repo: Repo) {
  }

  @endpoint('GET', '/')
  public find(@queryField filter: Filter) {
    return this._repo.find(filter);
  }

  // etc.
}
```
    