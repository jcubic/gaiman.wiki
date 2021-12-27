# Gaiman Programming Language Reference Manual

## Commands
* echo
* ask
* get
* post
* config
* prompt
* input
* config
* sleep

### Extra Commands
* sleep*
* input*
* ask*
* echo*
* prompt*

## Functions

```ruby
# named function
def square(x)
   return x * x
end

# anonymous function expression
let square = lambda(x)
   return x * x
end
```

## Variables

```ruby
let x = 10
let y = "hello, world"
```

## Arrays
```ruby
let x = [1,2,3,4]
```

```ruby
let x = [1,2,3,4]

while x.length do
    echo x.pop()
end
```


## Dictionaries
```ruby
let x = {"foo" => "Hello", "bar" => "world"}
```

## Strings
Strings are multi line and allow for variable interpolation. Strings only support double quotes.

```ruby
let name = "John"
echo "Hello $name"
```

## Regular expressions

```ruby
let x = /foo|bar/g
```

## if statements

Parentheses around conditional are optional:

```ruby
let name = ask "? "
if name == "foo" then
  echo "this is FOO"
end
```

```ruby
let name = ask "? "
if name == "foo" then
   echo "is foo"
else if name == bar then
   echo "is bar"
else
   echo "is something else"
end

if name == "foo" then
  echo "this is FOO"
end
```
## Loops

### for loop

Over array:
```ruby
for i in [1, 2, 3, 4] do
   echo i
end
```

Over key, value pair (array with index or dictionary)

```ruby
let array = ["hello", "world"]
for key, value in array do
   echo "$key => $value"
end

let dict = {"foo" => "hello", "bar" => "world"}
for key, value in dict do
   echo "$key => $value"
end
```


### while loop
Parentheses around conditional are optional:
```ruby
while true do
  let cmd = ask ">>> "
  echo cmd
end
```
If you don't put async command like `ask` inside `while true` loop, you may create infinite loop.
But if something like this happen the application will detect that and stop the program.

You can use `config` command to change the guard infinite loop.
To turn of the infinite loop protection use:

```ruby
config {"loop_threshold" => infinity, "loop_timeout" => infinity}
```

## regex match

```ruby
let cmd = ask "? "
if cmd =~ /echo (.+)/ then
    echo $1
end
```
Each group in regex has $<numer> variable defined.