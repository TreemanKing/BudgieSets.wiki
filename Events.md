This page shows a list of events and the requirement of each event.

## Common-Types
### Chance:
Chance is a double value in between 0.0 and 1.0. 

#### Example
```yml
# Represents the structure of chance (50% chance of firing)
Events:
  - <Event-Name>
      Chance: 0.5 
````

### Conditions:
> [!IMPORTANT] 
> Conditions relies on [PlaceholderAPI](https://github.com/PlaceholderAPI/PlaceholderAPI) to be installed on your server. Without this and it's expansions, this section will not work. 

#### Structure
The structure requires the placeholder to be at the front and make it equivalent to a certain value. It is of a string type so make sure you include `" "` in it
##### Structure Example
```"%placeholder% == string/number"```

#### Operators
The operators for the conditions are:
```
== , <, >, <=, >=
```

#### Example
```yml
# Represents the structure of conditions
Events:
  - <Event-Name>
      Conditions:
        - "%player_world% == world"
        - "%player_level% > 5"
```
### Cooldown:
Cooldown is an integer represented in seconds which requires a value greater than 0 for it to operate.

#### Example 
```yml
# Represents the structure required for cooldown (5 second cooldown in real-time)
Events:
  - <Event-Name>
      Cooldown: 5 # (in seconds)
```
