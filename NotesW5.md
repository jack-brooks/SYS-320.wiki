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

