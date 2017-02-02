```
let container = new Container();

let subContainer = new Container();
subContainer.inherit(container);


container.bind('key').to()
container.bind('key').toConstantValue()
container.bind('key').toDynamicValue()
container.list('key')
container.listKeys('key')
container.get('key')
container.unbind()


Container.prototype.bind = function(key) {
 // this.bindings = []

 return new Binding(this, {
   key: key,
   target: null
 });
}

function Binding(container, options) {
 this.container = container;
}

Binding.prototype.to = function(target) {
 this.target = target;
 return this;
}

Binding.prototype.toConstantValue = function(target) {
 this.target = target;
 this.type = TYPES.CONST;
 return this;
}

Binding.prototype.toDynamicValue = function(target) {
 this.target = target;
 this.type = TYPES.DYN;
 return this;
}

Container.prototype.get = function(key) {
 let bindings = this.bindings.concat([]);
 for (parentBinding of this.parent.bindings) {
   // what if ??? there is a key collision
   bindings.push(parentBinding);
 }

 for(binding of bindings) {
   switch(binding.type) {
     case TYPES.CONST:
       return binding.target;
     break;
     case TYPES.DYN:
       // TODO try/catch
       return binding.target();
     break;
     default:
       return new binding.target;
     break;
   }
 }
}

Container.prototype.listKeys = function(pattern) {
 let keys = this.parent.listKeys().concat([]);
 for (binding of bindings) {
   keys.push(binding.key);
 }

 return keys.filter(function() {
   return match(pattern);
 });
}


Container.prototype.list = function(pattern) {
 let keys = this.listKeys(pattern);
 let things = keys.map(this.get.bind(this));
}
```