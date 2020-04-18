The bot contains some common helper calculators. These are mainly calculators that have been added because I myself needed them at the time. Most of them pull hiscore data and then use commmon calculations to display results. `!b help calculators` can be used to see all available calculators with short descriptions.

Command | Description
--- | ---
[`tasks`](#tasks) | Calculates estimated slayer tasks remaining
[`wines`](#wines) | Calculates wines needed to level 99
[`zeah`](#zeah) | Blood and Soul runecrafting calculator
[`rooftop`](#rooftop) | Rooftop agility course calculator
[`wintertodt`](#wintertodt) | Wintertodt firemaking calculator
[`alch`](#alch) | High alchemy magic calculator

[[screenshots/calculators_light.png|width=400px]]

---

### **`tasks`**

The `tasks` command shows rough Slayer calculations based on your current Slayer XP and tasks completed.

#### Syntax

`!b [tasks|task] <num_of_tasks> <*username>`

#### Example usage

```
!b tasks 300 I got buddd
```

[[screenshots/tasks_light.png|width=400px]]

---

### **`wines`**

The `wines` command retrieves hiscore data for a user and displays relevent information to reach 99 cooking using the wine making method.

#### Syntax

`!b [wines|wine] <*username>`

#### Example usage

```
!b wines zezima
```

[[screenshots/wines_light.png|width=320px]]

---

### **`zeah`**

The `zeah` command retrieves hiscore data for a user and displays relevent Zeah runcrafting data. This includes both Blood and Soul rune information, depending on the level of the user.

#### Syntax

`!b [zeah|bloods|blood|souls|soul] <*username>`

#### Example usage

```
!b zeah I got buddd
```

[[screenshots/zeah_light.png|width=400px]]

---

### **`rooftop`**

The `rooftop` command retrieves hiscore data for a user and displays rooftop agility course information. This includes laps until next level, and laps to next course. If the user is above level 90 then it shows laps until level 99.

#### Syntax

`!b rooftop <*username>`

#### Example usage

```
!b rooftop bluetrane
```

[[screenshots/rooftop_light.png|width=450px]]

---

### **`wintertodt`**

The `wintertodt` command retrieves hiscore information for a user and displays relevent Wintertodt firemaking information. It includes average XP per kill, kills to level up, and kills to level 99.

#### Syntax

`!b [wintertodt|wt] <*username>`

#### Example usage

```
!b wt bluetrane
```

[[screenshots/wt_light.png|width=400px]]

---

### **`alch`**

The `alch` command retrieves hiscore information for a user and displays relevent high alchemy magic training info. This includes number of Nature runes until level up, with approximate cost and time. If the user is already level 99 it will show info until next "virtual" level.

#### Syntax

`!b [alch|ha] <*username>`

#### Example usage

```
!b alch bluetrane
```

[[screenshots/alch_light.png|width=300px]]

---
