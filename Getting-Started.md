# Getting started on language learning with Anki

## Install Anki

## Get a deck with some data

To really experience Anki and FlashGrid, it's best to start by downloading a high-quality shared deck that includes both images and audio. Or, you can [[create your own|Getting Started]]

Check and see whether there is already a shared deck for the language you want to learn:


TIP: Whichever method you use, make sure your card's back doesn't include info from the front, since that would give away the answer. Since quite a few decks do include the front as the first part of the back, FlashGrid attempts to not display any data found on the card back, up to and including the first `<HR>` tag (horizontal rule). If no `<HR>` is found, the whole card back will be displayed.

### (a) Getting started with someone else's shared deck

This has the lowest learning curve because the images, audio, and card designs have already been done. However, there is wide variation in the quality and complexity of decks that people have shared. 

<https://ankiweb.net/shared/decks/images> is a search that shows all shared decks that include images; note the counts in the Audio and Images columns. You can also sort by star rating. Here are a few that work well:

* [[Japanese Core 2000 Step 01|https://ankiweb.net/shared/decks/Japanese%20Core]]

  TIP: this deck's font size is set very large (40 pt); try tweaking its card backs to use 18 pt instead: Tools, Manage Note Types, Cards, Back (bottom-left area).

* The [[ASL Browser|https://ankiweb.net/shared/decks/ASL]] deck is good if you disable the "Reverse" card. The Front of each card is a video clip.)

* The [[Indonesian vocabulary - over 500 multi-sided cards|https://ankiweb.net/shared/decks/Indonesian%20Vocab]] deck is one person's informal study deck, but it has been tweaked to display well in FlashGrid and it has both audio and images.

### (b) Getting started with an empty deck

Creating your own records/flashcards from scratch is the best way to really learn how Anki works. See the [[Anki Overview]] page for a quick reference, and the [[Anki manual|http://ankisrs.net/docs/manual.html]] for a full reference on how to do the following:

1. Use the "Create Deck" button to create and name a new deck

  [[images/createDeck.png]]

1. Learn what Note Types are available. You can do this in either of two ways: 

  (a) Go to Browse view and click the Add button. In the Type dropdown, choose promising types until you find one that has the kinds of fields and cards that you want. (When you click Choose, the new empty record will display two or more fields to be filled out, and you can click the "Cards..." button to see what the flashcards might look like.)

  (b) Go to Tools, Manage Note Types and use the "Fields..." and "Cards..." buttons to see the existing designs.

  [[images/noteTypes.png]]

1. Clone a Note Type. Usually, you shouldn't use the same Note Type across multiple decks, so you'll typically want to create a new one for your own deck before creating any cards. Under Tools, Manage Note Types, you can choose to clone an existing Note Type (usually Basic) and then rename the new note type. This cloning will enable you to tweak the settings used by one deck's records without affecting other decks. 

  NOTE: If you intend to use someone else deck design (its Note Types) as a starting point, you'll need to first temporarily import their deck (from an APKG file). This will make that deck's Note Types available to you. (You can then delete the imported deck if you like.)

1. Create a new record (Browse, Add), selecting the Note Type mentioned in the previous step. Enter data and associated media filenames into the new record. If you are [[creating multimedia flashcards|Creating-multimedia-flashcards]], make sure that there are matching media files in your `%userprofile%\Documents\Anki\User 1\collection.media` folder.

1. Repeat the record-creation steps at least three more times, so that you can fill a 2x2 grid.

### (c) Getting started by cloning someone else's exported deck

This is a way of jump-starting your own deck by cloning the other deck's Note Types (see above) and also [[Getting-started-by-cloning-an-existing-deck]]. This is mainly useful when receiving a generic deck that already includes some images, and meanings in a common language such as English.

### (d) Getting started by pulling external data into Anki

You can use [FlashGrab](https://ankiweb.net/shared/info/915685712) to pull your data from an XML file (such as a LIFT file). This allows you to do all of your data editing outside of Anki (e.g. in WeSay or FLEx) and periodically one-way-sync the data. It's best to set this up after you are comfortable with how Anki works and how a deck's data is set up.

WARNING: For a given deck, you can *either* do *all* your editing in Anki or *none* of it there. FlashGrab will silently overwrite any edits you do make to that deck in Anki.

If this will be a one-time import, try using [[Anki's data importer|http://ankisrs.net/docs/manual.html#importing]] instead.

If you intend to keep editing the source data, and the data is in an XML file (such as a LIFT file, for lexicons from WeSay or FLEx), consider setting up a one-way sync using [[FlashGrab|https://github.com/sillsdev/flashgrab/wiki]].

## Drill a bit with plain Anki and no FlashGrid

Now that you have some data, it's time to see how Anki works out of the box. Launch Anki, click on the name of the deck, then click "Study Now". You may want to first use the settings dropdown to specify things such as the number of new cards per day.

## Install FlashGrid

As with any Anki addon, all you need to do is tell Anki the addon's ID number, and then restart Anki once it has finished downloading and installing it.

The ID number for FlashGrid: 1696860493 

https://ankiweb.net/shared/info/1696860493

## Drill in Anki with FlashGrid on

With FlashGrid installed, start studying in the usual way: launch Anki, click on the name of the deck, then click "Study Now". FlashGrid can be toggled off and on while Anki is running, but it will always be turned on after restarting Anki.

For a given flashcard, Anki itself will display the front of the flashcard and play any audio it might have. At that point, the FlashGrid addon pops up its own window and displays the card **front** again (without replaying the audio) on the left side. On the right side it displays a 2x2 (or 3x3) grid of card **backs**. Click on the one that corresponds to the card front in question and the window will close, and the main window will advance as if you had clicked Anki's Show Answer button.

To ignore the grid for a given card, press Esc or click the X button. You can then manually press Show Answer as usual. To disable FlashGrids, or to toggle the grid size, use the options in the Tools menu. These settings will last until (a) you toggle them back or, (b) you restart Anki.

[[images/menuItems.png]]