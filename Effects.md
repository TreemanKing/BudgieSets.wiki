This page shows a list of events and the requirement of each effect.
# Effects
## ACTION_BAR
- This effect applies an action bar to the player.
- The keys required are:
  *  `Text:` which requires a `String` in order for it to be applied.

```yaml
Events:
  - <Event-Name>:
      Effects:
      - ACTION_BAR:
        - Text: "&bThis is some text"
```

## BURN
- This effect puts/removes fire on the player
- The keys required are:
  - `Action-Type:` where you can have `add` or `remove
- The keys that are optional are:
  - `Time:` how long a burn will be applied for in seconds (20 ticks * seconds). Defaults to 5 seconds if the key is missing.

```yaml
Events:
  - <Event-Name>:
      Effects:
      - BURN:
        - Action-Type: Add
          Time: 5

  - <Event-Name>:
      Effects:
      - BURN:
        - Action-Type: Remove
```

## CANCEL_EVENT
- Cancels a cancellable event.
- The keys required are:
  *  `Boolean:` which requires a `boolean (true/false)` in order for it to be applied.

> [!IMPORTANT]
> Only certain events can be cancelled. Here is a list of events that can be cancelled.

Cancellable Events:
- ATTACK
- CONSUME
- DAMAGED
- PLAYER_ELYTRA_BOOST
- HOOK
- JUMP
- ON_POTION_EFFECT

```yaml
Events:
  - <Event-Name>:
      Effects:
      - CANCEL_EVENT:
        - Boolean: true
```

## EXP_LEVEL
- This effect adds/removes experience levels to the player.
- The keys required are:
  *  `Amount:` which requires a `Integer` in order for it to be applied. The value cannot be 0.

```yaml
Events:
  - <Event-Name>:
      Effects:
      - EXP_LEVEL:
        - Amount: 5 # Adds 5 levels
  - <Event-Name>:
      Effects:
      - EXP_LEVEL:
        - Amount: -5 # Removes 5 levels
```

## HEALTH
- This effect adds/removes health to the player.
- The keys required are:
  *  `Amount:` which requires a `Double` in order for it to be applied. The value cannot be 0.

```yaml
Events:
  - <Event-Name>:
      Effects:
      - HEALTH:
        - Amount: 5.0 # Adds 5 health / 2.5 hearts
  - <Event-Name>:
      Effects:
      - HEALTH:
        - Amount: -5.0 # Removes 5 health / 2.5 hearts
```

## HUNGER
- This effect adds/removes health to the player.
- The keys required are:
  *  `Amount:` which requires a `Integer` in order for it to be applied. The value cannot be 0.
> [!NOTE]
> There is no ceiling on the food level, meaning that a player can gain a food level that doesn't appear in game (10 food levels shown in game).

```yaml
Events:
  - <Event-Name>:
      Effects:
      - HUNGER:
        - Amount: 5.0 # Adds 5 hunger bars 
  - <Event-Name>:
      Effects:
      - HUNGER:
        - Amount: -5.0 # Removes 5 hunger bars
```

