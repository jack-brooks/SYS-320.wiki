- [[Home]]

## Read Command
* Used to read user input from the keyboard
```
read [options] [variable to rea]

read -p "Enter the path for the script" script_path
echo "You entered $script_path"
```
* Multiple Values from keyboard
```
read -p "Enter the directory and file" dir f
[keyboard entry]
echo "$dir $f"
```
## Exit Status
* When we run commands, they send their exit status to the system
* Exit status is from 0-255 indicating success or failure
* 0 = Successful

## True/False
* True's built in value is 0
* False's built in value is 1
* If you echo the status of true/false, it will echo the respective value (0 or 1)
* Check by entering "echo $?"

## test command
* Equivalent to [[ ]]
* Command to display command status 
* Returns exit status 0 when the expression is true
* Returns exit status 1 when expression is false

### Integer expressions
Syntax
```
[[ integer2 [test] integer2 ]]
```


| test | function |
|-|-|
-lt | less than
-gt | greater than
-eq | equal to
-ne | not equal to
-ge | greater than or equal to
-le | less than or equal to

### File expressions
Syntax
```
[[ [test] file ]]
```

| test | function |
|-|-|
-d | file exists and is in a directory
-e | file exists
-f | file exists and is regular
-G | File exists and is owned by effective group
-L | File is a symbolic link
-r | file exists and is readable
-w | file exists and is writable
-x | file exists and is executable
-s | size is not 0 (empty)


### String expressions
Syntax
```
[[ $string1 [test] $string2 ]]
```
| test | function |
|-|-|
-n string | Length > 0
-z | Length is 0
string1 = string2 | strings are equal
string1 != string2 | strings are inequal
string1 > string2 | string1 is greater than string2
string1 < string2 | string1 is less than string2
string | string is not null
string1 =~ regex | comparing a string to a regular expression

* Example `[[ $string1 =~ \w*"low" ]]`
* Contains 0 or more words (\w*) and contains "low"

* < and > must be put in "" to prevent redirection

# Branching
### Does Directory exist?
* If yes, print "Does not exist"
* If no, print the file contents

### If file empty?
* IF yes, delete, and move to next command
* If no, move to next command

### Does user have execute permissions?
* If yes, allow execute script command
* If user does not have permissions, print permission denied

## Coding Branches
Syntax
```
if [[Boolean expression]]; then
   <branch command>
fi
```

Syntax 2
```
if [[ condition1 ]; then
   # commands if true
elif [ condition2 ]; then
   # command if true
else 
   # command if no conditions met
fi
```

Syntax 3
```
if [ condition1 ]; then
    if [[ condition2 ]; then
       # command if condition 1 and 2 are met
    elif [ condition2 ]; then
       # command if conditions 1 and 3 are met
    else 
      # command if no condition 1 is met and condition 2 and 3 are not
    fi
else 
    # command if no conditions met
fi
```

Examples
1. 
```
curr_dir=$(pwd)
target="/home/courses"
if [[ $curr_dir == $target ]] 
echo "in target directory"
fi
```
