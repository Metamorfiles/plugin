# Generated marks and letters

What is drawn to go with a name set in real type: a mark or a mascot, and now and then a drawn part
in a letter's place or its mark's. The name is set first (`wordmark.md`); the image model draws the part from it;
Studio traces it (`vector.md`); it is composed with the name (`lockups.md`) or drawn onto it (below).
Its idea comes from the brief (`SKILL.md`, step 1).

A mark and a set name make one logo when they carry one idea and read as one design, never a
picture placed beside a word. How they meet is the route's to decide, in its composition
(`SKILL.md`, step 3), and the prompt follows it:

- **In the letters' hand:** the mark is drawn in the letters' visual medium, their line weight, ends
  and corners, as most symbols beside a name are, so the two read as drawn by one hand. Image 1
  (below) shows the model that medium, so the brief describes only the mark itself.
- **A reduced picture beside a calm name:** an illustrative mark or a character keeps its own line,
  reduced to flat shapes with no shading, and the name stays plain enough not to compete with it.
- **The word tuned to the mark:** the mark leads, and the name's weight or width is set again to meet
  it once the mark is drawn (`wordmark.md`, "After the mark").

## The prompt

Every part drawn to go with a set name, a mark or a mascot, is drawn with the set name as image 1
and the chosen direction's card as image 2, each with its role line (a part in a letter's or a
mark's place is drawn from that letter instead: "A drawn letter or mark"): the model then sees the
letters it stands beside, which words alone don't carry. Image 1's role follows how the composition
has them meet (above): in the letters' hand, it gives the part their visual medium, their line
weight, ends and corners; a reduced picture, or a mark the word is tuned to, keeps its own line
beside them. A mascot is briefed and prompted with the `character` skill, with these two images
first and the same role lines, naming the character where they name the mark.

Brief a mark as OpenAI's image guide briefs a logo, in the order below: the brand, how the mark
should feel, the shapes that define it, then the shape language every strong mark shares. Describe
those shapes as the drawing itself, in plain visual words: what it pictures, or for an abstract
mark its shapes, how they meet and the space between them. An image model draws what the words
describe, so a part described as the drawing itself comes back as that drawing. Letters the mark
is built from, an initial or a monogram, go in quotes, as any words an image carries do. Its
colours are named Studio's way, each hex with what it paints (`references/images.md` of the
`studio` skill); the ground and finish a drawing to be traced needs, for the model in use, are
`vector.md`'s ("Drawn to be traced").

A picture from the references kept for the logo (`SKILL.md`, step 1) joins as image 3 when it
shows another identity's symbol large, in this direction, and image 1 gives the mark no style of its
own to take (a reduced picture, or a mark the word is tuned to): one style reference at most
(`references/images.md` of the `studio` skill). Its role is its visual medium. With no such picture,
the words carry the look alone.

```
Image 1 is <name> as it is set, the name this mark stands beside in its logo: <in the letters'
hand: take its visual medium, its line weight, ends and corners; a reduced picture, or a mark the
word is tuned to: the mark keeps its own line, drawn to stand beside it>; the logo sets the name
itself, so draw only the mark described below.
Image 2 is the chosen direction: take its palette and mood.
<With a symbol picture: Image 3 is another identity's symbol: take only its visual medium, never
its idea or its shapes.>
The mark of the logo for <name>, <what the business is>. It should feel <the qualities the
direction gives it: its register and mood>.
The mark: <the shapes that define it, as the drawing itself>.
Clean, vector-like shapes, a strong silhouette and balanced negative space; simplicity over
detail, the silhouette still recognisable as what it shows.
Colours: <each hex and what it paints>.
<Its ground and finish for the model in use: `vector.md`, "Drawn to be traced".>
```

- List every colour it uses in `trace`, the light ones inside it too:
  `metamorfiles_generate_image { prompt, references: ["<the wordmark .svg>", "templates/brand-board#process-direction:<chosen id>", "brand/process/references/<identity>/3.jpg"], width: 1024, height: 1024, folder: "brand/process/logo", trace: { colors: [...] } }`.
  The path it returns is the traced .svg.

## Compose it on the word

A mark or mascot that meets the letters, as the route's composition says (lying along its letters,
leaning on one, tucked under an arch of the word), is drawn onto the set word, so they meet as one
drawing.
One that stands beside or above the name is composed with it instead (`lockups.md`). Image 1 is the
wordmark, image 2 the mark or mascot drawn for it (above):
`metamorfiles_generate_image { prompt, references: ["<the wordmark .svg>", "<the traced mark .svg>"], edit: true, width: 1024, height: 1024, folder: "brand/process/logo", trace: { colors: [...] } }`.
The prompt keeps the letters and places the part by the route's composition: "Edit image 1: keep
every letter exactly as it is, the same shapes, size and place. Add <the mark> from image 2, <where
and how it meets the letters>, drawn as image 2 draws it." Then check the letters against the font:
`metamorfiles_check_logo { file: "<the lockup .svg>", word: "<the wordmark .svg>" }` finds the word
in the drawing and reports how much of its letters were kept (`checks.md`).

## A drawn letter or mark

A drawn part can stand in for a letter, or for a letter's mark (an accent, or the dot of i or j),
while the word still reads at a glance. In a letter's place it works when the object already has
that letter's simple shape (a round object for an o) and the letter is neither the name's first nor
its last, which the eye reads the word by. A mark's place takes a small object, in the dot's
place or an accent's. A shape the letter doesn't have goes beside or above the
name instead.

The letter itself is the drawing's guide to its place, size and stroke weight, followed closely but
not exactly. Set that letter alone in the name's face, the accented letter or the i for a mark,
`metamorfiles_make_wordmark { text: "o", font, color, output: "brand/process/logo/<route>-letter.svg" }`,
and draw the part with it as image 1 and the set name as image 2, in place of the two images above:

```
Image 1 is the letter "o" as the brand's name sets it: draw <the object> in its place, about its
size and outline, its strokes about as heavy as the letter's, so the word still reads that letter.
Image 2 is the brand's name as it is set: take its hand (its stroke weight, ends and corners), never
its letters.
```

For a mark, image 1's line names the mark: "draw <the object> as the i's dot, about the dot's size
or a little larger". Then set the wordmark again with it:
`metamorfiles_make_wordmark { text, font, color, output, part: { file: "<the traced .svg>", replaces: "o" } }`,
its file under `brand/process/` or `brand/logos/`. Studio sets the part on the letter's own lines
(baseline to x-height or cap height, centred where the letter stood), or in the mark's place
(centred where it stood, standing where it sat; `scale` makes a mark larger, growing up from there),
however the drawing is padded, and spaces it by its own shape. Studio sets it as drawn, never
stretched; its reply weighs a part in a letter's place against that letter, and once the logo is
chosen, its cleaning brings a lighter body to the letter's weight by hand. Its reply says anything
left for you to decide, and a mark you list for the route is that letter as the word sets it. It always stays in that place, where a
reader looks for the letter or the mark; `rotate` turns it there, only when the turn is the idea, said
in the route's `composition`.
