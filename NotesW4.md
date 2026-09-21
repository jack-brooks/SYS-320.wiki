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

# Script Writing
To declare a variable:<br>
```
variable_name="variable"

# or if it is a command:
variable_name=$(command)
```

To cut from a variable you must use `<<<`, the **Here-String**
```
cut_var=$(cut -d, -f1 <<< "$cut_from_me")
```

### Complete script
<img width="406" height="226" alt="{8C5B6809-8E0D-4A2B-A5B1-411161C46CAF}" src="https://github.com/user-attachments/assets/cce570de-cabc-4e10-a7a6-1b57fb9f4026" />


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
<img width="483" height="259" alt="{340F5390-547F-4760-87D3-4B542F8E2B80}" src="https://github.com/user-attachments/assets/68d4e2c2-b52d-4fd3-8d05-f1e1c7cea6dd" />
