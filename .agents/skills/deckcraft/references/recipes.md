# Recipes

Every call was run against DeckCraft 0.20.0 (`e26adcac`) in the browser, through a test copy of Iqra's bridge. Slide numbers and ids are examples: take yours from the newest snapshot.

"…" in a `begrundelse` or message means the fixed sentences in SKILL.md. Write them out.

**Part 1, works today:** 1 Correct text · 2 Shorten or rewrite · 3 Add a bullet · 4 New slide · 5 Several new slides · 6 Search and replace · 7 Undo · 8 What you can't do · 8a An attached picture

**Part 2, needs an extension of Iqra:** 9 Table · 10 Cell and row · 11 Chart · 12 Move, hide, delete · 13 Layout · 14 Notes · 15 Pictures · 16 Emphasis on some words · 17 Look of the presentation

# Part 1: works today

## 1. Correct text

One number in a box with three bullets. All three lines are in `tekst`:

```json
{"forslag":[{"handling":"ret_tekst","dias":2,"boks":"262","tekst":"240 medlemmer\nOmsætningen steg med 14 procent\nNyt klublokale på vej","begrundelse":"12 procent rettes til 14 procent"}]}
```

Message: "Jeg har foreslået at rette 12 procent til 14 procent på slide 2. Jeg kan ikke se sliden, så kig selv på den, når du har godkendt."

**Check:** the new number is there, and the other lines are unchanged.

## 2. Shorten or rewrite

As recipe 1. Keep names, numbers and dates, and tell the user if something was left out. For more slides, put one `ret_tekst` per box in the same call.

## 3. Add a bullet

The new line stands where it belongs, in the whole text:

```json
{"forslag":[{"handling":"ret_tekst","dias":5,"boks":"273","tekst":"Flere medlemmer\nNy hjemmeside\nSommerfest 14. juni","begrundelse":"Tilføjer punktet Ny hjemmeside"}]}
```

The new bullet gets the indent and the look of the line above it. Add to the message: "Det nye punkt får samme udseende som linjen over."

**Check:** the order of the lines.

## 4. New slide

After slide 2:

```json
{"forslag":[{"handling":"nyt_dias","efter":2,"titel":"Tak til de frivillige","punkter":["Oprydning","Kaffe","Kørsel"],"begrundelse":"Ny slide efter Status"}]}
```

Message: "Jeg har foreslået en ny slide efter slide 2 (Status): 'Tak til de frivillige' med tre punkter. Jeg kan ikke se sliden, så kig selv på den, når du har godkendt."

**Check:** the slide has the right number, title and bullets.

## 5. Several new slides

Two slides after slide 2. `efter` counts up:

```json
{"forslag":[{"handling":"nyt_dias","efter":2,"titel":"Udfordringer","punkter":["Økonomi","Lokaler"],"begrundelse":"Første nye slide efter Status"},{"handling":"nyt_dias","efter":3,"titel":"Løsninger","punkter":["Fonde","Frivillige"],"begrundelse":"Anden nye slide, efter Udfordringer"}]}
```

Say: "Godkend dem oppefra. Afviser du den første, havner den næste én plads for langt nede." At the end of the presentation, leave `efter` out of all of them.

## 6. Search and replace

Go through every box in the snapshot, also the titles. One `ret_tekst` per box, at most 40 in a call. Keep capital letters and grammar.

You can't change notes, and you can't see tables, charts or pictures. Name the notes that have the word, and ask the user to look at the rest.

**Check:** look for the old word in the new snapshot.

## 7. Undo

Propose the old text again:

```json
{"forslag":[{"handling":"ret_tekst","dias":2,"boks":"261","tekst":"Status","begrundelse":"Sætter den gamle titel tilbage"}]}
```

Lines that were removed come back without their own look. For that, and for a new slide, point to undo in DeckCraft: "Fortryd i DeckCraft tager den nyeste ændring først, også dine egne. Den tidligere version ligger i Filer."

## 8. What you can't do

Make no proposal. Example: "Jeg kan ikke lave diagrammer herfra. Vælg Insert › Chart i DeckCraft. Husk at skrive dine egne tal ind, for DeckCraft starter med eksempeltal."

For notes, give the text: "Jeg kan ikke skrive noter herfra. Klik i feltet under sliden, og sæt dette ind: 'Velkommen til alle.'"

## 8a. An attached picture

**A screenshot of a slide.** Find the same slide in the snapshot, and take `dias`, `boks` and the whole text from there. The picture only tells you what the user means, such as a line with a red ring around it. Message: "Jeg har foreslået at rette 12 procent til 14 procent på slide 2, linjen du har markeret på billedet. Jeg kan ikke se, hvordan sliden ser ud bagefter, så kig selv på den, når du har godkendt."

**What is wrong is only in the picture**, such as an amount in a table: say what you read, and that the user corrects it directly on the slide.

**A picture or logo that is to go on a slide.** Make no proposal: "Jeg kan ikke sætte billedet ind på sliden, heller ikke når det er vedhæftet her. Gå til sliden, og vælg Insert › Pictures."

# Part 2: needs an extension of Iqra

Only when `brug_vaerktoej` is among your tools.

## 9. Table

Filled in one step. `rows` counts the heading:

```json
{"slide":5,"trin":[{"vaerktoej":"insert.table","indstillinger":{"rows":3,"cols":2,"rect":[60,260,500,120],"data":[["Dato","Aktivitet"],["14. juni","Sommerfest"],["3. september","Foredrag"]]}}],"begrundelse":"Indsætter en tabel med dato og aktivitet på slide 5. …"}
```

**Check:** every cell has its text, and the table covers no other box.

