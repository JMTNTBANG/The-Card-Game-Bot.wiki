# In-Game Commands
P = Private Thread Command
G = Game Chat Command
## Play A Normal Card (P)
  - Type the first letter of the color and the number to play the card
  - Examples
    - Red 7: `r7`
    - Blue 3: `b3`
## Play a Special Card (Ex Skip, Reverse, etc) (P)
  - Type in the Full Name of the color, followed by the type of card
  - Examples
    - Yellow Reverse: `yellowreverse`
    - Green Draw 2: `greendraw`
    - Red Skip: `redskip`
## Play a Wild Card (P)
  - Type in `wild` followed by the color you would like to choose
  - For a Wild Draw 4, simply put `wilddraw`
  - Examples
    - Wild Card Blue: `wild blue`
    - Wild Draw 4 Green: `wilddraw green`
## Draw a Card (P)
  - If you have no playable cards you can draw a card by simply typing `draw`
## Saying UNO (G)
  - When you are down to one card, you must type `UNO` in the Main Game Chat before someone else does to avoid drawing 2 cards
# App Commands
[] = Required Field

() = Optional Field
## Game Commands
- `/uno new_game (timer)`: Creates a new UNO Game Lobby
  - `timer`: Defaults to 600 Seconds, Defines how long the lobby will stay active before expiring
## Config Commands
- `/config uno_category [category_id]`: Defines what category UNO Games will be held in
  - `category_id`: The ID of the Category
- `/config uno_archive_category [enabled] (category_id)`: Defines what category UNO Games will be Archived in (if enabled)
  - `enabled`: Whether UNO Games should be Archived
  - `category_id`: If Enabled, The ID of the Category