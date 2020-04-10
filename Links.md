The bot can return useful URLs for an easy way to share/lookup a link. Some commands like `price` and `wiki` return more information than just a URL. These can be easily used to share information in your server. `!b help links` shows a list of available commands.  

Command | Description
--- | ---
[`hiscore`](#hiscore) | Links to hisore page for a user
[`wiki`](#wiki) | Links to wiki page for a search
[`price`](#price) | Responds with information about an item from the Grand Exchange 
[`rsbuddy`](#rsbuddy) | Links to the RSBuddy page of a search
[`news`](#news) | Displays latest news from OSRS site
[`monster`](#monster) | Displays monster info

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
!b wiki yew longbow
```

[[screenshots/wiki_light.png|width=400px]]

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

[[screenshots/news_light.png|width=500px]]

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
