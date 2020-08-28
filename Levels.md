The levels command are where you'll find the ability to lookup/display a user's level. This may be because you just leveled up and want to show off to your server, or because you're wanting to lookup someone else's level. Use `!b help levels` to see all level commands

Command | Description
--- | ---
[`lvl`](#lvl) | shows all available level lookup commands
[`combat`](#combat) | shows combat level
[`kc`](#kc) | shows boss kill counts
[`99s`](#99s) | shows level 99s
[`xp`](#xp) | shows weekly activity

---

### **`lvl`**

The `lvl` command shows all the level related commands. This is simply a helper command to keep the main help menu from getting too cluttered. The usage shows how to call any of these command names.  

[[screenshots/lvl_light.png|width=400px]]

#### Example usage

After you find the right level you want to look up, say attack, you can use it like so:

```
!b attack bluetrane
```

[[screenshots/att_command_light.png|width=300px]]

```
!b total zezima
```

[[screenshots/total_zezima_light.png|width=250px]]

---

### **`combat`**

The `combat` command retrieves hiscore data for a user then calculates their combat level.

#### Syntax

`!b [combat|cmb] <*username>`

#### Example usage

```
!b combat zezima
```

[[screenshots/combat_light.png|width=150px]]

---

### **`kc`**

The `kc` command retrieves hiscore data and shows all boss kill counts.

#### Syntax

`!b [kc|killcount|boss] <*username>`

#### Example usage

```
!b kc bluetrane
```

[[screenshots/kc_light.png|width=480px]]

---

### **`99s`**

The `99s` command retrieves hiscore data and displays all of a user's level 99s (and their respective XP).

#### Syntax

`!b [99s|99|max] <*username>`

#### Example usage

```
!b 99s bluetrane
```

[[screenshots/99s_light.png|width=200px]]

---

### **`xp`**

The `xp` command shows weekly activity for a user. This command retrieves both hiscore data and XP tracking data from Crystal Math Labs to display weekly activity. This includes overall level/XP gain, top 5 skills trained, and recent boss kills.

Use the `mxp` alias to see monthly activity.

Use the `yxp` alias to see yearly activity.

XP is only updated when using the `xp` alias.

#### Syntax

`!b [xp|mxp|yxp] <*username> `

#### Example usage

```
!b xp bluetrane
```

[[screenshots/xp_light.png|width=430px]]

> This pulls data from [Crystal Math Labs](https://crystalmathlabs.com).

---