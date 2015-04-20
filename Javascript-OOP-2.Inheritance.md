# Inheritance in JS

### Prototype chaining
```javascript
function Parent() {
    this.colours = [];
}
Parent.prototype.showColours = function () {
    return this.colours;
}

function Child() {}
Child.prototype = new Parent();

var painter = new Child();
var painter1 = new Child();
painter.colours.push('green');

console.log(painter.colours);
console.log(painter.showColours());
console.log(painter1.showColours()); // green!

```

### Constructor Stealing
```javascript
function Parent() {
    this.colours = [];
}
Parent.prototype.showColours = function () {
    return this.colours;
}

function Child() {
    var child = this;
    Parent.call(child);
}

var painter = new Child();
var painter1 = new Child();
painter.colours.push('green');

console.log(painter.colours);
console.log(painter.showColours());  // ! doesn't exist
```

### Combination Inheritance

```javascript
function Parent() {
    this.colours = [];
}
Parent.prototype.showColours = function () {
    return this.colours;
}

function Child() {
    var child = this;
    Parent.call(child);
}

Child.prototype = new Parent();

var painter = new Child();
var painter1 = new Child();
painter.colours.push('green');

console.log(painter.colours);        // ['green']
console.log(painter.showColours());  // ['green']
console.log(painter1.showColours()); // ['']
```

### Prototypal Inheritance by Mr. Crockford

```javascript
function objectCreate(obj) {
    function F(){}
    F.prototype = obj;
    return new F();
}

var parent = {
    colours: ['blue', 'red']
}

var child = objectCreate(parent);
console.log(child.colours);
```

### Prototypal Inheritance ECMA Script 5

```javascript
var parent = {
    colours: ['blue', 'red']
}

var child = Object.create(parent);
console.log(child.colours);

var child1 = Object.create(parent, {
    colours: {
        value: ['yellow', 'pink']
    }
});
console.log(child1.colours);
```
