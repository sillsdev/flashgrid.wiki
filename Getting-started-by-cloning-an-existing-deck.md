Anki assumes that you will be creating all of your flashcards from scratch. If you want to instead use someone else's deck as a starting point--we'll call this the 'instructor's deck'--then you'll need to clone some or all of these:

* The instructor's deck.
* The data records (Notes) associated with the cards in that deck.
* The corresponding Note Types (which determine which fields are available and which flashcards will be auto-generated).

## Using existing Note Types

If you don't need to copy any of their data, then the only thing you need is the Note Type:

1. The instructor uses File, Export to create an APKG file (selecting only the deck in question).
1. Import it by double-clicking the APKG (or via File, Import).
1. Use Tools, Manage Note Types to clone the Note Type(s) you'll be using and give them helpful names, such as ArabicWord and ArabicSentence. (This cloning step is optional but recommended, except when you're sure you really want multiple decks to stay in sync with regard to their fields and flashcard templates.)
1. Create a new deck and create new Note records in it using the new Note Type(s).
1. Delete your copy of the instructor's deck, and its Note Type(s).

== Reusing existing data by cloning

If there was useful data (such as pictures/videos, or meanings in a language such as English) in the instructor's deck which you wish to repurpose for a different language deck, then you'll need to clone the data. This will generate a brand new ID for each Note record and flashcard so that you can all freely share/sync your decks as you please. You shouldn't just directly edit the imported data because then Anki would attempt to do a merge or overwrite if these two decks (or any other derivatives) ever ended up on the same computer.

1. The instructor uses File, Export to create an APKG file (selecting only the deck in question).
1. Import it by double-clicking the APKG (or via File, Import).
1. [Install FlashGrid](https://ankiweb.net/shared/info/1696860493) by pasting 1696860493 into Tools, Addons, Install. Restart Anki.
1. There should be new menu option under Tools for copying a deck. Click it.
1. Choose "Clone All" for all note types unless you are sure that you want changes made to one note type (on any computer) to affect both decks (on all computers). Use Tools, Manage Note Types to give them helpful names, such as ArabicWord and ArabicSentence.
1. Delete your copy of the instructor's deck, and its Note Type(s).
1. Start editing and [creating Notes](Creating-a-card).

Optionally, you may want to first disable all the copied cards, and only enable them once you've entered useful data into them.

## Disabling multiple flashcards

1. Go to the Browse view and select your new deck on the left side
1. If you only want to disable some of your cards, enter a search query that finds them (or choose one of the provided canned searches on the left side).
1. Click any flashcard row and choose Edit, Select All (Ctrl+A). 
1. Click the Suspend button to disable all the selected cards. 

## Enabling multiple flashcards

1. To efficiently enable a set of newly-created or newly-completed cards, it's very helpful if they have the same tag. Here, we'll assume they've all been tagged with a "d13" tag (for "day 13").
1. Go to Browse, then type a query into the search bar. Example: `tag:"d13"`
1. Press Enter, then click any row. Choose Edit, Select All (Ctrl+A).
1. Click the Suspend button to toggle their status (i.e. to enable/disable them).

Notice that data and tags are stored in the Note record, which has one or more Flashcards generated for it. The flashcards each have their own scheduling information and can be suspended independently of each other. (They can even be placed in separate decks, but this is not recommended.)
