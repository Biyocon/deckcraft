# Commands

**This list does not replace the running version.** In part 2, look each command up with `find_vaerktoejer` before its first use in a conversation. If it isn't found, the running version wins.

- **Tested:** 0.20.0, commit `e26adcac`, browser build in Chromium. Every command below ran, changed the saved .pptx, and one undo gave the same file back.
- **Headless:** the same 333 engine commands with the same parameters. **Desktop:** not tested.
- **Part 1** also ran in Iqra itself, with real approvals. **Part 2** ran through a test copy of the bridge, made from Iqra's description.

Classes: **change** = propose first. **always** = deletes or overwrites, so quote what is lost and never treat a general permission as approval.

An answer such as `1`, `null` or `{"id": 275}` says that the command ran, not that the result is right. Read the next snapshot.

# Part 1: works today

You never name these. Iqra runs them; the list is fixed.

| Command | When | Class |
|---|---|---|
| `document.inspect`, `slide.inspect` `{index}` | Reads the presentation | read |
| `slide.go` `{index}`, `edit.select` `{ids}` | Shows the user the place | read |
| `text.replace` `{text, with, matchCase, at}` | Approves `ret_tekst`: only the words that differ | change |
| `text.edit`, `text.select`, `text.insert`, `text.delete`, `text.exit` | Approves `ret_tekst`, when a line is added or removed | change |
| `text.set` `{id, slide, text}` | Approves `ret_tekst`, only when a part can't be replaced, such as a date field | change |
| `slide.new` `{at, title, body, layout}` | Approves `nyt_dias` | change |
| `insert.textBox` `{text, rect}` | Approves `nyt_dias`, when the layout has no room for the bullets | change |
| `file.save` | Saves after approval | always |

# Part 2: needs an extension of Iqra

77 commands for `brug_vaerktoej`. Everything else is blocked: if a task needs another command, tell the user that you can't do it from the chat.

The bridge fills in id, index, slide and cell from `slide`, `objekt`, `find`, `afsnit` and `celle`. Leave them out of `indstillinger`, also when `find_vaerktoejer` shows them. Settings marked `*` are required for a useful result, also where DeckCraft doesn't demand them.

## Slides

Only `slide`; no `objekt`.

| Command | Settings | Class | Why it is on the list |
|---|---|---|---|
| `slide.duplicate` | `{}` | change | Copy right after the slide |
| `slide.move` | `to`*: new number minus 1 | change | Change the order |
| `slide.hide` | `hidden`*: true or false | change | Skip a slide in the show |
| `slide.layout` | `layout`*: a name from `layouts` in the snapshot, for example `Two Content` | change | Change the layout. The text stays |
| `slide.notes` | `text`*: the whole note | always, if there is a note | Speaker notes |
| `section.add` | `name`* | change | Section that starts at the slide |
| `slide.reset` | `{}` | always | Back to the layout. Also removes bold, colours and moved boxes |
| `slide.delete` | `{}` | always | Delete the slide |

## Tables

| Command | Settings | Class | Why it is on the list |
|---|---|---|---|
| `insert.table` | `rows`*, `cols`*, `data`*: rows of text, `rect`*. No `objekt` | change | A filled table in one step |
| `text.set` | `text`*, with `celle` | always | Text of one cell. Quote the old text |
| `table.insertRowAbove`, `table.insertRowBelow` | `{}`, with `celle` | change | Add a row |
| `table.insertColumnLeft`, `table.insertColumnRight` | `{}`, with `celle` | change | Add a column. The table gets wider |
| `table.merge` | `{}`; `celle` with `tilRaekke`, `tilKolonne` | change | Shared heading |
| `table.cellAlign` | `align`: `left`, `center`, `right`; `anchor`: `top`, `middle`, `bottom`; with `celle` | change | Right-align amounts |
| `table.cellFill` | `color`*, with `celle` | change | Highlight cells |
| `table.borders` | `which`*: `all`, `outside`, `inside`, `none`; `color`, `width` | change | Lines |
| `table.columnWidth` | `width`* in points, with `celle` | change | Column width |
| `table.rowHeight` | `height`* in points, with `celle` | change | Row height |
| `table.style` | `style`*, for example `medium2-accent1`, `light1-accent2`, `grid`, `none` | change | Look of the whole table |
| `table.options` | `headerRow`, `totalRow`, `bandedRows`, `firstColumn`: true or false | change | Heading row and total row |
| `table.deleteRow`, `table.deleteColumn` | `{}`, with `celle` | always | Delete a row or column and its content |

## Charts

Numbers are JSON numbers, not text: `48000`, not `"48.000"`.

| Command | Settings | Class | Why it is on the list |
|---|---|---|---|
| `insert.chart` | `type`*: `column`, `bar`, `line`, `pie`, `doughnut`, `area`; `title`*, `categories`*, `series`*: `[{"name":…,"values":[…]}]`, `rect`*. No `objekt` | change | Chart from the user's numbers |
| `chart.data` | `categories`*, `series`*: all numbers, old and new | always | Overwrites the numbers |
| `chart.type` | `type`* | change | Another kind of chart |
| `chart.options` | `title`, `legend`: `b`, `t`, `l`, `r` or null; `dataLabels` | change | Title, legend and numbers on the chart |

