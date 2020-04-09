# How to summon the bot

Each command starts with `!blue` or `!b`. Summon a list of the bots commands by typing `!blue help`.  
* `!blue help [command]` to see how to use the command  
* `!blue help [Category]` to see a description of the category  

# Commands

* [Help](#help)
  * [Example usage](#example-usage)
* [Links](#links)
  * [**`hiscore`**](#hiscore)
  * [**`wiki`**](#wiki)
  * [**`price`**](#price)
  * [**`rsbuddy`**](#rsbuddy)
  * [**`news`**](#news)
  * [**`monster`**](#monster)
* [Levels](#levels)
  * [**`lvl`**](#lvl)
  * [**`combat`**](#combat)
  * [**`kc`**](#kc)
  * [**`99s`**](#99s)
  * [**`xp`**](#xp)
* [Calculators](#calculators)
  * [**`tasks`**](#tasks)
  * [**`wines`**](#wines)
  * [**`zeah`**](#zeah)
  * [**`rooftop`**](#rooftop)
  * [**`wintertodt`**](#wintertodt)
  * [**`alch`**](#alch)
* [Scores](#scores)
  * [**`bounty`**](#bounty)
  * [**`lms`**](#lms)
  * [**`clues`**](#clues)
* [Other commands](#other-commands)

## Help

**`!b help`. The help command shows a list of all available commands.**
[[screenshots/help_light.png|width=500px]]  
You can call `!b help` with a command name after to show information on how to use each command. The important information from this command is the syntax of other commands. This also shows any alias a command might have. You can choose any name inside square brackets `[]`, and must add options in angle brackets `<>`. (The asterisk `*` indicates that you can have multiples words for the parameter. This is only shown on username to handle usernames with spaces.)  

### Example usage

```
!b help attack
```

[[screenshots/help_att_light.png|width=350px]]

```
!b help tasks
```

_screenshot needed_

## Links
The bot can return useful URLs for an easy way to share/lookup a link. Some commands like `price` and `wiki` return more information than just a URL. These can be easily used to share information in your server. `!b help links` shows a list of available commands.  

Category | Command | Description
--- | --- | ---
Links | [`hiscore`](#hiscore) | Links to hisore page for a user
| | [`wiki`](#wiki) | Links to wiki page for a search
| | [`price`](#price) | Responds with information about an item from the Grand Exchange 
| | [`rsbuddy`](#rsbuddy) | Links to the RSBuddy page of a search

[[screenshots/links_light.png|width=550px]]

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

_screenshot needed_

---

### **`price`**

The `price` command retrieves information from the Grand Exchange website. This information includes the current price, price trend, and change over last 30/90/180 days. The last 180 days of price data is graphed. The footer includes high alch price, buy limit, and whether or not the item is members.

#### Syntax

`!b [price|-g|ge] <*search_description>`

#### Example usage

```
!b price trident
```

[[screenshots/ge_light_graph.png|width=500px]]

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

### **`news`**

The `news` command pulls the latest story from the _Old School Runescape_ news page. It displays a paragraph or two of the latest story, along with a link to read more and an image (if available). It also shows small blurbs of the prior 3 stories to that along with their category.

#### Syntax

`!b [news|latest]`

#### Example usage

```
!b news
```

_screenshot needed_

---

### **`monster`**

The `monster` command pulls information about a monster and displays it. The command shows a short description, an image (if available), and a link to the wiki.

#### Syntax

`!b [monster|qs] <*monster>`

#### Example usage

```
!b monster goblin
```

_screenshot needed_

---

## Levels

The levels command are where you'll find the ability to lookup/display a user's level. This may be because you just leveled up and want to show off to your server, or because you're wanting to lookup someone else's level. Use `!b help levels` to see all level commands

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

[[screenshots/lvl_light.png|width=400px]]

#### Example usage

After you find the right level you want to look up, say attack, you can use it like so:

```
!b attack bluetrane
```

[[screenshots/att_command_light.png|width=250px]]

```
!b total zezima
```

[[screenshots/total_zezima_light.png|width=250px]]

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

#### Syntax

`!b [xp|tracker|gains] <*username>`

#### Example usage

```
!b xp bluetrane
```

[[screenshots/xp_light.png|width=430px]]

> This pulls data from [Crystal Math Labs](https://crystalmathlabs.com).

---

## Calculators
The bot contains some common helper calculators. These are mainly calculators that have been added because I myself needed them at the time. Most of them pull hiscore data and then use commmon calculations to display results. `!b help calculators` can be used to see all available calculators with short descriptions.

Category | Command | Description
--- | --- | ---
Calculators | [`tasks`](#tasks) | Calculates estimated slayer tasks remaining
| | [`wines`](#wines) | Calculates wines needed to level 99
| | [`zeah`](#zeah) | Blood and Soul runecrafting calculator
| | [`rooftop`](#rooftop) | Rooftop agility course calculator

[[screenshots/calculators_light.png|width=400px]]

---

### **`tasks`**

The `tasks` command shows rough Slayer calculations based on your current Slayer XP and tasks completed.

#### Syntax

`!b [tasks|task] <num_of_tasks> <*username>`

#### Example usage

```
!b tasks call
```

_screenshot needed_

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
!b zeah call
```

_screenshot needed_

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

_screenshot needed_

---

### **`alch`**

The `alch` command retrieves hiscore information for a user and displays relevent high alchemy magic training info. This includes number of Nature runes until level up, with approximate cost and time. If the user is already level 99 it will show info until next "virtual" level.

#### Syntax

`!b [alch|ha] <*username>`

#### Example usage

```
!b alch bluetrane
```

_screenshot needed_

---

## Scores
The scores commands flush out the rest of the hiscore lookup commands. These are separated from the level commands because they don't have to do with a user's certain levels. These are the "other" things in your hiscore such as clue scrolls and LMS/Bounty Hunter score and rank. `!b help scores` shows a list of the commands available  

Category | Command | Description
--- | --- | ---
Scores | [`bounty`](#bounty) | shows bounty hunter score and rank
| | [`lms`](#lms) | shows LMS scores and rank
| | [`clues`](#clues) | shows clue scrolls for a user

[[screenshots/scores_light.png|width=350px]]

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

[[screenshots/clues_light.png|width=450px]]

---

## Other commands

Command | Description
--- | ---
`version` | shows the current version of the bot  
`bug` | links to the [issue/bug](https://github.com/zedchance/blues_bot.py/issues) page