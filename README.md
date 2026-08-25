# Obsidian Tools
I use Obsidian as the main tool for my personal worldbuilding project. 
As the world grew larger, the number of notes and relationships between them eventually became difficult to manage.

To solve this, I restructured the vault and added YAML metadata to my notes. 
This allowed me to turn the vault into a structured data set and start using Dataview and DataviewJS to build my own tools on top of it.

This repository contains two examples of the DataviewJS tools I created.

## Worldbuilding Entity Browser
The Entity Browser is designed to make relationships between worldbuilding entities easier to navigate.

Locations, NPCs, events, organizations, quests and other entities contain a `parent_location` field in their YAML metadata. The script uses these relationships to build a hierarchy of entities and recursively follow their parent locations.

For example, an NPC can belong to a building, the building can belong to a district, the district can belong to a city, and so on until the hierarchy eventually reaches the top-level `Universe`.

This allows me to open any location and immediately see the entities that belong to it, including entities nested several levels below it.

The browser also includes filtering, searching and different sorting options depending on the entity type.

## Shop Inventory
The second script is a tool I created for preparing shops for my D&D sessions.

It gives me a structured overview of the items a merchant can sell, including permanent inventory, special items and randomly generated inventory.

The tool can filter items by type and subtype, handle item rarity, generate random item pools, determine quantities and display prices. Random inventory can also be rerolled and the generated state is stored for the individual shop.

The goal is simply to make preparing and running shops faster and easier during a game.

## Technologies
- Obsidian
- Dataview
- DataviewJS
- JavaScript
- YAML

## Project status
These are personal tools created to support my own worldbuilding workflow.

They are not intended as standalone applications. They are examples of how I use JavaScript and DataviewJS to extend Obsidian and build custom functionality around my own data structures.
