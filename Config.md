| **Configuration**          | **Description**                                                                                                      | **Example**                        |
|----------------------------|----------------------------------------------------------------------------------------------------------------------|------------------------------------|
| **Cooldown**               | Time in seconds that players must wait between trades.                                                                 | `cooldown: 60m`                     |

#### Example Configuration:
```yaml
wonder_time: "24h"
```


---

| **Alias**                  | **Description**                                                                                                      | **Example**                        |
|----------------------------|----------------------------------------------------------------------------------------------------------------------|------------------------------------|
| `wonder_time`              | Defines the waiting time for trades, set as "24h" by default.                                                         | `wonder_time: "24h"`               |
| `wonder_lore1`             | Text that appears when clicking to change the Pokémon.                                                                 | `wonder_lore1: "Click to change your pokemon"` |
| `wonder_lore2`             | Text that appears along with the Pokémon change text.                                                                 | `wonder_lore2: "for some other random"` |
| `wonder_cooldown`          | Cooldown message shown to players if they try to trade before the required time has passed.                           | `wonder_cooldown: "Cooldown"`      |
| `wonder_deny`              | Message displayed when the player attempts to trade before the cooldown period has expired.                           | `wonder_deny: "The required time has not yet passed."` |
| `wonder_message`           | Message notifying players when they can perform another trade after the cooldown period.                            | `wonder_message: "&f ➤ &dᴡᴏɴᴅᴇʀᴛʀᴀᴅᴇ: &aʏᴏᴜ ᴄᴀɴ ɴᴏᴡ ᴜꜱᴇ ᴡᴏɴᴅᴇʀᴛʀᴀᴅᴇ."` |
