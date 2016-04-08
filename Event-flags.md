In Story of Seasons game, an event flag is a number that is used to store miscellaneous data in the game, mostly event condition, etc. Most flag name in the editor are quite descriptive, however some are not. I intend to make a full documentation for every flag, however, I probably don't have time to do so. Btw, here are some flags that might interest you:

# Difficulty 
* 600 - EASY_MODE: Indicate whether you are playing Seedling Mode or not (1 = Seedling, 0 = Original). It was implemented in General Editor for convenience.

# Trade flags
* 185 - EV_STORY_NEW_TRADE_ALPS_FLAG, 428 - TRADE_COUNTRY_ENCOUNTER_ALPS, 453 - TRADE_OPEN_FLAG_ALPS: Set all to 1 to fully unlock Cabin Country.
* 186 - EV_STORY_NEW_TRADE_JAPAN_FLAG, 429 - TRADE_COUNTRY_ENCOUNTER_JAPAN, 454 - TRADE_OPEN_FLAG_JAPAN: Set all to 1 to fully unlock Sakura Country.
* 187 - EV_STORY_NEW_TRADE_AMERICA_FLAG, 430 - TRADE_COUNTRY_ENCOUNTER_AMERICA, 455 - TRADE_OPEN_FLAG_AMERICA: Set all to 1 to fully unlock Wheat Country.
* 188 - EV_STORY_NEW_TRADE_EUROPE_FLAG, 431 - TRADE_COUNTRY_ENCOUNTER_EUROPE, 456 - TRADE_OPEN_FLAG_EUROPE: Set all to 1 to fully unlock Rose Country .
* 189 - EV_STORY_NEW_TRADE_SOUTHERN_COUNTRY_FLAG, 432 - TRADE_COUNTRY_ENCOUNTER_SOUTHERN_COUNTRY, 457 - TRADE_OPEN_FLAG_SOUTHERN_COUNTRY: Set all to 1 to fully unlock Tropical Country.
* 190 - EV_STORY_NEW_TRADE_ANTARCTIC_FLAG, 433 - TRADE_COUNTRY_ENCOUNTER_ANTARCTIC, 458 - TRADE_OPEN_FLAG_ANTARCTIC: Set all to 1 to unlock Ice Country.

**All trade flags above were implemented in Vendor Editor. You don't need to edit them manually.**

# Other flags
* 597 - TODAY_EV_LOVE_FLAG: If this flag is equal to 1, you can't trigger another love event today.
* WILD_ANIMAL_RESERVE_...: If this flags is equal to 1, you will be gifted a wild animal if you enter the Trade Depot and the respective vendor is present.
* 421 - EYE_COLOR_GET_ODDEYE: Odd Eyed customization (1 = Unlocked, 0 = Locked)
* VICTORY_..._COUNT (400 - 411): Number of festival won in each category.
* 75 - GAME_CLEAR: Equal to 1 if the game is cleared at least once (which means New Game + is unlocked).
* 103 - OFFERING_COUNT: Number of gifts that is offered to Dessie.
* 555 - OFFERING_FLAG: Indicates whether or not the offering has been made today.
* BOOKSHELF_ and FirstCheck flags are only used for tutorial purpose.