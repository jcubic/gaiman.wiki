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
def square(x)
   return x * x
end
```

## Variables

```ruby
let x = 10
```

## Arrays
```ruby
let x = [1,2,3,4]
```
## Dictionaries
```ruby
let x = {"foo" => "Hello", "bar" => "world"}
```

## if statments

## for loop

## while loop

## regex match

```ruby
let cmd = ask "? "
if cmd =~ /echo (.+)/ then
    echo $1
end
```
Each group in regex has $<numer> variable defined.