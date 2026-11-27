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
- Using {} will tell bash where variable name ends which allows you to append directly 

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
