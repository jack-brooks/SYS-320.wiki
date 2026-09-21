- [[Home]]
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

