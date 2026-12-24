# The contract between Iqra's chat and DeckCraft

For developers. The agent doesn't need this file to do its work.

**Source:** the user's description of Iqra at `main`, commit `f0d2047` (2026-12-23). Later the same day the bridge was changed and part 1 was run in Iqra itself (Iqra #241). The lock in the box that is corrected (Iqra #242) and attached pictures (Iqra #244) are described from Iqra's code at `b531e2a`. Statements marked **tested** were run against DeckCraft 0.20.0 (`e26adcac`) in Chromium, with a test copy of the bridge. Iqra runs DeckCraft from `e26adcac`.

# Part 1: works today

## Who does what

| Part | Responsibility | Must not |
|---|---|---|
| Model | Reads the snapshot, calls `foreslaa_paa_dias` | Reach `request` or `execute`, or be told that something is done before it is |
| Convex | Checks the call (`parseDeck`); stores conversations, proposals, decisions and versions | Change the presentation |
| Chat panel (Iqra's origin) | Shows a card with the text, takes the user's decision, sends it over the `MessagePort` | Call `window.deckcraft` |
| Bridge, `office.js` (DeckCraft's origin) | Finds the box again, checks the old text, writes, saves | Run a command outside its list |
| DeckCraft | Carries out commands | – |

```
Model ─tool call─> Convex ─proposal─> chat panel ─MessagePort─> bridge ─window.deckcraft─> DeckCraft
```

Iqra and DeckCraft have **different** origins; the bridge and DeckCraft share one. **Tested:** a page on another origin got no messages from DeckCraft and could not read `window.deckcraft`. A bridge on DeckCraft's origin worked.

## Pictures from the user

Up to three of the newest pictures in the conversation go to the model in a message of their own: `{"billeder":[{"billede":1,"navn":"slide.png","sendtMedSpoergsmaalet":true}]}`. When the model can't see pictures, the message only has the names and `bemaerk`. There is no tool that puts a picture into a presentation; the one for logos is only for documents and PDFs.

## The model's tool

`foreslaa_paa_dias` stays as it is, also in part 2.

```json
{
  "type": "object",
  "required": ["forslag"],
  "properties": {
    "forslag": {
      "type": "array", "minItems": 1, "maxItems": 40,
      "items": {
        "oneOf": [
          {
            "type": "object",
            "required": ["handling", "dias", "boks", "tekst"],
            "properties": {
              "handling": { "const": "ret_tekst" },
              "dias": { "type": "integer", "minimum": 1 },
              "boks": { "type": "string" },
              "tekst": { "type": "string", "minLength": 1, "maxLength": 4000 },
              "begrundelse": { "type": "string" }
            }
          },
          {
            "type": "object",
            "required": ["handling", "titel"],
            "properties": {
              "handling": { "const": "nyt_dias" },
              "efter": { "type": "integer", "minimum": 0 },
              "titel": { "type": "string", "minLength": 1 },
              "punkter": { "type": "array", "items": { "type": "string" } },
              "begrundelse": { "type": "string" }
            }
          }
        ]
      }
    }
  }
}
```

**Answer:** a text that the proposals are shown, or an error in Danish. One wrong proposal stops them all.

| When | Calls in DeckCraft |
|---|---|
| Read | `docInspect({})`, `slide.inspect {index}` per slide |
| Show | `slide.go {index}`, `edit.select {ids}` |
| Approve `ret_tekst` | `text.replace`, and more when lines are added or removed. See below |
| Approve `nyt_dias` | `slide.new {at, title, body, layout}`, sometimes `insert.textBox {text, rect}` |
| Save | `file.save` |

## Course of a proposal

1. The panel sends the message and a snapshot. The model proposes. Convex checks and stores.
2. The user approves or rejects the card. Nothing has happened in the presentation before that.
3. The bridge finds the box by id and old text, also when the slide has moved, and writes.
4. `file.save`: the decision and the new version are stored together.
5. The next message has a new snapshot. Only that shows the model what happened.

| Situation | What happens |
|---|---|
| The text has changed since | Nothing is written, and the card explains it |
| A call after `slide.new` fails | Today the slide stays, half made (proposal 2) |
| No answer within 30 s | The outcome is **unknown**. Read again before anything is repeated or stored as rejected |
| The connection is lost | The proposal stays waiting in Convex |
| Undo | No tool for the agent. The user undoes in DeckCraft or takes an earlier version in Filer |

## How a text is written

Built in Iqra on 23 December 2026 (`artifacts/craft-host/page/slideText.js`) and **tested** in the real bridge.

- The old and the new text are compared line by line and word by word. Each part that differs becomes one `text.replace`:
  `{"text":"12","with":"14","matchCase":true,"at":{"slide":1,"shape":262,"para":1,"start":21,"end":23}}`. `slide` and `para` count from 0; `start` and `end` are characters, not bytes. What is only added takes a neighbouring word along, since `text` must not be empty.
- A line that is added or removed: `text.edit`, `text.select`, `text.insert` or `text.delete`, `text.exit`. Not `text.replace`, which makes a line break inside the bullet.
- `text.replace` takes the slide itself, so the user is not moved. The others work on the slide in front. They are sent in one go together with the way back to the user's slide and cursor. DeckCraft runs calls that wait together before it looks at the keyboard, so no letter is lost.
- If the user writes in the very box that is corrected, the bridge locks DeckCraft, keeps the letters typed meanwhile and puts them in at the cursor (`hold` in `bridge.js`). If the text of the box is no longer the old one, nothing is written.
- The text is read again. If it isn't as approved, the whole box is written with `text.set {id, slide, text}`.

**Limits:** several changed places give several undo steps. A new line looks like the line above it, also when that ends in bold.

## Proposed changes to today's bridge

Three, each with a clear gain. The tool and the card stay the same.

### 1. Lock while the bridge writes

**Problem:** the bridge only locks DeckCraft when the user writes in the box that is corrected. For text and new slides that is enough, but part 2 has commands that need several calls. `inert` on the frame alone isn't enough either: four of four letters still reached the slide (**tested**).

**Change:** use the same lock around every command in part 2: set `inert` **and** move the focus out, for example to a visible "Agenten arbejder" field. Unlock in a `finally`, so the lock also opens after an error and a timeout.

**Gain (tested):** no letters got through.

### 2. Roll back when a later call fails

**Problem:** if `insert.textBox` fails after `slide.new`, a slide without its text is left.

**Change:** count the calls that succeeded and that can be undone, and run `edit.undo` as many times. DeckCraft doesn't show the depth of the list, so the bridge must count.

**Gain (tested):** after a failed second step the slide was as before.

### 3. Tie `nyt_dias` to a slide, not a number

**Problem:** `efter` is a number, and the order isn't checked. Iqra turns a missing `efter` into a number when the proposal is made, and counts the new slides before it in the same call, so several at the end keep their order (**tested in Iqra**). If slides were moved, or an earlier card was rejected, the new slide lands in the wrong place.

**Change:** store the id of the slide that `efter` meant (`id` in `document.inspect`) and find its number on approval. For a slide after another proposed slide, use the id that `slide.new` answered.

**Gain:** the slide lands where the card says. Ids stay the same after saving and reopening (**tested**).

# Part 2: the extension

None of this exists in Iqra today. It uses the same pattern as the four tools in WordCraft, so the chat can treat both apps alike.

## The four tools

| Tool | Input | Answer | Becomes in DeckCraft |
|---|---|---|---|
| `foreslaa_paa_dias` | As today | As today | As today, best with proposals 1 to 3 |
| `brug_vaerktoej` | `slide`, `objekt`, `find`, `afsnit`, `celle`, `trin` (1 to 10), `begrundelse` | A fixed text that proposals are shown, or an error in Danish | On display: a card, nothing in the presentation. On approval: go to the place, one `execute` per step, back again |
| `find_vaerktoejer` | `soeg` | Up to 12 of `vaerktoej`, `navn`, `findesUnder`, `indstillinger` | Nothing; searches the stored result of `commands()`, only approved commands |
| `laeg_plan` | `trin` (1 to 8) | The user's decision | Nothing |

Names, answers, `trin`, `begrundelse`, `find` and `celle` are as in WordCraft. The differences:

| WordCraft | DeckCraft | Why |
|---|---|---|
| `afsnit` is required | `slide` is required; `afsnit` is optional and counts inside `objekt` | A slide has boxes, not one row of paragraphs |
| `objekt` is a number in the paragraph | `objekt` is the id from the snapshot | Ids are fixed, also after saving |
| `placering` | Left out | Place is `rect` |
| `udenforMarkering` | Left out | Can be added if proposals must stay inside the selection |

```json
{
  "type": "object",
  "required": ["slide", "trin", "begrundelse"],
  "properties": {
    "slide": { "type": "integer", "minimum": 1 },
    "objekt": { "type": "string" },
    "find": { "type": "string" },
    "afsnit": { "type": "integer", "minimum": 1 },
    "celle": {
      "type": "object",
      "required": ["raekke", "kolonne"],
      "properties": {
        "raekke": { "type": "integer", "minimum": 1 },
        "kolonne": { "type": "integer", "minimum": 1 },
        "tilRaekke": { "type": "integer" },
        "tilKolonne": { "type": "integer" }
      }
    },
    "trin": {
      "type": "array", "minItems": 1, "maxItems": 10,
      "items": {
        "type": "object",
        "required": ["vaerktoej", "indstillinger"],
        "properties": {
          "vaerktoej": { "type": "string" },
          "indstillinger": { "type": "object" }
        }
      }
    },
    "begrundelse": { "type": "string" }
  }
}
```

`find_vaerktoejer` takes `{"soeg": "chart"}` and `laeg_plan` takes `{"trin": ["Slet slide 3"]}`, as in WordCraft.

## The snapshot needs more

| Add per slide | From |
|---|---|
| `layout`, `skjult` | `layout`, `hidden` in `slide.inspect` |
| `placering` of every box: x, y, width, height in points | `box` |
| Tables with cells, charts with numbers, pictures with alt text, each with `id` | `table`, `chart`, `altText` |

And once: `layouts` (the names) and the slide size, from `document.inspect`. Store the slide's id with the number.

## How the bridge finds the place (tested)

1. Find the slide by its stored id. Check that the object, and what the proposal was built on, is unchanged.
2. `slide.go {index}`. With `objekt`: `edit.select {ids: [id]}`.
3. With `find`: `text.edit {id}` and `text.select` around the words. With `afsnit`: the same around the paragraph. With `celle`: `table.selectCells {id, from, to}`, counted from 0.
4. One `execute` per step. Insert `row` or `col` for the table commands, `from` and `to` for `table.merge`, and `id` and `cell` for `text.set`.
5. `edit.deselect`, back to the user's slide and selection, `file.save`.

A command that inserts something also selects it, so the next step works on the new object.

## The approved list

The model never gets free access to `request` or `execute`. A command must pass three checks:

1. It is in `commands()` of the running version.
2. It is among the 77 in [commands.md](commands.md), both when the proposal is shown and when it runs. In DeckCraft the bridge should hold this list itself.
3. Its settings are allowed:
   - Refuse `id`, `ids`, `index`, `slide`, `cell`, `cells`, `row`, `col`, `at`, `scope` and `path`. The bridge sets the place.
   - Refuse `data`, except rows of text for `insert.table`.
   - `text.set` only with `celle`.
   - `insert.chart` and `chart.data` only with `categories` and `series`, one number per category, and `insert.chart` also with `title`. Otherwise DeckCraft inserts invented numbers and answers "ok".

The third check stopped a chart without a title in two of the tests. It must be in the bridge; a skill can be forgotten.

## Plans and approval

- Convex requires a plan when an answer deletes something, uses `brug_vaerktoej` more than once, or changes more than one slide.
- Deleting and overwriting are always approved on their own card, also if "write directly" comes to DeckCraft one day.
- Fixed text on every `brug_vaerktoej` card: "Kan fortrydes i DeckCraft, men fortryd fjerner også det, der er rettet bagefter."

## Later: a picture before and after

The picture is for the user. A model that can see pictures could get it too, but the user still decides.

- **Before:** `file.render {slide, scale}` gives a PNG of the slide in about 0.1 second. It changes nothing.
- **After:** make it in a **copy**, never in the user's own document. Take the bytes with `file.saveBytes {format: "pptx"}`, open them with `file.openBytes` in a second, separate DeckCraft in the bridge, run the steps there and use `file.render`. Then throw the copy away.

**Tested:** the second DeckCraft started in 1.9 seconds, and opening the copy, changing it and rendering took 0.8 seconds. The ids were the same in the copy, so the same calls work. It must be drawn by the browser to answer; in one test under heavy load a small, nearly invisible frame did not answer within 30 seconds, and it did in the next.

**Why not in the user's document (tested):** change, render and undo restores the text, but the change stays in the redo list. One press on redo puts a proposal into the presentation that nobody has approved. The user's own redo steps are lost too (`push_undo` in `crates/engine/src/lib.rs`).

## PDF

PDF and other exports arrive as `deckcraft:save` with `saveAs: false`, like an ordinary save, but with another name, such as `Presentation2.pdf`. **Tested in Iqra:** it becomes a file of its own, the presentation stays open, and approvals that wait go with the presentation and not with the PDF.

## To check in Iqra

These may already be handled. They are questions, not proposals.

- What is stored for a proposal when `window.deckcraft` answers "did not answer within 30 s"?
- What does the user see if Convex can't store the bytes from `deckcraft:save`? DeckCraft has by then marked the presentation as saved (**tested**).
