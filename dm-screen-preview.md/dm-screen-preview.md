# DM Screen for Obsidian
A custom Obsidian plugin that brings campaign notes, interactive maps, character stat blocks, and game tools into a single workspace for running tabletop RPG sessions.

## Why I Built It
While running Dungeons & Dragons, I frequently needed to switch between notes, rules, maps, and separate tools. I started building DM Screen to reduce these interruptions and keep relevant information accessible during play.

The project has grown through iterative development, with features shaped by my own campaign preparation and feedback from testing.
## Main Features
- **Campaign workspace:** editable journals, automatic saving, searchable vault notes, and customizable navigation.
- **World context:** location-based lists of NPCs, buildings, and other entities, using YAML metadata with configurable filters and labels.
- **Scenes and campaign notes:** reusable scene content and campaign-specific annotations without creating additional Markdown files.
- **Interactive maps:** regional travel routes, distance calculations, party movement, and interchangeable map images.
- **Battle maps:** configurable grids, object layers, a token library, health bars, room notes, fog of war, and measurement templates.
- **Player view:** a separate map window with synchronized content and controls for keeping DM information private.
- **Character stat blocks:** readable creature cards, editable sheets, and links to supporting notes.
- **Game tools:** initiative tracking, chase management, shop inventories, and reference tables.
- **Custom calendars and weather:** configurable calendar systems, climate maps, seasonal profiles, and deterministic weather generation.

## Technical Highlights
- Built with **TypeScript**, the **Obsidian API**, HTML, CSS, and SVG.
- Map geometry is independent of viewport zoom.
- Weather calculations combine climate profiles, seasonal transitions, elevation, and simplified atmospheric transport.
- Archived weather preserves previously played conditions when climate settings change.
- Automated tests cover calculations, data compatibility, and UI interactions.
- A recent development build passed **350 automated tests**, supplemented by isolated browser checks.

## Development Approach
I define the workflows, feature requirements, and visual direction, then evaluate the results through iterative testing.

Development is AI-assisted, including implementation support, debugging, and test creation.

## Project Status
**In active development.**

This page is a portfolio preview. The source code and installation package are not currently public. A public release may be considered in the future.

The current interface is primarily in Czech.

## Screenshots

<img width="1674" height="1030" alt="Battle map" src="https://github.com/user-attachments/assets/d3c883d9-dd79-4c53-a2c7-aa76d60c7f64" />
<img width="1662" height="1022" alt="Reg map" src="https://github.com/user-attachments/assets/ea69b072-fbaa-452b-bd46-2ac198b9fb2b" />
<img width="1754" height="1026" alt="Weather map" src="https://github.com/user-attachments/assets/535e0526-086d-46f5-8d64-42d7b8f0381c" />
<img width="1648" height="1019" alt="Sheet" src="https://github.com/user-attachments/assets/0ed5b18e-34a1-4d80-ac57-e542741dbc8e" />
<img width="1661" height="1023" alt="Main window" src="https://github.com/user-attachments/assets/e854d3a3-527b-40a8-83e9-1266cef9942e" />
