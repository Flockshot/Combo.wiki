Requirements are essentially requirements that must be met before an SubAction could be triggered, you can add as many requirements as you want for a subaction with the exception of cooldown requirement.

The plugins offer tons of requirements.
All requirements follow the same pattern but some may not need every value:
```Yaml
AnyNameMustBeUnique:
  Type: ">="           //All of the types are mentioned below.
  Value: "41"          //The value that would be compared.
  CompareWith: 42      //The value will be compared with this.  In this case this requirement will return false
  Deny:                //This is the set of executables to be run if requirement does not passes.
  - "[PlayerMessage] The numbers don't match"
```

# ItemNameEquals
This is supposed to check if the name of the item in hand of the player, matches the one provided by it.
It does not require the CompareWith.

Example:
```Yaml
ItemName:
  Type: "ItemNameEquals"
  Value: "God Sword"
  Deny:
  - "[PlayerMessage] You don't have the god sword"
```

# ItemNameEqualsIgnoreCase
This is supposed to check if the name of the item in hand of the player, matches the one provided by it.
This ignores the case while matching them. It does not require the CompareWith.

Example:
```Yaml
ItemName:
  Type: "ItemNameEqualsIgnoreCase"
  Value: "gOd SWoRd"
  Deny:
  - "[PlayerMessage] You don't have the god sword"
```
