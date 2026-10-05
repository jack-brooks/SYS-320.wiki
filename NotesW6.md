# Loops
## Types of Loops in Bash
### for 
* Iterates a predetermined number of times
* Bash supports C-style loops as well
   * `for (i; i < n; i++);`
### while 
* Iterates through commands while some condition becomes false
### until
* Iterates through commands while some condition becomes true
* Similar to do-while but waits for a different change

# Execution
## for loop
```
for <variable> in <list>; do 
   commands
done
```
Example
```
for i in *.txt do 
   if [[ -e "$i" ]]; then 
   echo "$i"
done
```

### Create a for loop that takes a path and prints out all of the executable files in that directory
```
#!/bin/bash
read -p "Enter path for script: " $path

for file in "$path"/*; do 
if [[ -f "$file" && -x "$file" ]]; then
echo "$file"; 
fi; 
done
```

### Create a for loop that takes 6 integers from the command prompt and prints out only the even ones
```
#!/bin/bash

for int in "$@"; do 
   if [[ $((int % 2)) -eq 0 ]]; then 
   echo "$int is even.";
   fi;
done
```
* `$@` means all command line arguments 
* `%` as a math function takes the remainder of dividing the two numbers

## while loop
* To initialize i, put `$i=1` before your loop
* To change i, put `((++i))` after your commands
<br>Example:
```
i=1
while $i -lt 8; do 
   echo "$i";
   ((i++));
done
```

### Write a while loop that prints out positive integers beginning with 1, checking after each print to see if the user wants to continue printing values
```
#!/bin/bash

i=1
$answer="Y"

while [[ $answer == "Y" ]]; do
   echo "$i";
   ((i++));
   read -p "Do you want to continue(Y/N)? " answer;
done;
```

## until loop
### Output multiples of 12
```
#!/bin/bash

i=1
limit=12
until [[ $i -gt $limit]]; do
   echo "$i * 12 = $(($i*12))";
   ((i++))
done
```

### Exiting a Loop
## Continue 
* Continue exits the current iteration and continues to the next
* Break exits the loop entirely 
<br>Example:
```
for i in {1..7}; do
   if [[ &1 eq 4 ]]; then
      continue 
   fi
   echo "$i"
done
```

### Array
Array syntax:
```
array=(item1 item2 item3 item4 ... item10)

#calling in a for loop:
for item in "${array[@]}"; do...
```