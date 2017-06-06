Functions are procedures where you can define a certain sequence of commands to be run.

```
modifiers return-type function-name "(" parameter1 "," parameter2 "," ... ")" {
  function-body
}
```
where `modifiers` are a list of modifiers of the function, `return-type` is the return type of the function (see below), `function-name` is the name by which the function will be referred to, and `function-body` is the definition of the function.

## Contract
The relationship between the parameters and the return type can be thought of a contract. If the function is given valid parameters, then the caller can expect the function will return a valid value from the procedure. For example, a standard function to print to the chat is defined as follows:
```
inline void print(const string message) {
  $tellraw @a %message%
}
```

## Modifiers
The valid modifiers for a function are:
* `inline` - code from the function body will be copied (inlined) into the code where the function is called.

## Return type
The return type is the [[Data Type]] of the value that the function will return.

## Parameters
A parameter is defined a bit like a variable:
```
modifiers data-type parameter-name
```