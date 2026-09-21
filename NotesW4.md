- [[Home]]
# Scripts
### Basic Script format
```
<shebang>
<commands>
<comments>

#!/bin/bash
# commented out line
echo "My first bash script!"
```

## Script permissions
To give execute permissions:<br>
`chmod +x project.sh`
      * This gives execute permissions to owner AND group

To give everyone execute permissions:<br>
`chmod a +x project.sh`

To give just the owner execute permissions:<br>
`chmod u +x project.sh`

| `bash <scriptname>` | `./<path to script`|
|-|-|
| Forces bash to run script | shebang line dictates which shell is run|
| Only read permission is necessary | execute is needed | 

## Variables
* Alias for a data store<br>

**To create:** `Variablename=value`<br>
* filename="~/course/project"    

To access a variable we use `$<variable_name>`<br>

## Functions
Syntax
```
function_name() {
commands
}
```

Function with variable:
```
greet(){
echo "Hello, $1"
}
```
To call this function: greet Claire

# Math function
To call a math function, you must use double paratheses:<br>
```
echo $(($1+$2))
```
This can also be used in a line of text:
```
echo "The sum of $1 and $2 is (($1+$2))"
```