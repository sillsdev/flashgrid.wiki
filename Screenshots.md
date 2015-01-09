FlashGrid is designed to work with any Anki deck, provided that it makes sense to select among card backs after looking a a card front. There can be great variation in flashcard design across decks, so FlashGrid uses the same code that Anki itself does for displaying the cards, with these caveats:

* It tries to shrink cards down to fit better into a grid, mainly by reducing image size. If you can reduce the font sizes used in your cards, that can help too.

* For some decks, the back of a card is "Front + horizontal line + Back" since you've already seen the front anyway. In FlashGrid, this would give everything away, so it tries to only display the actual back.

The Japanese deck shown below has several types of cards (I've color-coded them for clarity).

* Front shows English text and a picture; Back show Japanese text and plays audio.
[[images/indo1.png]]


* FlashGrid shows Front unmodified (on the left); Back is mixed randomly into a grid of Backs, its image size is reduced, and audio is suppressed until after you've selected the correct Back. (I have also manually tweaked the font size down to 18 pt.)


