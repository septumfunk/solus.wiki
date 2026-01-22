# solus
  solus is an embeddable scripting language with a register based VM and a focus on doing everything exactly the way *I* want to. The design of the compiler and VM are both heavily inspired by Lua's, alongside numerous other language semantics. Solus aims to reduce the amount of code required for me to bind my projects' C functions and structs with a high-level dynamically typed scripting language for both rapid prototyping and ease of use for the end user.

# Syntax
### Statements
```
let x = 4;
if x == 4 {
  io.println("four");
} else {
  panic(err("Expected four, found " + string(x)));
}

while x == 4 {
  x = x + 1;
}
```
### Core Types
```
// Primitive
let x = 4; // i64
let y = 3.14; // f64
let b = true; // bool
// Dynamic
let z = "string"; // str
let o = obj.new(); // obj
let f = [o](x) { o = x; return o; }; // fun [captures](args)
let e = err("Oh no!"); // err
```
# Standard Library
### Builtin
```
string(any); // str
err(str); // err
unwrap(value); // any ? panic
unwrap_or(value, or); // any
attempt(try, catch); // any
catch(try); // any ? err
panic(value); // panic
assert(con); // ? panic
type(value); // str

import(path); // any ? err
require(path); // any ? panic
eval(src); // any ? err
```
### IO
```
io.print(str);
io.println(str);
io.time(); // f64
io.fread(path); // ? err
io.fwrite(path); // ? err
```
### OBJ
```
obj.new(); // obj
obj.get(obj, key); // any ? err
obj.set(obj, key, value);
obj.stringify(obj, pretty = true, commas = false); // str
```
### SOL
```
sol.version; // str
sol.git; // str
```