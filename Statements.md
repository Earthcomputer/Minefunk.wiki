Statements are blocks of code which describe what is to be executed. Statements appear one after the other in a function. Most simple statements must end with a `;` semicolon, though the main exception is the command statement, which ends with a new line instead.

### The block statement
A block statement is a list of other statements to be executed in order. It starts and ends with `{}` curly brackets.
```
{
  other_statement_1;
  other_statement_2;
}
```
### The command statement
A command statement has a one-to-one relationship with the Minecraft command it will generate. It starts with a `$` dollar sign and ends with the end of the line (not a semicolon).

Variables can be accessed from within a command statement using `%variable_name%`. The percent sign can be escaped with another percent sign: `%%`. However, since these variables must be evaluated at compile time (since they are not allowed in the final command), there are certain limitations on how the variable can be declared and used.

It is generally preferred to hide raw command statements behind levels of abstraction such as functions, so as to hide their complexity.
```
$kill @e[type=%mobType%,r=%radius%]
$say Killed 100%% of %mobType% within %radius% blocks.
```
For a list of Minecraft commands see the [Minecraft Wiki](https://minecraft.gamepedia.com/Commands)

### The function call statement
This statement calls a function defined elsewhere in the `funk` file, in another `funk` file or in the standard library. It consists of the function name, followed by the arguments to be passed to the function in `()` parentheses, followed by a semicolon. If there are no arguments to pass to the function, the close parenthesis appears directly after the open parenthesis. See also [Functions](Languange/Functions).

If the called function is `inline`, the contents of the called function will be copied to replace the function call statement. Otherwise, a `function` command is generated.

If the function is in a different namespace, the function call will have to be prefixed by the namespace name and the `::` double colon operator.
```
std::print("Hello World!");
```

### The variable declaration statement
This statement declares a variable local to the function or block statement it is being declared in.

It behaves almost identically to a field declaration (see [Fields](Language/Fields)), except that the variable cannot be accessed from outside the function or block statement and can share the same name with other variables in other block statements; this means that the variable cannot be qualified by the `::` double colon namespace operator.
```
const string text = "Hello World!";
```

### Coming soon
* If statements
* While statements
* Do-while statements
* For statements