# Sampugita_GroupNumeroSeis_Repositorio
A Repository provided by yours truly, meant to update you on the status of my project throughout the year-round project. Simple as that, really. If you need anything else, it is down here, as it gives the basic overview of the project itself, as the entire thing is built from the bottom up by someone who is working solo.

Computer Science 2 — Yearlong Programming Project

Grade n' Section — 8 - Sampaguita(Group 6)

Team Members - FRANCIS CURITSS HAWK C. SALES! (JUST ME!)

Date of Creation - 12/15/26

# 10 QUINT ESCAPE : +STYLE EDITION

## ABOUT THE GAME
The concept of the game is simple: you live in a regular old town in a regular old house. Until one day, you eat the president's pancakes. Out of sheer anger and malice, he sentences you to 10 quintillion dollars in debt, and you have to pay it all back from the ground up, starting from 1 dollar. But throughout the game, you encounter more deliberate ways to earn more money.

We are familiar with the incremental genre of games; it gets quite repetitive and boring after quite a bit of playing and just pressing the same button. But I would want to put my own spin on this same formulaic genre by adding RPG elements into the game itself to unlock certain areas to get to your goal of 10 quintillion dollars faster.

## MECHANICS
- Simple incremental systems that shape the main premise and one of the win conditions within the game, where each new mechanism is locked behind certain areas based on the level you have reached as well as the amount of dollars you have. The growth starts out slow but grows faster to reach your goal even faster. Not only that, the incremental currency that is gained may be used for different purposes.

- A Currency system gained from the said incremental system, in which you can upgrade certain statistics, which have a price scale as well as a hard limit depending on your level. These statistics are allowed to be dynamically changed throughout the playthrough depending on your needs or playstyle in the defined RPG system.

- Simple text-based RPG mechanics that are based on turns between certain enemies. The user has 2 stats within combat: HP and SP. HP is spent when an enemy attacks, whilst SP is spent when attacking. The user starts out with their opening move, giving them options within the turn-based combat scenario to flee, use an itinerary of items within their inventory for certain stat boosts, or attack the enemy.

## Record Management
Using application of the 4 operations of CRUD(Create, Read, Update, and Delete), you may create a save file in a menu that allows the creation of many. With one save file, you can load and play a save file, or read its statistics, with useful information that would give the player the needed context. With examples such as player statistics, currency, and more. It can also allow the user to update a singular save file through checkpoints throughout the dungeon and delete one with confirmation.

## Data Structure
Many variables are stored in the JSON File, (your save file). Each of them serves its own purpose: to track and save the player's progress. They do not try to track any personal information, but rather what happened during one session. The variables are stored as follows:

`currency` (integer): Stores the amount of money the player has in the run before they saved.

`slot_name` (string): Label shown for the save slot (defaulting to the name set at the start of the playthrough).

`hp` (integer): Amount of health the player has at the saved moment in the run.

`sp` (integer): Amount of stamina or skill points the player has at the saved moment in the run.

`level` (integer): Player's current progression level when saved.

`furthest_zone` (integer): Identifier or name of the farthest area the player has reached in the run.

`inventory` (array): Items the player currently holds (each entry storing an item ID and quantity).

`recently_equipped_item` (string): ID of the item most recently equipped by the player, or null if none.

`last_instance_save` (string): Identifier for the last checkpoint or save point used to reload the run.

## APPLICATION OF PYTHON'S FEATURES
Of course, it is impossible to code a game without any of the programming essentials! Using the list of keywords in Python's library and the lessons taught throughout the quarter. Many things can be utilized, such as:

- Loops and Conditionals can be utilized for combat loops, input validation, incremental gameplay, decisional inputs, and more.

- Functions, Parameters, and Arguments have their own purposes, as Functions can not only be used for sorting certain core features for organization, but they can also serve as capsules for retrieving certain features.

- Lists and Arrays are for storing groups of data that can be organized into certain categories based on functional use.

- Libraries used are: `json`, `random`, and `time`. However, this is subject to change.

## INSPIRATION AND REFERENCES
- Earthbound(Ape Inc., 1994) - For the turn-based RPG part of the game.
- Cookie Clicker(Julien Thiennot and SashNet, 2013) - For the incremental part of the game.
- Sampuguita Group 2 Repository - For formatting.




