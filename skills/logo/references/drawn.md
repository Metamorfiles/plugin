# The logo drawn whole

The image model draws the logo as one drawing, lettering and all, and Studio makes it a vector:
lettering alone, or lettering with a mark, a mascot or ornaments, drawn in one style so every part
belongs to the others.

## What the model draws well

- **Expressive lettering draws well**: scripts, chubby, soft, bouncy or hand-cut letters, where the
  hand's irregularity is part of the look.
- **Precise lettering** (carved or faceted strokes, engraved capitals, fine hairline serifs,
  perfectly even geometric capitals) belongs to the routes set in type: the model draws it nearly
  right, and a trace keeps every flaw. In a direction whose type is precise, the drawn route finds
  its idea where a hand shows in the brand's world (its signs, labels, packaging and marks, as the
  brief's research names them), lettered in a kind the model draws well.
- **Supporting words** (a tagline, the trade, the place), when the route has them, are set in real
  type and composed with the traced drawing (`lockups.md`).

## The prompt

Write the prompt from the chosen direction and the brief, as a designer's brief:
- the look and feel, in the qualities the direction gives it: its register, line, weight and mood;
- the lettering, described by its shapes in a designer's words, since the model draws shapes, not
  font names;
- the layout: how the parts sit together and the space between them;
- any mark, mascot or ornament, in the same hand and weight as the letters, and how it meets them
  (over the word, closing it, beside it); a mascot is briefed with the `character` skill, by who it
  is, its face, what it's doing and its look, so the drawing finds its parts;
- each colour for what it paints, from the direction's palette;
- the name in quotes, exactly as written, an uncommon one spelled letter by letter;
- "flat vector artwork, like a brand designer's final logo file", and no other text.

A joined script joins letters within each word: say each word is written on its own. Accents keep their shape and their place over their letter.

Show the model the look, not only describe it: the chosen direction's card first, then two or three
of its reference images that show lettering, a mark or a mascot, and start the prompt with "Image 1
is the chosen direction: take its palette, type character and mood. Images 2 to 4 are style
references: take their drawing hand, letter weight, colour handling and how the parts lock together.
Never copy their letters, names, marks or layout." Words alone lose what made the user pick the
direction.

Draw it at the lockup's shape, listing every colour it uses:
`metamorfiles_generate_image { prompt, references: ["templates/brand-board#process-direction:<chosen id>", "brand/process/references/<project>/2.jpg"], width: 1536, height: 1024, folder: "brand/process/logo", trace: { colors: [...] } }`.
Studio has it drawn on a transparent background and traces each colour in the brand's exact value
(`vector.md`); the path it returns is the traced .svg. The logo step shows the user the drawing
itself.

## The user's own logo

When the user asks for their own logo drawn again, the route's idea is their logo, and their file
holds every detail of it. The model draws every word as written, even where the file shows it
otherwise, so the prompt names what the logo is and leaves the details to the file: a detail put in
words (a count, a pose, a feature from the direction's story or a mascot's brief) is drawn in place
of the file's own.

- Their file is the only image: `references: ["brand/sources/yours/<file>"]`, with the route's
  `trace` colours taken from it.
- The prompt: "Image 1 is the brand's own logo. Draw it again exactly as image 1 draws it: the same
  words, layout, lettering and drawing, in its colours, cleaner and more even, as a brand designer's
  final file." Then the name in quotes as the file spells it, one line on what leads and how the
  parts meet, as a designer would brief it ("the mark rests on a letter's shoulder, the word leading"),
  and each colour for what it paints.
- A change the user asked for is the one change, said as such.
- The route's `composition` names their file ("Their logo, brand/sources/yours/<file>,
  drawn again"), so the reviewer holds the route to it.

## Other versions of it

Every other version of a logo is made the cheapest way that keeps it the logo's own drawing.

### Every route, before the choice

What `SKILL.md`, step 6, gives each route:

- **A part of a logo drawn whole taken out as it is** (the mark alone, the name alone): `metamorfiles_make_logo_variant`
  with `keep`. Its box always comes from the `boxes` `metamorfiles_check_logo` reports for that file,
  around that part's pieces. A part sitting on a shape of another colour (a
  letter on a band, a mark on a badge) is freed first by cutting that colour out,
  `metamorfiles_make_logo_variant { file: "brand/process/logo/<file>.svg", output: "brand/process/logo/<file>-free.svg", colors: { "<the shape's colour>": "knockout" } }`,
  then `keep` on that file. No image is made.

### Only on the user's word

**Another layout** (one line, stacked), drawn at its new shape and checked like the original.
