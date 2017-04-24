A container for Bindings, Controllers, Repositories, and Models.

```
import {Application} from '@loopback/loopback';
import {Authentication} from '@loopback/authentication';

const app = new Application();
app.component(Authentication);
```