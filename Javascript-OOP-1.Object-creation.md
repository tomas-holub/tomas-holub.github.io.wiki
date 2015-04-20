# Object creation

### Factory pattern:
```javascript

function createPerson(name,age){
    var o = new Object();
    o.name = name;
    o.age = age;
    o.sayName = function(){
        return this.name;
    }
    return o;
}

var Tom = createPerson('Tom', 30);
```

### Constructor pattern:
```javascript
function Person(name,age) {
   this.name = name;
   this.age = age;
   this.sayName = function(){
       return this.name;
   }
}

var Tom = new Person('Tom',30);

```

### Prototype pattern
```javascript
function Person(){}

Person.prototype.name = "Tom";
Person.prototype.age = 30;
Person.prototype.sayName = function() {
    return this.name;
}

var Tom = new Person();
```

### Combination Constructor/Prototype pattern
```javascript
function Person(name,age){
   this.name = name;
   this.age  = age;
}
Person.prototype.sayName = function(){
    return this.name;
}

var Tom = new Person("Tom",30);
```

### Dynamic Prototype pattern
```javascript
function Person(name,age){
   this.name = name;
   this.age  = age;
   if (typeof this.sayName !== 'function') {
       Person.prototype.sayName = function(){
           return this.name;
       }
   }
}
var Tom = new Person("Tom",30);
```