# How to summon the bot

Each command starts with `!blue` or `!b`. Summon a list of the bots commands by typing `!blue help`. Read more about the [help](#help) command.

* `!blue help [command]` to see how to use the command
* `!blue help [category]` to see a description of the category

As long as you are in a channel that the bot is also in, you will be able to summon the bot. The bot scans messages and looks for the `!b` prefix. After the `!b` you put the command name (or alias) and then any additional parameters. Use the table below to look up specific commands and their syntax.

# Commands

Category | Command | Description
--- | --- | ---
[Links](https://github.com/zedchance/blues_bot.py/wiki/Links) | [`hiscore`](https://github.com/zedchance/blues_bot.py/wiki/Links#hiscore) | Links to hisore page for a user
| | [`wiki`](https://github.com/zedchance/blues_bot.py/wiki/Links#wiki) | Links to wiki page for a search
| | [`price`](https://github.com/zedchance/blues_bot.py/wiki/Links#price) | Responds with information about an item from the Grand Exchange 
| | [`rsbuddy`](https://github.com/zedchance/blues_bot.py/wiki/Links#rsbuddy) | Links to the RSBuddy page of a search
| | [`news`](https://github.com/zedchance/blues_bot.py/wiki/Links#news) | Displays latest news from OSRS site
| | [`monster`](https://github.com/zedchance/blues_bot.py/wiki/Links#monster) | Displays monster info
[Levels](https://github.com/zedchance/blues_bot.py/wiki/Levels) | [`lvl`](https://github.com/zedchance/blues_bot.py/wiki/Levels#lvl) | Shows all available level lookup commands
| | [`combat`](https://github.com/zedchance/blues_bot.py/wiki/Levels#combat) | Shows combat level
| | [`kc`](https://github.com/zedchance/blues_bot.py/wiki/Levels#kc) | Shows boss kill counts
| | [`99s`](https://github.com/zedchance/blues_bot.py/wiki/Levels#99s) | Shows level 99s
| | [`xp`](https://github.com/zedchance/blues_bot.py/wiki/Levels#xp) | Shows weekly activity
[Calculators](https://github.com/zedchance/blues_bot.py/wiki/Calculators) | [`tasks`](https://github.com/zedchance/blues_bot.py/wiki/Calculators#tasks) | Calculates estimated slayer tasks remaining
| | [`wines`](https://github.com/zedchance/blues_bot.py/wiki/Calculators#wines) | Calculates wines needed to level 99
| | [`zeah`](https://github.com/zedchance/blues_bot.py/wiki/Calculators#zeah) | Blood and Soul runecrafting calculator
| | [`rooftop`](https://github.com/zedchance/blues_bot.py/wiki/Calculators#rooftop) | Rooftop agility course calculator
| | [`wintertodt`](https://github.com/zedchance/blues_bot.py/wiki/Calculators#wintertodt) | Wintertodt firemaking calculator
| | [`alch`](https://github.com/zedchance/blues_bot.py/wiki/Calculators#alch) | High alchemy magic calculator
[Scores](https://github.com/zedchance/blues_bot.py/wiki/Scores) | [`bounty`](https://github.com/zedchance/blues_bot.py/wiki/Scores#bounty) | Shows bounty hunter score and rank
| | [`lms`](https://github.com/zedchance/blues_bot.py/wiki/Scores#lms) | Shows LMS scores and rank
| | [`clues`](https://github.com/zedchance/blues_bot.py/wiki/Scores#clues) | Shows clue scrolls for a user

## Help

**The `!b help` command shows a list of all available commands.**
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

[[screenshots/help_tasks_light.png|width=400px]]

---

## Other commands

Command | Description
--- | ---
`version` | Shows bot version information
`bug` | Links to the issue page
`vote` or `invite` | Links to vote or invite the bot 