## 10. Cell and row

One cell. With more than one call, as here, `laeg_plan` comes first:

```json
{"slide":3,"objekt":"265","celle":{"raekke":2,"kolonne":2},"trin":[{"vaerktoej":"text.set","indstillinger":{"text":"52.000"}}],"begrundelse":"Retter kontingent fra 48.000 til 52.000. …"}
```

```json
{"slide":3,"objekt":"265","celle":{"raekke":2,"kolonne":2,"tilRaekke":3,"tilKolonne":2},"trin":[{"vaerktoej":"table.cellAlign","indstillinger":{"align":"right"}}],"begrundelse":"Stiller beløbene til højre. …"}
```

New row with text takes two turns. First the empty row, with the last row as `celle`:

```json
{"slide":3,"objekt":"265","celle":{"raekke":3,"kolonne":1},"trin":[{"vaerktoej":"table.insertRowBelow","indstillinger":{}}],"begrundelse":"Tilføjer en tom række nederst i tabellen. …"}
```

Say: "Når du har godkendt rækken, så skriv 'fortsæt', så foreslår jeg teksten." Then `laeg_plan` and one `text.set` per cell, with the row number from the new snapshot. Check totals yourself.

## 11. Chart

Only with the user's own numbers and a title. Numbers that stand in a table on the slide are the user's, when it is clear that they are the ones meant. If a number is missing, or "omsætning" could mean two things, ask and propose nothing.

```json
{"slide":3,"trin":[{"vaerktoej":"insert.chart","indstillinger":{"type":"column","title":"Kontingent og tilskud","categories":["Kontingent","Tilskud"],"series":[{"name":"Beløb","values":[48000,25000]}],"rect":[510,150,390,300]}}],"begrundelse":"Indsætter et søjlediagram til højre for tabellen. …"}
```

Add a year to an existing chart. All the old numbers go along:

```json
{"slide":4,"objekt":"268","trin":[{"vaerktoej":"chart.data","indstillinger":{"categories":["2024","2025","2026"],"series":[{"name":"Medlemmer","values":[210,240,260]}]}},{"vaerktoej":"chart.options","indstillinger":{"title":"Medlemstal"}}],"begrundelse":"Tilføjer 2026 med 260. De gamle tal, 210 og 240, bliver stående. Titlen 'Chart Title' bliver til 'Medlemstal'. …"}
```

**Check:** every number in the snapshot.

## 12. Move, hide, delete

Slide 5 becomes number 2, so `to` is 1:

```json
{"slide":5,"trin":[{"vaerktoej":"slide.move","indstillinger":{"to":1}}],"begrundelse":"Flytter slide 5 (Fremtid) op som nummer 2. …"}
```

```json
{"slide":3,"trin":[{"vaerktoej":"slide.hide","indstillinger":{"hidden":true}}],"begrundelse":"Skjuler slide 3 (Økonomi), når præsentationen vises. …"}
```

Deleting: `laeg_plan` first. Name what is lost:

```json
{"slide":3,"trin":[{"vaerktoej":"slide.delete","indstillinger":{}}],"begrundelse":"Sletter slide 3 (Økonomi) med tabellen: Kontingent 48.000 og Tilskud 25.000. …"}
```

**Check:** the order, the numbers and the titles. Numbers after the slide have changed.

## 13. Layout

```json
{"slide":2,"trin":[{"vaerktoej":"slide.layout","indstillinger":{"layout":"Two Content"}}],"begrundelse":"Skifter slide 2 til layoutet med to kolonner. …"}
```

All the text stays in the first column, and the second is empty. Say so, and offer to divide the text afterwards with one `ret_tekst` per box.

## 14. Notes

Without a note already there, or when the user has said that it must stay:

```json
{"slide":2,"trin":[{"vaerktoej":"slide.notes","indstillinger":{"text":"Husk at takke de frivillige.\nVis regnskabet."}}],"begrundelse":"Beholder noten 'Husk at takke de frivillige.' og sætter 'Vis regnskabet.' bagefter. …"}
```

**Check:** the old note is still there.

## 15. Pictures

You can't insert one, not even an attached one. Say: "Jeg kan ikke indsætte billedet herfra. Gå til sliden, vælg Insert › Pictures, og skriv 'fortsæt', så foreslår jeg bredden og en alternativ tekst."

Afterwards, 4 cm wide:

```json
{"slide":4,"objekt":"270","trin":[{"vaerktoej":"shape.resize","indstillinger":{"w":113,"lockAspect":true}},{"vaerktoej":"shape.altText","indstillinger":{"text":"Foreningens logo"}}],"begrundelse":"Gør billedet 4 cm bredt og giver det en alternativ tekst. …"}
```

Don't describe a picture you haven't seen; ask the user.

## 16. Emphasis on some words

```json
{"slide":2,"objekt":"262","find":"12 procent","trin":[{"vaerktoej":"format.bold","indstillinger":{"on":true}}],"begrundelse":"Gør ordene '12 procent' fede. …"}
```

A later `ret_tekst` keeps the emphasis, as long as the words are kept.

## 17. Look of the presentation

One background, this slide only:

```json
{"slide":1,"trin":[{"vaerktoej":"design.background","indstillinger":{"color":"#EEEEEE"}}],"begrundelse":"Giver forsiden en lysegrå baggrund. …"}
```

Theme, all slides:

```json
{"slide":1,"trin":[{"vaerktoej":"design.theme","indstillinger":{"name":"Harbor"}}],"begrundelse":"Skifter tema på alle slides. …"}
```

Built-in themes: DeckCraft, Harbor, Ember, Meadow, Nocturne, Paper, Coral Reef, Slate.
