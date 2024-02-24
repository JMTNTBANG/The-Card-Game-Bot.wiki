# UNO
## Commands
[] = Required Field

() = Optional Field
### Game Commands
- `/uno new_game (timer)`: Creates a new UNO Game Lobby
  - `timer`: Defaults to 600 Seconds, Defines how long the lobby will stay active before expiring
### Config Commands
- `/config uno_category [category_id]`: Defines what category UNO Games will be held in
  - `category_id`: The ID of the Category
- `/config uno_archive_category (enabled) [category_id]`: Defines what category UNO Games will be Archived in (if enabled)
  - `enabled`: Whether UNO Games should be Archived
  - `category_id`: If Enabled, The ID of the Category