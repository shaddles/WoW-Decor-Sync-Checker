# WoW Decor Sync Checker

A lightweight, standalone comparison tool for World of Warcraft housing decor collections.

<img width="3840" height="1822" alt="image" src="https://github.com/user-attachments/assets/e5ca468c-270c-476a-b067-77e3131c5db0" />

## About

WoW Decor Sync Checker helps players identify discrepancies between their in-game housing decor collection and the collection displayed on Data for Azeroth.

Due to a Blizzard API issue, some owned decor may not appear on Data for Azeroth until it has been placed in a player's house at least once.

Instead of manually searching through thousands of decor items, WoW Decor Sync Checker compares your collection exports and automatically identifies discrepancies.

## Why I WoW Decor Sync Checker

As an active World of Warcraft decor collector, I kept encountering discrepancies between my in-game housing collection and Data for Azeroth. Manually identifying which decor items were missing became increasingly frustrating and time-consuming as my collection grew.

I created WoW Decor Sync Checker with the assistance of ChatGPT to automate this process and eliminate the unnecessary time spent manually comparing collections. The tool was developed around my own requirements and tested using my personal decor collection.

Rather than keeping the solution to myself, I decided to make it publicly available in hopes of helping other decor collectors experiencing the same issue.

## Features

- Drag-and-drop file importing.
- Automatic comparison of DumpDecor Lua and Data for Azeroth CSV files.
- Accurate matching based on unique decor IDs rather than item names.
- Separate categories for placeable and redeemable decor.
- Interactive checklists with completion tracking.
- Search and filtering.
- Individual copy buttons for easy in-game searching.
- Option to copy all remaining decor names.
- Export comparison results as a CSV file.
- Automatic support for newly added decor without requiring tool updates, provided export formats remain compatible.
- No installation required.

## Requirements

- World of Warcraft Retail.
- [DumpDecor](https://www.curseforge.com/wow/addons/dump-decor) addon.
- [Data for Azeroth](https://www.dataforazeroth.com/) collection export.
- A modern web browser, such as Chrome or Edge.

## How to Use

### Step 1: Export Your In-Game Collection

1. Install the DumpDecor addon for World of Warcraft.
2. Refresh your decor collection using the addon.
3. Log out or reload your UI to save the addon data.
4. Locate your `DumpDecor.lua` file in:

   `_retail_\WTF\Account\<YourAccount>\SavedVariables\`

### Step 2: Export Your Data for Azeroth Collection

1. Visit [Data for Azeroth](https://www.dataforazeroth.com/).
2. Search for your character and open their profile.
3. Click the **Decor** tab.
4. Make sure both **Collected** and **Not Collected** filters are selected.
5. Clear any additional filters that may exclude decor items.
6. Click the **CSV download option** to export your collection.

> **Note:** WoW Decor Sync Checker can only compare items included in your CSV export. Additional filters may result in incomplete comparison results.

### Step 3: Compare Your Collections

1. Download and open the WoW Decor Sync Checker HTML file in your web browser.
2. Drag and drop your `DumpDecor.lua` file and Data for Azeroth CSV file into the tool.
3. The comparison will run automatically.
4. Review your results.
5. Use the provided checklists and copy buttons to locate, place, or redeem your missing decor.

## Understanding Your Results

| Category | Description |
|---|---|
| Place | Decor you own that Data for Azeroth lists as uncollected. |
| Redeem | Decor marked as redeemable in DumpDecor that may need to be claimed before placing. |
| Verify | Decor that requires additional in-game verification. |
| Not in Lua | Decor listed as uncollected on Data for Azeroth without a matching owned record in DumpDecor. |

Checklist progress resets when you close the page or run a new comparison. You can export your checklist as a CSV file if you wish to retain a record of your progress.

## Updating Data for Azeroth

If owned decor is missing from Data for Azeroth:

1. Place the missing decor in your house.
2. Pick it back up if desired.
3. Completely exit World of Warcraft rather than simply logging out or reloading your UI.
4. Refresh your character on Data for Azeroth.
5. Download a fresh CSV and run another comparison if necessary.

If your collection still does not update, try logging into an alternate character, fully exiting the game, and refreshing that character on Data for Azeroth.

Some characters may be affected by Blizzard's collection API issues. During my personal testing, updating an alternate character successfully resolved my collection discrepancies.

More information about this issue can be found in the [Data for Azeroth issue tracker](https://github.com/shoogen/dataforazeroth.com/issues/133).

## Privacy and Security

WoW Decor Sync Checker was designed with privacy and transparency in mind.

- All file processing takes place locally in your browser.
- No collection data is uploaded to a server.
- No tracking or analytics are included.
- No personal information is transmitted.
- No account credentials or API keys are required.
- Lua files are parsed as data, not executed.
- Your original files are never modified.
- The downloaded tool can be used entirely offline.
- No external libraries or dependencies are required.

The complete source code is publicly available for anyone to inspect and verify.

## Future Compatibility

WoW Decor Sync Checker does not maintain a hardcoded decor database. Instead, it reads decor IDs and collection information directly from your imported files.

This means that newly released decor, patches, and expansions should be supported automatically, provided the export formats remain compatible.

Updates to WoW Decor Sync Checker may be necessary if DumpDecor or Data for Azeroth changes its export structure, or if Blizzard changes how decor ownership is recorded.

For the most accurate results, generate both exports around the same time.

## Feedback and Bug Reports

If you encounter a bug, experience compatibility issues, or have a feature suggestion, please open an issue in this GitHub repository.

When reporting an issue, please avoid publicly uploading SavedVariables files containing personal account information.

Community feedback, suggestions, and contributions are welcome.

## Project Maintenance and Support

WoW Decor Sync Checker was created as a personal project and is being shared freely to help the World of Warcraft housing community.

Development and maintenance are provided on a best-effort basis. Although I may attempt to address reported issues or compatibility changes, there is no guarantee that bugs will be fixed, new features will be added, or future updates will be released.

Changes to World of Warcraft, Blizzard's API, DumpDecor, or Data for Azeroth may affect the functionality of this tool.

Since the project is open source under the MIT License, community members are welcome to contribute improvements, submit fixes, or maintain their own versions if necessary.

## License

WoW Decor Sync Checker is released under the MIT License.

You are free to use, modify, and redistribute the tool in accordance with the license.

## Disclaimer

WoW Decor Sync Checker was developed with AI assistance and has been tested through personal use. While efforts have been made to ensure it functions correctly, bugs, inaccuracies, or compatibility issues may still occur.

The tool is provided as-is, without guarantees of accuracy, continued compatibility, or ongoing support.

The source code is publicly available for anyone to inspect, verify, or improve.

WoW Decor Sync Checker is an unofficial community-created utility and is not affiliated with or endorsed by Blizzard Entertainment, Data for Azeroth, or the developers of DumpDecor.

---

**Created by a WoW decor collector, for WoW decor collectors.**
