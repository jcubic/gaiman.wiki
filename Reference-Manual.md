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


## while loop
```ruby
while true do
  let cmd = ask ">>> "
  echo cmd
end
```

## regex match

```ruby
let cmd = ask "? "
if cmd =~ /echo (.+)/ then
    echo $1
end
```
Each group in regex has $<numer> variable defined.