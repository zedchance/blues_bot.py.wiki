If you're [getting the bot working on your own machine](https://github.com/zedchance/blues_bot.py/blob/master/CONTRIBUTING.md#getting-the-bot-to-work-on-your-own-machine) you'll need to make sure you have all the dependencies installed. 

If you're using `pipenv` you can run this command:

```
pipenv install
```

After that you can start the bot by running:

```
pipenv run python main.py
```

Otherwise, make sure you have all of the following dependencies installed in your Python installation.

Python Library | Description
--- | ---
[discord.py](https://discordpy.readthedocs.io/en/latest/) | Discord bot API
[requests](https://github.com/psf/requests) | HTTP request library
[BeautifulSoup](https://www.crummy.com/software/BeautifulSoup/) | Web scraping tool
[matplotlib](https://matplotlib.org) | Python 2D plotting library
[OSRSBox](https://www.osrsbox.com/) | OSRS item and monster API
[asyncio](https://docs.python.org/3/library/asyncio.html) | Asynchronous I/O
[pytz](https://pythonhosted.org/pytz/) | Timezone definitions
[tabulate](https://pypi.org/project/tabulate/) | Nicely formatted tables

---

The following are submodules and should clone automatically if you add the `--recurse-submodules` flag to the clone command.

```
git clone --recurse-submodules https://github.com/zedchance/blues_bot.py.git
```

Submodule | Description
--- | ---
[embed_help](https://github.com/zedchance/embed_help) | Better looking help messages

> XP tracking is done using [Crystal Math Labs](https://crystalmathlabs.com)