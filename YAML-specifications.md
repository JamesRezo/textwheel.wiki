#yaml specifications

define a rule :
```yml
-
    type: preg|all|split|str
    match: pattern|`set_of_characters`|null|array
    replace: string|a_file.yml|array
```
options:
```yml
-
    priority: 0
    disabled: false
```

define a rule with condition :
```yml
-
    if_chars: `set_of_characters`
    if_match: pattern
    if_str: string
    if_stri: string
```

define a callback rule :
```yml
-
    is_callback: false
```
then `replace` is a function name

define a ruleset :
```yml
-
    is_wheel: false
```
option:
```yml
-
    pick_match: 0
```
other properties are rules

other options :
```yml
-
    create_function: false
    require: a_file.php
```