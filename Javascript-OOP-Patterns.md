### Simple Dependency Injection 
```javascript
var Manager = (function(){
    var modules   = [];
    var register  = function(name, deps, source) {
        var depSource = [];
        deps.forEach(function(value, index){            
            depSource.push(modules[value]);
        });
        modules[name] = source.apply(source,depSource);
    };
    
    var get = function(name) {
        return modules[name];
    };
    
    return {
        register:register,
        get:get
    }
}())

Manager.register('Service', [], function(){
    var greet = function() {
      console.log('Hi from service');  
    };
    return {
        greet:greet
    }    

});

Manager.register('Controller', ['Service'], function(Service){
    var hi = function(){
        Service.greet();
    }
    return {
        hi:hi
    }
})

var controller = Manager.get('Controller');
controller.hi();
```