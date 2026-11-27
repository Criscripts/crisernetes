- `bash -x script.sh` will run the command/script in debug mode

- install `shellcheck` to find bugs & security issues in shell scripts - always use after writing script

# Variables
## Create Variables
name="Cris"
`echo $name` or better `echo ${name}`
- using {} will tell bash where variable name ends. `echo $nameIT will fail but `echo ${name}IT` works.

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
