# Loops
## Types of Loops in Bash
### for 
* Iterates a predetermined number of times
### while 
* Iterates through commands while some condition becomes false
### until
* Iterates through commands while some condition becomes true
* Similar to do-while but waits for a different change

## Syntax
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
for file in [directory]; do 
if [[ -f "$file" && -x "$file" ]]; then
echo "$file"; fi; done
