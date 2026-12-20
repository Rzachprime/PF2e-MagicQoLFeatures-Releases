# PF2e-MagicQoLFeatures downloads

Optional spellcasting tools for Pathfinder Second Edition in Foundry VTT: bulk spell import, spontaneous spell browsing, collapsible spell sections, and an improved Animist apparition exchange.

## User guide

[Read the illustrated user guide](docs/user-guide.md) for installation, feature settings, and step-by-step instructions with Foundry screenshots.

## Install

In Foundry Setup, open **Add-on Modules > Install Module** and paste this into **Manifest URL**:

https://github.com/Rzachprime/PF2e-MagicQoLFeatures-Releases/releases/latest/download/module.json

Then enable **PF2e Bulk Spell Preparation Import** in the world's **Manage Modules**. Every feature is off by default. Players can opt in individually or use **Enable all features** in **Configure Settings**.

Version 0.1.19 targets Foundry VTT 14.371 and PF2e 8.7.2. The Animist features also require PF2e Dailies, tested with 4.24.1.

This repository hosts release downloads only. For previous versions, see [Releases](https://github.com/Rzachprime/PF2e-MagicQoLFeatures-Releases/releases).

## Known behavior

Use bulk import with one prepared spellcasting entry at a time. If you open the spell browser from two Preparation windows before the first finishes loading, the earlier request can take over and change the **Add to** destination. Opening the browser does not import anything.

If the destination is wrong, close both Preparation windows and the Compendium Browser. Reopen just the Preparation window you want, click **Browse Spells in Bulk**, and check the **Add to** label before importing.
