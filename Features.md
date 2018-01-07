## Search for beats via text
There is a search functionality in the tool that can find story beats based off of their text.

![Interview Editor - Find](https://i.imgur.com/Wzj3haN.png)

Steps: 

1. Enter the text to search for in the search box (located in the top right of the main editor window) by either clicking into it or by pressing **CTRL + F** to have the cursor dropped into the box.
2. Click the **Find** button to begin the search or press the **Enter** key.

The tool pops up a window displaying a table of all the story beats that include what was searched for. Double clicking any of the cells in the table will load that beat into the main editor window.

![Interview Editor - Results Found](https://i.imgur.com/wrS0qA4.png)

Searches are case insensitive by default. They can be made case sensitive by changing the [Case sensitive search](https://github.com/aliciayeargin/InterviewEditor/wiki/Settings#case-sensitive-search) setting. (Edit > Settings > Case sensitive search)

## Generate a table of all beats
The tool can generate a table showing all beats in the current file.

![Interview Editor - Generate Table of All Beats](https://i.imgur.com/LJIP4I5.png)

Menu method:
1. Click on **View** in the top menu.
2. Click on **Beat table...**

Shortcut method:
1. Press **CTRL + T**.

The tool pops up a window displaying a table of all the story beats. Double clicking any of the cells in the table will load that beat into the main editor window.

![Interview Editor - Table of All Beats](https://i.imgur.com/WbzQVar.png)

## Find all dead end beats

A "dead end" or "dead" beat is any beat that does not lead to another beat. The tool can generate a list of dead beats to help in determining where dialog end points currently are in the project. (Note: It is expected to have end points in dialog, so at least one dead beat would be necessary to finish the story or multiple if there are multiple endings.)

![Interview Editor - Find Dead End Beats](https://i.imgur.com/C4cQ5bS.png)

Steps: 

1. Click on **View** in the top menu.
2. Click on **Find dead beats...**

The tool pops up a window displaying a table of all the dead beats. Double clicking any of the cells in the table will load that beat into the main editor window.

![Interview Editor - Table of Dead End Beats](https://i.imgur.com/bud9Nsp.png)

## Find all orphaned beats

An "orphaned" beat is any beat that does not have any beats leading to it. The tool can generate a list of orphaned beats to help in determining any potentially inaccessible dialog points. (Note: Starting points in dialog will technically be orphaned, so not all beats listed as orphaned are necessarily inaccessible.)

![Interview Editor - Find Orphaned Beats](https://i.imgur.com/Yjgj0ll.png)

Steps: 

1. Click on **View** in the top menu.
2. Click on **Find orphaned beats...**

The tool pops up a window displaying a table of all the orphaned beats. Double clicking any of the cells in the table will load that beat into the main editor window.

![Interview Editor - Table of Orphaned Beats](https://i.imgur.com/obZuNRU.png)

## Find all previous beats

The tool currently only displays one previous story beat. However, it is possible for a story beat to have multiple previous beats. The tool can generate a list of all previous story beats for the currently selected beat.

![Interview Editor - Find All Previous Beats](https://i.imgur.com/a6GvujF.png)

Menu method:
1. Click on **View** in the top menu.
2. Click on **Find previous beats...**

Shortcut method:
1. Press **CTRL + P**.

Button method:
1. Click the **Find All** button in the section labeled "Previous" on the main editor window.

The tool pops up a window displaying a table of all previous beats. Double clicking any of the cells in the table will load that beat into the main editor window.

![Interview Editor - Table of All Previous Beats](https://i.imgur.com/2UsjPBf.png)

## Find all unwritten beats

The tool can show a list of all story beats that were created but didn't actually get written (i.e. they still have the default "NEW" text).

![Interview Editor - Find unwritten beats](https://i.imgur.com/KQ0pBte.png)

Steps: 
1. Click on **View** in the top menu.
2. Click on **Find unwritten beats...**

![Interview Editor - Table of All Unwritten Beats](https://i.imgur.com/HwHAwuf.png)

The tool pops up a window displaying a table of all unwritten beats. Double clicking any of the cells in the table will load that beat into the main editor window.

## Keyboard shortcuts

Here is a list of the currently supported keyboard shortcuts: 
* **CTRL + N** = Create a new file.
* **CTRL + S** = Save the current file.
* **CTRL + SHIFT + S** = Save as a new file.
* **CTRL + O** = Open a file.
* **CTRL + Q** = Exit the tool.
* **CTRL + F** = Drops the cursor into the Find search box.
* **CTRL + '+'** = Load the next beat.
* **CTRL + '-'** = Load the previous beat.
* **CTRL + 1** = Load the next beat listed for choice 1.
* **CTRL + 2** = Load the next beat listed for choice 2.
* **CTRL + 3** = Load the next beat listed for choice 3.
* **CTRL + T** = Load the table with all of the story beats listed.
* **CTRL + P** = Load a table listing all of the previous story beats.
* **F1** = Opens the wiki for the tool.

***

### **Previous Section**: [How to Use](https://github.com/aliciayeargin/InterviewEditor/wiki/How-to-Use) | **Next Section**: [Settings](https://github.com/aliciayeargin/InterviewEditor/wiki/Settings)