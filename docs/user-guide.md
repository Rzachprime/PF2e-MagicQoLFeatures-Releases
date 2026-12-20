# PF2e Magic QoL Features: Illustrated User Guide

This guide covers **PF2e-MagicQoLFeatures v0.1.19**. In Foundry it appears as **PF2e Bulk Spell Preparation Import**. The module targets **Foundry VTT 14.371** and **PF2e 8.7.2**. You only need **PF2e Dailies** for the Animist features.

The pictures are screenshots from Foundry. Numbered callouts mark the controls described below.

## Install the module and choose your features

**GM or host:** In Foundry Setup, open **Add-on Modules → Install Module**. Paste this address into **Manifest URL** and click **Install**:

```text
https://github.com/Rzachprime/PF2e-MagicQoLFeatures-Releases/releases/latest/download/module.json
```

In your world, enable **PF2e Bulk Spell Preparation Import** in **Module Management**. Players do not install separate copies.

**Each player:** Open the **Game Settings** sidebar (gear icon), click **Game Settings**, and select **PF2e Bulk Spell Preparation Import**. All feature checkboxes start unchecked. **① Enable all features** turns on all available features for your account. Or **② check only the features you want**. Turning off the master checkbox restores your individual choices. Click **Save Changes** and reload if prompted.

![Foundry Game Settings: all module checkboxes off](images/game-settings.png)

## Add spells to a prepared spellcasting entry

Turn on **Bulk spell import shortcut**. In **Spellcasting → Known Spells**, click **Spell Preparation** on the casting entry. Click **Browse Spells in Bulk**, or use the magnifying-glass button beside a rank in that window. Opening the Compendium Browser on its own does not start a bulk import.

![Foundry Spell Preparation window with the bulk button, rank magnifiers, and chevrons](images/spell-preparation.png)

![Foundry Compendium Browser with the bulk import toolbar and row checkboxes](images/bulk-import.png)

1. Check **Add to** at the top. It shows the character and spellcasting entry that will receive the spells.

2. Use the native Compendium Browser filters to narrow the list. The bulk button starts with the entry’s tradition and 1st rank selected when available. You can change those filters.

3. Use the **row checkboxes**, then click **Add Checked** to import your selections. Checked spells stay selected when you change filters in the same browse session. **Clear** unchecks them. To import the whole filtered list instead, click **Add All Matching**. It includes matching spells below the visible rows.

4. Review the character, entry, and count in the confirmation dialog. Confirm to add the spells to the **Preparation** list.

**What changes:** The module adds spells, not prepared slots. It does not fill, expend, or refill slots. Focus spells and rituals are excluded. Spells already imported from the same compendium entry into this casting entry are skipped. The same spell can still be added to another casting entry.

## Browse for a spontaneous spellcasting entry

Turn on **Spontaneous spell browser shortcut**. Under **Spellcasting → Known Spells**, click **① Browse Spells** on the spontaneous spellcasting entry. The Compendium Browser preselects **② that entry’s tradition**. Rank and category start unfiltered.

![Foundry Arcane Spontaneous Spells entry showing its Browse Spells button](images/spontaneous-browse-button.png)

![Foundry Spells browser showing the Arcane tradition preselected for an Arcane repertoire](images/spontaneous-tradition-filter.png)

This button is for browsing only. It does not add spells to the repertoire. PF2e Dailies already supplies the Animist’s **Apparition Attunement** spells, so that entry does not get this shortcut.

## Collapse a spell list without changing it

![Foundry character sheet showing the eye buttons on the Vessel Spells and Focus Spells headers](images/spellcasting-visibility.png)

- **Preparation window rank collapse:** In the **Spell Preparation** window shown above, click the chevron beside **Cantrips** or a spell rank to collapse or expand that list. Searching temporarily reveals matching groups; clearing the search restores your collapsed sections.

- **② Spellcasting entry visibility:** On the character sheet, click the eye icon in the red spellcasting entry header to hide or show the whole entry’s contents. The header stays visible.

- **③ Spell rank and group visibility:** Click the eye icon beside **Cantrips**, a spell rank, or **Focus Spells** to hide or show just that group’s rows. The group header and slot count stay visible. Expanding a whole entry preserves the collapse choices for its individual groups.

These are display controls. They do not remove spells or change spell slots. The character sheet’s eye settings are remembered per character in the current browser tab.

## Switch an Animist’s primary apparition

Enable **PF2e Dailies** in the world and turn on **Animist apparition exchange** for your account. On the character sheet, go to **Spellcasting → Known Spells → Vessel Spells**. Click the swap icon (two arrows) next to the vessel spell for an inactive attuned apparition.

![Foundry Exchange Vessel dialog showing New primary, Method, Exchange, and Cancel](images/animist-exchange.png)

1. The **Exchange Vessel** dialog shows **Current Primary** if you have one primary apparition. If you have more than one, use **Replace primary** to pick which one changes. In the **① New primary** dropdown, verify the replacement. The apparition you clicked is preselected.

2. In the **② Method** dropdown, choose **Refocus (10 minutes)** or **Circle of Spirits (1 action)**. Circle of Spirits appears and is selected by default only if your character has the feat.

3. Click **③ Exchange** to switch the primary apparition, or **Cancel** to leave it unchanged. After a successful switch, the chat message names the old and new apparitions, their vessel spells, and the method.

The module does not spend an action, advance time, restore Focus Points, or run daily preparations. With **Supreme Incarnation**, the **Avatar** row links to the current primary apparition’s form or forms. These links do not apply a battle form.

## Troubleshooting

- **No checkboxes or import buttons?** Verify the module is enabled for the world and **Bulk spell import shortcut** is enabled for your account. Open the browser from the **Preparation** window, not from the sidebar.

- **The Add to label shows the wrong entry?** If you opened the browser from two Preparation windows while the first was still loading, close both Preparation windows and the Compendium Browser. Reopen just the entry you want, open the browser from there, and check **Add to** before confirming.

- **No Animist exchange popup?** Check that PF2e Dailies is active, your **Animist apparition exchange** checkbox is enabled, and you clicked the swap icon next to an inactive attuned apparition’s vessel spell.

- **The module is installed but none of the features appear?** Check the Foundry and PF2e versions. v0.1.19 runs on Foundry generation 14 with PF2e 8.7.2 and is packaged for Foundry 14.371 or later in that generation. It does not enable its runtime features on other PF2e versions.

[Release downloads](https://github.com/Rzachprime/PF2e-MagicQoLFeatures-Releases/releases) · [Known behavior](../README.md#known-behavior)
