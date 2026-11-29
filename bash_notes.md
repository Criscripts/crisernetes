- `bash -x script.sh` will run the command/script in debug mode

- install `shellcheck` to find bugs & security issues in shell scripts - always use after writing script

# Variables
## Create Variables
```
name="Cris"
echo $name
echo ${name}
echo $nameIT
echo ${name}IT
```
- Defining a variable uses no spaces, and then can be called by it's name using $. A variable changed in one place will update everywhere else it's called. Variable output can also be redefined further down a script if needed
- Using {} will tell bash where variable name ends. `echo $nameIT` fails because bash tried to call a variable called `$nameIT` where as `echo ${name}IT` appends IT to end of expanded variable

## Quoting Rules
Most bash bugs come from wrongs quoting, which can also create security hoels
```
name="World"
echo "Hello, $name"
```

- Double quotes allow variables to expand, spaces are preserved, and most special characters will be literal

```
name="World"
echo 'Hello, $name'
```
- Nothing expands in single quotes and everything inside is literal text

```
message="Hello   World"
echo $message
echo "$message"
```
- 1st output will collapse spaces but 2nd output preserves them

```
files="*.txt"
echo $files
echo "$files"
```
- 1st output will expand, using the wildcard and searching for "file1.txt file2.txt" etc. 2nd output will search for "*.txt" literally
- At the end of the day, you should always put your variables in double quotes

## Command Substitution 
```
today=$(date +%Y-%m-%d)
echo "Today is $today"
```
- Always use $() to capture command output into a variable. It's easier to read and can be nested

```
#!/bin/bash

echo "Script name: $0"
echo "First argument: $1"
echo "All arguments: $@"
echo "Number of arguments: $#"
```
| Variable | Meaning |
| --- | --- |
| $0 | Script name |
| $1, $2, ... | Positional arguments |
| $@ | All arguments (as separate words) - Use this | 
| $* | All arguments (as single strings) - Avoid this | 
| $# | Number of arguments | 
