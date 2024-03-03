# Items

Let's start with the configuration. Item configuration is at the top of config.yml

```
Items:
  Trap:
    DisplayName: "&eTrap" # Display name
    enabled: true # Enable this item?
    Material: NETHERITE_SCRAP # Material - List of material: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html
    despawn_delay: 120
    Lore:
      - "&f"
      - "  &fRarity: §eLegendary  "
      - "&f"
      - "  &fDescription:"
      - "   &fWhen using &7(RCB)&f"
      - "   &fplaces obsidian box &63x3"
      - "&f"
    Craft:
      enabled_craft: true # i create in future edit custom craft
      # Then craft when enabled is
      #BBB
      #BSB Where B - Obsidian, S - Netherite ignot
      #BBB

  Plast:
    DisplayName: "&bPlast"
    enabled: true
    Material: DRIED_KELP
    despawn_delay: 120
    Lore:
    - "&f"
    - "  &fRarity: §bUltra-Rare  "
    - "&f"
    - "  &fDescription:"
    - "   &fWhen using &7(RCB)&f"
    - "   &fplaces obsidian plast &63x3"
    - "&f"
  Craft:
    enabled_craft: true # i create in future edit custom craft
    # Then craft when enabled is
    #BBB
    #BSB Where B - Obsidian, S - Diamond
    #BBB
```
Trap item when used to create 3x3 cube blocks from OBSIDIAN.

You can change the material on this item. DisplayName lore etc.

and also with the second item