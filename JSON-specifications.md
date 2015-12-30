#JSON specifications

##Default values

```json
{
    "0": {
        "type": "preg",
        "glue": null,
        "is_callback": false,
        "create_function": false,
        "is_wheel": false,
        "pick_match": 0,
        "disabled": false,
        "priority": 0
    }
}
```

##Simple Rule defintion

```json
{
    "name": {
        "match": "/pattern/",
        "replace": "replace"
    }
}
```

##Simple Array Rule defintion

```json
{
    "name": {
        "match": ["/pattern/", "/test/"],
        "replace": ["replace", "text"]
    }
}
```

##Conditional Rule defintion

```json
{
    "name": {
        "type": "str",
        "match": "string",
        "replace": "replace",
        "if_chars": "set_of_characters",
        "if_match": "/pattern/",
        "if_str": "StrinG",
        "if_stri": "string"
    }
}
```

##Callback Rule definition

```json
{
    "name": {
        "type": "split",
        "match": "string",
        "replace": "my_function",
        "is_callback": true
    }
}
```

##Anonymous function Rule definition

```json
{
    "name": {
        "type": "split",
        "match": "string",
        "replace": "return str_rot13($matches);",
        "create_function": true
    }
}
```
##Subwheel Rule definition

```json
{
    "name": {
        "type": "split",
        "match": "string",
        "replace": [{
          "subname1": {
            "type": "all",
            "replace": "-- $0 --",
            "priority": 2
          }
        },{
          "subname2": {
            "match": "/still a pattern/",
            "replace": "str_rot13",
            "is_callback": true
          }
        }],
        "is_wheel": true
    }
}
```

##File required Rule definition

```json
{
    "name": {
        "type": "split",
        "match": "string",
        "replace": "./some_other.json",
        "is_wheel": true
    }
}
```
