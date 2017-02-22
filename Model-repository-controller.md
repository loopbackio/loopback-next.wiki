Usage:

```ts
// controlers/TodoController.ts

import {ModelRepositoryController} from 'loopback';
import {TodoRepository} from '../models/todo';

@controller('/custom-path')
class TodoController: ModelRepositoryController<TodoRepository> {
  constructor(@inject('models.TodoRepository') TodoRepository repo) {
    super(repo);
  }
}
```

Implementation:

```ts
@controller
class ModelRepositoryController<Repo> {
  protected constructor(protected readonly Repo _repo) {
  }

  @endpoint('GET', '/')
  public find(@queryField filter: Filter) {
    return this._repo.find(filter);
  }

  // etc.
}
```
    