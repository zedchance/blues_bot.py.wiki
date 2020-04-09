# How to summon the bot

Each command starts with `!blue` or `!b`. Summon a list of the bots commands by typing `!blue help`.  
* `!blue help [command]` to see how to use the command  
* `!blue help [Category]` to see a description of the category  

# Commands

* [Help](#help)
  * [Example usage](#example-usage)
* [Levels](#levels)
  * [**`lvl`**](#lvl)
  * [**`combat`**](#combat)
  * [**`kc`**](#kc)
  * [**`99s`**](#99s)
  * [**`xp`**](#xp)
* [Scores](#scores)
  * [**`bounty`**](#bounty)
  * [**`lms`**](#lms)
  * [**`clues`**](#clues)
* [Calculators](#calculators)
  * [**`tasks`**](#tasks)
  * [**`wines`**](#wines)
  * [**`zeah`**](#zeah)
  * [**`rooftop`**](#rooftop)
* [Links](#links)
  * [**`hiscore`**](#hiscore)
  * [**`wiki`**](#wiki)
  * [**`price`**](#price)
  * [**`rsbuddy`**](#rsbuddy)
* [Other commands](#other-commands)

## Help

**`!b help`. The help command shows a list of all available commands.**
<img src="https://github.com/zedchance/blues_bot.py/raw/master/screenshots/help_light.png" width="500">  
You can call `!b help` with a command name after to show information on how to use each command. The important information from this command is the syntax of other commands. This also shows any alias a command might have. You can choose any name inside square brackets `[]`, and must add options in angle brackets `<>`. (The asterisk `*` indicates that you can have multiples words for the parameter. This is only shown on username to handle usernames with spaces.)  

### Example usage

```
!b help attack
```

<img src="https://github.com/zedchance/blues_bot.py/raw/master/screenshots/help_att_light.png" width="350">

```
!b help tasks
```

<img src="" width="">

## Levels

Use `!b help levels` to see all level commands

Category | Command | Description
--- | --- | ---
Levels | [`lvl`](#lvl) | shows all available level lookup commands
| | [`combat`](#combat) | shows combat level
| | [`kc`](#kc) | shows boss kill counts
| | [`99s`](#99s) | shows level 99s
| | [`xp`](#xp) | shows weekly activity

---

### **`lvl`**

The `lvl` command shows all the level related commands. This is simply a helper command to keep the main help menu from getting too cluttered. The usage shows how to call any of these command names.  

<img src="https://github.com/zedchance/blues_bot.py/raw/master/screenshots/lvl_light.png" width="400">

#### Example usage

After you find the right level you want to look up, you can call the command like so:

```
!b attack bluetrane
```

<img src="https://github.com/zedchance/blues_bot.py/raw/master/screenshots/att_command_light.png" width="250">

```
!b total zezima
```

<img src="https://github.com/zedchance/blues_bot.py/raw/master/screenshots/total_zezima_light.png" width="250">

---

### **`combat`**

The `combat` command retrieves hiscore data for a user then calculates their combat level.

#### Syntax

`!b [combat|cmb] <*username>`

---

### **`kc`**

The `kc` command retrieves hiscore data and shows all boss kill counts.

#### Syntax

`!b [kc|killcount|boss] <*username>`

#### Example usage

```
!b kc bluetrane
```

<img src="https://github.com/zedchance/blues_bot.py/raw/master/screenshots/kc_light.png" width="480">

---

### **`99s`**

The `99s` command retrieves hiscore data and displays all of a user's level 99s (and their respective XP).

#### Syntax

`!b [99s|99|max] <*username>`

#### Example usage

```
!b 99s bluetrane
```

<img src="https://github.com/zedchance/blues_bot.py/raw/master/screenshots/99s_light.png" width="200">

---

### **`xp`**

The `xp` command shows weekly activity for a user. This command retrieves both hiscore data and XP tracking data from Crystal Math Labs to display weekly activity. This includes overall level/XP gain, top 5 skills trained, and recent boss kills.

#### Syntax

`!b [xp|tracker|gains] <*username>`

#### Example usage

```
!b xp bluetrane
```

<img src="https://github.com/zedchance/blues_bot.py/raw/master/screenshots/xp_light.png" width="430">

> This pulls data from [Crystal Math Labs](https://crystalmathlabs.com).

---

## Scores
`!b help scores` shows a list of the commands available  

Category | Command | Description
--- | --- | ---
Scores | [`bounty`](#bounty) | shows bounty hunter score and rank
| | [`lms`](#lms) | shows LMS scores and rank
| | [`clues`](#clues) | shows clue scrolls for a user

<img src="https://github.com/zedchance/blues_bot.py/raw/master/screenshots/scores_light.png" width="350">

---

### **`bounty`**

The `bounty` command retrieves hiscore data for a user and displays Bounty Hunter scores and rank.

#### Syntax

`!b [bounty|bh] <*username>`

---

### **`lms`**

The `lms` command retrieves hiscore data for a user and displays Last Man Standing score and rank.

#### Syntax

`!b lms <*username>`

---

### **`clues`**

The `clues` command retrieves hiscore data for a user and displays clue scrolls.

#### Syntax

`!b [clues|clue|scrolls] <*username>`

#### Example usage

```
!b clues bluetrane
```

<img src="https://github.com/zedchance/blues_bot.py/raw/master/screenshots/clues_light.png" width="450">

---

## Calculators
`!b help calculators` can be used to see all available calculators with short descriptions.

Category | Command | Description
--- | --- | ---
Calculators | [`tasks`](#tasks) | Calculates estimated slayer tasks remaining
| | [`wines`](#wines) | Calculates wines needed to level 99
| | [`zeah`](#zeah) | Blood and Soul runecrafting calculator
| | [`rooftop`](#rooftop) | Rooftop agility course calculator

<img src="https://github.com/zedchance/blues_bot.py/raw/master/screenshots/calculators_light.png" width="400">

---

### **`tasks`**

The `tasks` command shows rough Slayer calculations based on your current Slayer XP and tasks completed.

#### Syntax

`!b [tasks|task] <num_of_tasks> <*username>`

#### Example usage

```
!b tasks call
```

_screenshot_

---

### **`wines`**

The `wines` command retrieves hiscore data for a user and displays relevent information to reach 99 cooking using the wine making method.

#### Syntax

`!b [wines|wine] <*username>`

#### Example usage

```
!b wines zezima
```

<img src="https://github.com/zedchance/blues_bot.py/raw/master/screenshots/wines_light.png" width="320">

---

### **`zeah`**

The `zeah` command retrieves hiscore data for a user and displays relevent Zeah runcrafting data. This includes both Blood and Soul rune information, depending on the level of the user.

#### Syntax

`!b [zeah|bloods|blood|souls|soul] <*username>`

#### Example usage

```
!b zeah call
```

_screenshot_

---

### **`rooftop`**

The `rooftop` command retrieves hiscore data for a user and displays rooftop agility course information. This includes laps until next level, and laps to next course. If the user is above level 90 then it shows laps until level 99.

#### Syntax

`!b rooftop <*username>`

#### Example usage

```
!b rooftop bluetrane
```

<img src="https://github.com/zedchance/blues_bot.py/raw/master/screenshots/rooftop_light.png" width="450">

---

## Links
The bot can return useful URLs for an easy way to share/lookup a link. `!b help links` shows a list of available commands.  

Category | Command | Description
--- | --- | ---
Links | [`hiscore`](#hiscore) | Links to hisore page for a user
| | [`wiki`](#wiki) | Links to wiki page for a search
| | [`price`](#price) | Responds with information about an item from the Grand Exchange 
| | [`rsbuddy`](#rsbuddy) | Links to the RSBuddy page of a search

<img src="https://github.com/zedchance/blues_bot.py/raw/master/screenshots/links_light.png" width="550">

---

### **`hiscore`**

The `hiscore` command simply returns a URL to the user's hiscore page. This is a helper command to easily send a link to a users hiscore.

#### Syntax

`!b [hiscore|hiscores|-h] <*username>`

#### Example usage

```
!b hiscore bluetrane
```

This returns:

```
https://secure.runescape.com/m=hiscore_oldschool/hiscorepersonal.ws?user1=bluetrane
```

---

### **`wiki`**

The `wiki` command returns a short description of an item along with an image if available and a URL to the page. 

#### Syntax

`!b [wiki|-w] <*search_description>`

#### Example usage

```
!b wiki call
```

_screenshot_

---

### **`price`**

The `price` command retrieves information from the Grand Exchange website. This information includes the current price, price trend, and change over last 30/90/180 days. The last 180 days of price data is graphed. The footer includes high alch price, buy limit, and whether or not the item is members.

#### Syntax

`!b [price|-g|ge] <*search_description>`

#### Example usage

```
!b price trident
```

<img src="https://github.com/zedchance/blues_bot.py/raw/master/screenshots/ge_light_graph.png" width="500">

---

### **`rsbuddy`**

The `rsbuddy` command returns a URL to the RSBuddy page for an item.

#### Syntax

`!b [rsbuddy|-rsb] <*search_description>`

#### Example usage

```
!b rsbuddy rune plate
```

Returns

```
https://rsbuddy.com/exchange?search=rune+plate
```

---

## Other commands

Command | Description
--- | ---
`version` | shows the current version of the bot  
`bug` | links to the [issue/bug](https://github.com/zedchance/blues_bot.py/issues) page