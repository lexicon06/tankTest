Super Tanks - Complete Guide

# Super Tanks - Complete Guide

A comprehensive guide for the **'Super Tanks'** mod for **Left 4 Dead 2**, explaining all features, tank types, and configuration.

**Created:** 13 FEB 2025  
**Updated:** 19 NOV 2025  
**Authors:** Everice, ₦Ɇ₲₳₦

[Steam Workshop Page](https://steamcommunity.com/sharedfiles/filedetails/?id=2945298750)

## Description

This mod introduces a wide variety of enhanced Tank special infected with unique powers, abilities, and increased difficulty. Tanks are categorized into classes (Common, Variant, Overlord, and Hidden), each with escalating challenges. The mod is highly configurable, allowing server hosts and players to tailor the experience.

## Requirements

*   **VSLib (Base Mod):** [https://steamcommunity.com/sharedfiles/filedetails/?id=2402581049](https://steamcommunity.com/sharedfiles/filedetails/?id=2402581049)
*   **Ultra Particles (Optional, for effects):** [https://steamcommunity.com/workshop/filedetails/?id=2788767492](https://steamcommunity.com/workshop/filedetails/?id=2788767492)
*   **Textures (Optional, for effects):** [https://steamcommunity.com/workshop/filedetails/?id=2778742681](https://steamcommunity.com/workshop/filedetails/?id=2778742681)
*   **All in One Ultra Particles (Alternative):** [https://steamcommunity.com/sharedfiles/filedetails/?id=2631034021](https://steamcommunity.com/sharedfiles/filedetails/?id=2631034021)

## Key Information

*   **Creator:** Everice
*   **Base Mod:** VSLib
*   **Server Compatibility:** Local Host, Dedicated Server
*   **Incompatible Maps:** Tank Challenge, Tanks Playground, Chernobyl (may cause crashes/glitches)
*   **Notes:** Works with custom campaigns but can be unstable on highly detailed maps. Constantly updated.

## Configuration Files

**Location:** Steam\\steamapps\\common\\Left 4 Dead 2\\left4dead2\\ems\\evericemod\\super\_tanks

**Note:** Settings have a 10-second delay to load and can be changed mid-game via files, not console.

### Files

*   **general\_setting.txt** - Global mod settings.
    *   Key Settings: Disable\_All\_Powers, Godmode, Hidden\_Tank\_Enable / Chance, Overlord\_Tank\_Limit, Tank\_Spawn\_Notify, Spawn\_Mod\_Tanks\_Only / Spawn\_Custom\_Tanks\_Only / Spawn\_Both\_Tanks
*   **tank\_setting.txt** - Base settings for all super tanks (Common class).
    *   Key Settings: Base\_Damage, Base\_Health, Difficulty\_Appearance, Enable, Fire\_Immune, Overlord\_Chance, Variant\_Chance
*   **tank\_power\_setting.txt** - Settings for individual tank powers.
*   **custom\_tanks/** - Folder for user-created tank files.
    
    **Note:** File size should not exceed 12KB. Use 'Number\_Custom\_Tank\_File' in general\_setting.txt to define the number of files.
    
    **Template:**
    
    Tank\_Name: "Custom\_Tank"
    Enable: "true"
    Tank\_Class: "common | variant | overlord"
    Base\_Health: 4000
    Base\_Damage: 100
    Glow\_Color: "r255,g255,b255"
    Skin\_Color: "r255,g255,b255"
    Glow\_Type: 3
    Fire\_Immune: "false"
    Powers: "Fire,Acid\_Variant,Swift\_Overlord"
    Difficulty\_Appearance: 5
    Finale\_Only: "false"
    
    **Available Powers:** Acid, Admin, Alchemist, Binder, Black\_Hole, Bloodlust, Boomer, Death, Earthquake, Enrage, Explosive, Fire, Freezing, Illusion, Immortal, Injury, Lightning, Mech, Meteor, Necromancer, Phantom, Poison, Police, Reflect, Shield, Spawner, Steelweaver, Swift, Thief, Trickster, Wind
    

## Tank Classes

### Common

**Description:** Standard super tanks. Usually easier to deal with.  
**Spawn Chance:** Base chance defined per-tank in tank\_setting.txt.

**Examples:** Shield Tank, Swift Tank, Illusion Tank, Black Hole Tank, Boomer Tank, Lightning Tank, Death Tank, Fire Tank, Spawner Tank, Injury Tank, Explosive Tank, Earthquake Tank, Bloodlust Tank, Alchemist Tank, Meteor Tank, Reflector Tank, Immortal Tank, Acid Tank, Freezing Tank, Necromancer Tank, Mech Tank, Trickster Tank, Admin Tank, Phantom Tank, Enrage Tank, Wind Tank, Steelweaver Tank, Thief Tank, Binder Tank, Poison Tank, Police Tank

### Variant

**Description:** Tougher versions of Common tanks with enhanced abilities.  
**Spawn Chance:** Default 30% (configurable per-tank).

**Examples:** Fortress Tank (Shield), Shift Tank (Swift), Singularity Tank (Black Hole), Corrupted Tank (Boomer), Thunderstorm Tank (Lightning), Void Tank (Death), Hellfire Tank (Fire), General Tank (Spawner), Nuke Tank (Explosive), Doomsday Tank (Meteor), Rupture Tank (Earthquake), Elementalist Tank (Alchemist), Infectious Tank (Injury), Bloodhunger Tank (Bloodlust), Samsara Tank (Immortal), Hydrofrost Tank (Freezing), Corrosive Tank (Acid), Delusion Tank (Illusion), Disarm Tank (Reflect), Legion Tank (Mech), Jester Tank (Trickster), Shaman Tank (Necromancer), Abusive Tank (Admin), Wraith Tank (Phantom), Berserker Tank (Enrage), Tempest Tank (Wind), Steelforge Tank (Steelweaver), Purloiner Tank (Thief), Linker Tank (Binder), Venomous Tank (Poison), SWAT Tank (Police)

### Overlord

**Description:** The toughest variant of specific tanks. All are immune to fire.  
**Spawn Chance:** Default 10% (configurable per-tank).

**Examples:** Inferno Tank (Fire/Hellfire), Thunderwrath Tank (Lightning/Thunderstorm), Voidwalker Tank (Swift/Shift), Soulrender Tank (Death/Void), Cataclysm Tank (Boomer/Corrupted), Aegisbreaker Tank (Shield/Fortress), Eventhorizon Tank (Black Hole/Singularity), Annihilator Tank (Explosive/Nuke), Gravecaller Tank (Necromancer/Shaman), Armageddon Tank (Meteor/Doomsday), Eternaldread Tank (Immortal/Samsara), Frostreaper Tank (Freezing/Hydrofrost), Broodlord Tank (Spawner/General), Atherion Tank (Mech/Legion), Mirrorbane Tank (Reflect/Disarm)

### Hidden

**Description:** The ultimate challenge. Extremely low chance to spawn. Very difficult.  
**Spawn Chance:** Default 1% (configurable in general\_setting.txt).  
**Variant Chance:** 30% chance to be a variant hidden.

*   **Authority Tank:** Uses many abilities from Common and Variant tanks rapidly.
*   **Arcana Tank (Variant):** Cycles through different Overlord forms during battle, using their most powerful attacks.

**Note:** Victory is unlikely. Running is often the best strategy.

## Recommended Settings Note

The guide includes a 'Recommended Mod Settings' section with pre-configured values for a balanced, challenging experience for veteran players.

## Community Pages

*   **Ideas & Suggestions:** [https://steamcommunity.com/workshop/filedetails/discussion/2945298750/3792632890312252997/](https://steamcommunity.com/workshop/filedetails/discussion/2945298750/3792632890312252997/)
*   **Bug Reports:** [https://steamcommunity.com/workshop/filedetails/discussion/2945298750/3828662662954870539/](https://steamcommunity.com/workshop/filedetails/discussion/2945298750/3828662662954870539/)