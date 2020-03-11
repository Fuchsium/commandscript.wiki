## The syntax of Commandscript is extremely simple, so much so that it is just one wiki page.
### Basics
When the interpreter is activated, your code is split, by newline, into an array of strings:
```cs
disp 'line 1'
disp 'line 2'
disp 'line 3'
```
Becomes...
```cs
["disp 'line 1'","disp 'line 2'", "disp 'line 3'"]
```
And each line is sent separately to the parser/runner.
### The structure of a command
A command is made up of 3 parts:
- Name
- Flags
- Arguments<br/>

**Name** is the actual name of the command. It is always the first word of a line.<br/>
**Flags** is an array of strings representing flags on a command. Examples are `--add`, `--div`.<br/>
**Arguments** is an array of strings representing some arguments on a command. Anything that doesn't fit in **Name** or **Flags** belongs here.<br/>
So,
```cs
"disp 'line 1'"
```
Becomes...
```cs
{
  Name="disp",
  Args=["line 1"], //Notice how "line 1" is not "line","1". This is because "line 1" was wrapped in double quotes, in which whitespace is ignored.
  Flags=[]
}
```
### Subcommands
Subcommands are preprocessor statements that take up an argument. A subcommand is simply a command put between `<`/`>` that is run before the actual command is run, and after execution, replaces itself with its return value.<br/>This may be difficult to understand, so here is an example.<br/>
If `get x` returns `5`...
```cs
disp < get x >
```
Becomes...
```cs
disp 5
```
This is then sent to the command runner, where it is processed based on the standard library. We then get the following output:
```
5
```

### Strings
Strings are used when you want to pass an argument to a command that contains whitespace. Any whitespace put inside a string will be ignored by the parser.<br/>
Strings are made by putting text between single quotes. **Double quotes do not work.**<br/>
This will execute fine:
```cs
disp 'To be, or not to be, that is the question'
```
But this won't:
```cs
disp To be, or not to be, that is the question
```