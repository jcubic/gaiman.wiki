## TODO
- [ ] Parser
  - [x] variables
    - [x] strings
    - [x] regexes
    - [x] arrays
    - [x] dictionaries
    - [x] booleans
    - [x] integers
    - [x] floats
  - [x] property access
    - [x] nested property access
  - [x] Here docs - for figlet ASCII art
  - [x] array indexing
  - [x] dicts/structs for data
  - [x] `if/else` statements
  - [ ] globals
    - [x] cookie
      - [x] set cookie
    - [ ] argv (process.argv) or null
    - [x] location or null
      - [x] access nested properties
      - [x] set location and redirect
  - [x] loops
    - [x] `for`..`in`
    - [x] `while`
  - [x] `try`..`catch`..`end`
  - [x] `do`..`end` blocks
  - [x] comments with `#`
  - [x] Functions
    - [x] Functions `return` keyword
    - [x] `*args` -> rest and spread
    - [x] Lambda
    - [x] Functions return functions
    - [x] Implementation of `map`/`reduce`/`filter` using gaiman
  - [x] Commands (restricted names)
    - [x] `ask` - set prompt
    - [x] `echo` - print message
      - [x] explicit `"\n"` (user can change using config)
    - [x] `clear` - clear terminal
    - [x] `mask` - mask the input for secrets
    - [x] `get` - send HTTP GET request
    - [x] `post` - send HTTP POST request
    - [x] `exit` - to end the program
    - [x] `let` - save expression or command into variable
    - [x] ~~`exists` ... `in` - check if item is in array~~ there is `[].includes`.
    - [x] `parse` - parse string to number, boolean or regex
    - [x] `sleep` - pause the terminal using setTimeout
      - [x] `sleep*` - keep prompt visible
    - [x] ~~`split` - to create array with string or regex separator~~ string method exists
    - [x] ~~`join` - return string from array~~ array method exists
    - [x] ~~`push` - item into array~~ array method exists
    - [x] ~~`pop` - remote item from~~ array method exists
    - [x] Optional parenthesis for `echo* (get "https://jcubic.pl"), 100`
    - [ ] style commands (some ingored in Node)
      - [ ] color
      - [ ] background
      - [ ] size
      - [ ] font
      - [ ] cursor
    - [x] Animation commands
      - [x] prompt*
      - [x] input*
      - [x] echo*
      - [x] ask*
  - [x] Not operator inside if statements
  - [x] Expressions
    - [x] regex match `~=`
    - [x] `$1` variables
    - [x] comparators `==`/`<=`/`>=`/`<`/`>`
    - [x] parentheses for grouping
    - [x] `-=`, `+=`, `/=`, `*=` operators
    - [x] `-`, `+`, `/`, `*` and `%` operators
- [x] compiler functions to JavaScript code [escodegen](https://github.com/estools/escodegen).
- [x] Compile everything to JavaScript
- [x] Unit tests
- [x] jQuery Terminal integration
- [x] Async Adapters for Web
- [ ] Async Adapters for Terminal
- [x] XML like syntax for colors `<bold><red>hello</red></bold>` (added xml formatting)
- [ ] STD
  - [ ] Date object
  - [ ] URL parser
  - [ ] Modules from URL
  - [ ] Parse string to int
  - [ ] isNaN
  - [x] Array methods `join`/`push`/`pop` (maybe allow all JS methods)
  - [x] String methods `split`/`replace`
  - [x] `ord`/`chr`
- [ ] Hooks to embed JS code

```ruby
@pragma inject
function $_sum(...args) {
   return args.reduce((a, b) => a + b);
}
@end

echo sum(1, 2, 3);
```

TODO: syntax example

```ruby

echo <<GREET
   ____       _
  / ___| __ _(_)_ __ ___   __ _ _ __
 | |  _ / _` | | '_ ` _ \ / _` | '_ \
 | |_| | (_| | | | | | | | (_| | | | |
  \____|\__,_|_|_| |_| |_|\__,_|_| |_|

Gaiman Engine
Copyright (C) 2021 Jakub Jankiewicz <https://jcubic.pl/me>
Released under GPLv3 license
GREET

if location then
    echo "Wellcome on this website"
else
    echo "Wellcome to this CLI app"
end

let env = []

let items = ["bottle", "flower"]

let command = ask "? "
if command ~= /pick (.+)/ then
   if $1 then
      if exists $1 in items then
          env.push($1)
          pop items
       else
          echo "invalid item"
       end
    else
       echo "What do you want topick"
    end
end


let stop = false
let count = 0
while not stop do
    let command = ask "? "
    if command ~= /exit/
        stop = true
        echo "goodby"
    else if command ~= /add ([0-9]+)/ then
        count += parse $1
        echo "corrent count $count"
    else
        echo "your command $command"
    end
end

def once(fn)
    let result = null
    return lambda(...args)
        if result == null then
           result = fn(...args)
        end
        return result
    end
end

def map(fn, array)
    let result = []
    for item in array do
        result.push(fn(item))
    end
    return result
end
```

To consider
* do we need `set` maybe `foo = ??` is enough
* scope for variales (php with global is not good idea)
* methods (JS Array/String)
* standard library (e.g.: `push`/`pop`/`split`/`join`)
* functions should be compiled to JavaScript, use

```
command = ask "? "
```

should be compile to:

```
var command = await term.read('? ')
```

> NOTE: should there be implicit var? Maybe force using let to declare variables.

Compile:
```
do
    let x = 10
    echo x + x
end
x # throw exception x is not defined
```

to
```javascript
{
    let $_x = 10
    term.echo($_x + $_x);
}
$_x
```

All names prefixed with `$_` to solve conflicts

## Adapter API

```javascript
class Adapter {
    constructor() { }
    async ask(message) { }
    echo(string) { }
    async get(url) { }
    async post(url, data) { }
    start() { }
}

functon is_node() {
    return typeof process !== 'undefined' &&
        process.release.name === 'node';
}

var term, $_location, $_argv
if (is_node()) {
  term = new NodeAdapter();
  $_argv = process.argv;
} else {
  term = new WebAdapter();
  $_location = location;
}

term.start();
```