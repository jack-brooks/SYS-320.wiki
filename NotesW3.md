- [[Home]]
## Scripting
**Script example:**

```
#! /bin/bash (shebang line: tells Linux which program should run the file)
#This is a script that can be repeated
pwd
mkdir backup
cp *.txt backup/
ls backup
```
**To run script:<br>**
`./<script_name.sh>`

## C++
| | Shell/Scripting | C++
|-|-|-|
Best for | Gluing Programs together, automating workflow, quick iteration | Performance-critical logic, system-level control, building the tools for script calls
Speed to write | Fast | Slower, more deliberate
Execution speed | Slower (interpreted) | Fast (compiled, close to hardware)
Abstraction level | High (calls existing programs) | Low-to-high (you control memory, hardware)
