[[Issue Tracker|https://github.com/sillsdev/flashgrid/issues]] | [[Getting Started]]

FlashGrid is an addon (a.k.a extension, plugin) for the popular flashcard program Anki. It adds the ability to drill by selecting from a grid (similar to the grids used in Rosetta Stone or Vocabulary Manager).

TIP: If you've not used Anki before, please [[get comfortable with it first:Getting Started]] so you'll understand what Anki does and what the addon does--especially if you encounter any issues.

## Getting Started with a Shared Deck

To really experience FlashGrid, it's best to start by downloading a high-quality shared deck that includes both images and audio. Or, you can [[create your own|Getting Started]]

Recommended decks:
* [[Japanese Core 2000 Step 01 Listening Sentence Vocab + Images|https://ankiweb.net/shared/info/4271439873]]

  TIP: this deck's font size is set very large (40 pt); try tweaking its card backs to use 18 pt instead: Tools, Manage Note Types, Cards, Back (bottom-left area).

* https://ankiweb.net/shared/decks/images is a search that shows all shared decks that include images; note the counts in the Audio and Images columns. You can also sort by star rating.

For a given flashcard, Anki itself will display the front of the flashcard and play any audio it might have. The FlashGrid addon then pops up its own window and displays the card **front** again (without replaying the audio) on the left side. On the right side it displays a grid (2x2 or 3x3) of card **backs**. Click on the one that corresponds to the card front and the window will close, and the main window will advance to the next card.

To ignore the grid for a given card, press Esc (or the X button). To disable FlashGrids, or to toggle the grid size, use the options in the Tools menu. These settings will last until (a) you toggle them back or, (b) you restart Anki.

[[images/menuItems.png]]

TIP: make sure your card's back doesn't include give-away info from the front. Since quite a few decks do include the front in the back, FlashGrid attempts to not display any data found on the card back up to and including the first `<HR>` tag (horizontal rule). If no `<HR>` is found, the whole card back will be displayed.

Download:

* Anki: http://ankisrs.net/#download
(Choose a desktop version for Windows, Mac, or Linux. So far, FlashGrid has only been tested on Windows.)

* FlashGrid: 1696860493 (https://ankiweb.net/shared/info/1696860493)


For known issues, see:
  https://github.com/sillsdev/flashgrid/issues