## Text boxes, shapes and pictures

`objekt` is the box, shape or picture. The four commands that insert take `rect` and no `objekt`.

| Command | Settings | Class | Why it is on the list |
|---|---|---|---|
| `insert.textBox` | `text`*, `rect`* | change | Extra text, such as a source |
| `shape.insert` | `preset`*: `rect`, `roundRect`, `ellipse`, `rightArrow`; `rect`*; `text` | change | Shape or arrow |
| `insert.icon` | `name`*, such as `calendar`; `rect`* | change | Icon |
| `insert.smartArt` | `kind`*: `list`, `process`, `cycle`, `hierarchy`, `pyramid`, `matrix`; `items`*. No `rect` | change | Diagram of steps |
| `insert.hyperlink` | `url`*, with `objekt` or `find` | change | Link. Only an address the user gave |
| `shape.move` | `x`, `y` in points | change | Move |
| `shape.resize` | `w` and/or `h` in points (1 cm = 28.35); `lockAspect`: true | change | Size, proportions kept |
| `shape.setBounds` | `x`*, `y`*, `w`*, `h`* | change | Place and size together |
| `shape.change` | `preset`* | change | Another shape |
| `shape.fill` | `color`*: `#RRGGBB` or `accent1` to `accent6` | change | Fill |
| `shape.line` | `color`, `width`, `none`: true | change | Outline |
| `shape.altText` | `text`* | change | Accessibility |
| `picture.crop` | `left`, `top`, `right`, `bottom`: 0 to 1 | change | Crop |
| `picture.adjust` | `brightness`, `contrast`: -1 to 1; `grayscale` | change | Correct a picture |
| `picture.style` | `style`*, such as `simpleFrameWhite`, `none` | change | Frame |
| `arrange.align` | `edge`*: `left`, `center`, `right`, `top`, `middle`, `bottom`; `to`: `slide` | change | Place on the slide |
| `arrange.bringToFront`, `arrange.sendToBack` | `{}` | change | What covers what |
| `edit.duplicate` | `{}` | change | Copy of an object |
| `edit.delete` | `{}`, with `objekt` | always | Delete an object |

## Formatting text

`objekt` for the whole box, `afsnit` for one paragraph, `find` for some words.

| Command | Settings | Class | Why it is on the list |
|---|---|---|---|
| `format.bold`, `format.italic`, `format.underline` | `on`*: true or false | change | Emphasis |
| `format.color` | `color`*: `#RRGGBB` or `accent1` | change | Text colour |
| `format.highlight` | `color`* | change | Highlight |
| `format.font` | `family`* | change | Font |
| `format.size` | `size`* in points | change | Font size |
| `format.clear` | `{}` | change | Remove direct formatting |
| `format.align` | `align`*: `left`, `center`, `right`, `justify` | change | Alignment |
| `format.bullets` | `on`* | change | Bullets on or off |
| `format.numbering` | `on`*, `scheme`: `arabicPeriod` | change | Numbered list |
| `format.indent`, `format.outdent` | `{}`, with `afsnit` | change | Level of a bullet |
| `format.lineSpacing` | `lines`*: 1, 1.5, 2 | change | Line spacing |
| `format.paragraph` | `spaceBefore`, `spaceAfter` in points | change | Space around paragraphs |
| `format.anchor` | `anchor`*: `top`, `middle`, `bottom` | change | Height of the text in the box |
| `format.autofit` | `mode`*: `shrink`, `resize`, `none` | change | What happens to too much text |

## The whole presentation

`slide` is required, but these affect every slide unless noted. Say so.

| Command | Settings | Class | Why it is on the list |
|---|---|---|---|
| `design.theme` | `name`*, such as `Harbor` | change | Theme |
| `design.colors` | `name`*, such as `Berry` | change | Colours |
| `design.fonts` | `major`*, `minor`* | change | Fonts for headings and text |
| `design.background` | `color`*. This slide only; `all`: true for every slide | change | Background |
| `design.headerFooter` | `slideNumber`, `footer`, `footerText`, `hideOnTitle` | change | Slide number and footer |
| `insert.slideNumber` | `{}` | change | Slide number |
| `transition.set` | `kind`*, such as `fade`, `none`. This slide only | change | Transition |
| `transition.applyAll` | `{}`, after `transition.set` | change | The same transition everywhere |
| `animation.set` | `effect`*: `appear`, `fade`, `fly`, with `objekt` | change | Animation. Replaces the object's old one |
| `animation.clear` | `{}` | always | Removes all animations on the slide |
| `design.slideSize` | `preset`*: `widescreen`, `standard`; `scale`*: `ensureFit` | always | Can move and shrink everything |
| `font.replace` | `from`*, `to`* | always | Changes a font everywhere |

## Commands only the bridge runs

Never propose these.

| Command | Used for | Class |
|---|---|---|
| `document.inspect`, `slide.inspect`, `shape.inspect`, `text.find` | Snapshot and place | read |
| `file.render`, `file.saveBytes` | Later: picture before and after, made in a copy | read |
| `slide.go`, `edit.select`, `edit.deselect`, `text.edit`, `text.select`, `text.exit`, `table.selectCells` | Go to the place and back | change |
| `edit.undo` | Roll back a failed proposal | always |
| `file.save` | Save after approval | always |
