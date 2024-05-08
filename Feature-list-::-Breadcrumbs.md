Welcome to the Jo_Bar wiki!

Features:

A core feature is the breadcrumb system. Players collect breadcrumbs (keywords) that they use in dialogue. 
The following needs to be implemented in order to have the breadcrumb system to work:

- press B anytime and open the breadcrumb window. This window contains all the keywords. In due time this window can have sorting (alphabetical, relevance etc...). The underlying datastructure is a simple array.
- the breadcrumb menu needs a GUI. We need a 9-slice tile + font
- You need to be able to navigate in the breadcrumb menu with the arrow keys
- More information about a specific breadcrumb is hidden in a journal-style entry. We can expand the journal entry as we progress in the game
- We'll need to be able to add new breadcrumbs. Either in dialogue or by collision with another object or through some other in-game event