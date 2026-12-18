# SourceMod Rules Plugin

A small SourceMod plugin for Team Fortress 2 that shows your server's rules in an in-game menu when a player types `!rules` or `/rules` in chat.

- Rules are read from a plain text file, so you can change them without recompiling and can be seen with cl_disablehtmlmotd enabled.
- Any rule can have a longer explanation. Rules that have one get an **"Explain rule N"** button in the menu.
- Long text is word-wrapped automatically (TF2's menus don't wrap on their own, so long lines would otherwise run off the screen).
- Long rule lists and long explanations are split into pages with Next / Previous buttons.
- Admins can reload the rules live with `sm_reloadrules`.

---

## Requirements

- A Team Fortress 2 dedicated server
- [MetaMod:Source](https://www.sourcemm.net/downloads.php?branch=stable) and [SourceMod](https://www.sourcemod.net/downloads.php?branch=stable) installed (1.11 or newer recommended)

---

## Installation

1. **Download** this repository (green **Code** button → **Download ZIP**) and extract it, or go to the releases tab and download the source code zip.

2. **Copy the files** onto your server. The repo's `tf/` folder matches your server's `tf/` folder, so you can drag it straight over. If you'd rather copy file by file:

   | File in this repo | Copy it to |
   |---|---|
   | `tf/addons/sourcemod/plugins/rules.smx` | `tf/addons/sourcemod/plugins/` |
   | `tf/addons/sourcemod/configs/rules/rules.txt` | `tf/addons/sourcemod/configs/rules/` |
   | `tf/addons/sourcemod/scripting/rules.sp` | `tf/addons/sourcemod/scripting/` *(optional, source code only)* |

3. **Add your rules** to `tf/addons/sourcemod/configs/rules/rules.txt` (see [Writing your rules](#writing-your-rules) below).

   > The `rules.txt` included in this repo contains only comments, so out of the box the menu will say *"The server admin has not configured any rules yet."* until you add some.

4. **Load the plugin**, either by restarting the server / changing the map, or from the server console:

   ```
   sm plugins load rules
   ```

5. **Check it's running:**

   ```
   sm plugins list
   ```

   You should see `Rules (1.0.0) by Senni` in the list. Join the server and type `!rules` to test.

> If `rules.txt` is missing when the plugin loads, the plugin creates one for you with four example rules.

---

## Writing your rules

Rules live in:

```
tf/addons/sourcemod/configs/rules/rules.txt
```

**Format:** one rule per line. Optionally, add a `|` followed by a longer explanation.

```
Rule text | Longer explanation (optional)
```

- Lines that are blank, or that start with `//` or `;`, are ignored, so you can use them for comments.
- Rules with an explanation get an **"Explain rule N"** button. Rules without one are just shown in the list.
- Inside an explanation, write `\n` to start a new paragraph.
- Long text is wrapped for you, so keep each rule on a single line in the file.
- Don't use the `|` character inside the rule text itself, because the first `|` on a line always starts the explanation.

### Example

```
// My server's rules
1. Be respectful to players and staff. | Disrespectful or derogatory behavior is not tolerated.\nThis includes voice chat, text chat, and sprays.
2. No cheating or exploiting bugs. | Cheating results in a ban, and most cases are not appealable.
3. Don't spam chat, mic, or sprays.
4. Follow admin/moderator instructions.
```

In game, rules 1 and 2 get **Explain rule 1** and **Explain rule 2** buttons. Rules 3 and 4 have no button.

### About rule numbers

Numbering your rules is optional:

- If a rule **starts with a number** (e.g. `7. No mic spam`), that number is used on its button: **Explain rule 7**.
- If it **doesn't**, the button uses the rule's position in the file (the 3rd rule gets **Explain rule 3**).

Number them yourself if you want the numbers to show in the rule list, or leave them off if you'd rather keep the list clean.

### Limits

| | Limit |
|---|---|
| Number of rules | 256 |
| Length of one rule's text | about 190 characters |
| Length of one rule's explanation | about 1,000 characters |

### Applying changes

After editing `rules.txt`, either:

- run `sm_reloadrules` (in game as an admin, or in the server console), or
- change the map, since the file is re-read automatically on every map change.

---

## Commands

| Command | Who can use it | What it does |
|---|---|---|
| `!rules` / `/rules` (chat) or `sm_rules` (console) | Everyone | Opens the rules menu. `/rules` opens it without the command showing in chat. |
| `sm_reloadrules` | Admins with the **kick** flag (`c`) | Reloads `rules.txt` from disk and reports how many rules were loaded. |

---

## Settings (ConVar)

The first time the plugin loads, it creates this config file:

```
tf/cfg/sourcemod/rules_required.cfg
```

| ConVar | Default | Range | Description |
|---|---|---|---|
| `sm_rules_lines_per_page` | `4` | `1`–`5` | How many rules are shown on each page of the rules menu. |

Edit the value in that file and change the map, or set it from the server console, e.g. `sm_rules_lines_per_page 3`.

If your rules are long and the menu gets cut off at the bottom of the screen, lower this number.

---

## Using it in game

1. Type `!rules` in chat.
2. The menu shows the rules for the current page. Press the matching number key to:
   - **Explain rule N** → open that rule's full explanation
   - **Next Page >> / << Previous Page** → move between pages of rules
3. In an explanation, long text is split into parts. Use **Next >> / << Previous** to read on, and **Back to rules** to return to the list.
4. The menu closes on its own after 60 seconds, or press the Exit key.

---

## Compiling from source (optional)

You only need this if you change `rules.sp`. A compiled `rules.smx` is already included.

1. Put `rules.sp` in `tf/addons/sourcemod/scripting/`.
2. Compile it with SourceMod's compiler:
   - **Linux:** `cd tf/addons/sourcemod/scripting && ./spcomp rules.sp -o ../plugins/rules.smx`
   - **Windows:** drag `rules.sp` onto `spcomp.exe`, then move the resulting `rules.smx` into `plugins/`.
   - Or paste the code into the [SourceMod web compiler](https://www.sourcemod.net/compiler.php).
3. Reload with `sm plugins reload rules`.

### Display tweaks in the source

If text still runs off the screen or gets cut off on your players' resolutions, you can adjust these values at the top of `rules.sp` and recompile:

| Define | Default | Meaning |
|---|---|---|
| `WRAP_WIDTH` | `56` | Characters per line before wrapping. Lower it if lines run off the side of the screen. |
| `DETAIL_LINES_PER_PAGE` | `7` | Explanation lines per page. Lower it if explanations get cut off at the bottom. |

---

## Troubleshooting

**The menu says "The server admin has not configured any rules yet."**
`rules.txt` has no rules in it, or every line is a comment. Add at least one rule that doesn't start with `//` or `;`, then run `sm_reloadrules`.

**`!rules` does nothing.**
Check `sm plugins list` to confirm the plugin is loaded. If it isn't there, make sure `rules.smx` is in `addons/sourcemod/plugins/` (not in `disabled/` or `scripting/`), then run `sm plugins load rules`. Also check `addons/sourcemod/logs/` for errors.

**My edits to rules.txt aren't showing.**
Run `sm_reloadrules` or change the map.

**My explanation is cut off partway through.**
It is probably over the ~1,000 character limit. Shorten it.

**`sm_reloadrules` says I don't have access.**
Your admin account needs the kick flag (`c`) in `admins_simple.ini` or `admins.cfg`.

---

## License

GNU General Public License v3.0. See [LICENSE](LICENSE).
