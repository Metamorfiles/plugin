---
name: mockup
description: Shows a brand on its real objects as real photographs in Metamorfiles Studio: a pack, tin, bottle, box, range, bag, sign, card, tag, cup, garment or merchandise. Use for a new brand's mockups and whenever the user wants to see their brand, a product or a range on the real thing, even if they only say "a mockup" or "show it on a bottle".
license: MIT
---

# Mockups

A mockup shows how the brand's look and design ideas come out on a real object, as a real
photograph. The image model makes it whole, from one prompt and the brand's files as references:
nothing is ever pasted or placed onto a photograph.

## Checklist

```
- [ ] 1. The brand's references and files looked at
- [ ] 2. The objects and their words
- [ ] 3. Each object's design, from the best of its kind, a flat first where it needs one
- [ ] 4. Each image made whole from its prompt, all together
- [ ] 5. Reviewed; each image fixed once per look, every must fix together: an edit when only a word or the logo is wrong, else made again
```

### 1. Look first

The brand's references are the bar: they show how its pictures look and what strong work in its
world looks like. `metamorfiles_get_project` lists the chosen direction's references with what to
take from each; open them with `metamorfiles_read_file`, with the logo files, the imagery's anchors
and DESIGN.md, before writing anything.

### 2. The objects and their words

What the user named is shown as they named it: their products, their range, their flavours, and
how they said it's made or where it goes. Where
they named nothing, choose freely whatever shows this brand best: its products as one range, or
what it uses (a sign, a bag, merch). Words work the same way: what the user gave is used as they
gave it, and everything else is written freely in the brand's voice, so the user sees what the brand
could be.

### 3. The design

Design each object the way its maker would, starting from the best of its kind: search for it,
`metamorfiles_search_references { query: "skincare packaging" }`, keep the three or four pictures
that show it best,
`metamorfiles_collect_references { pictures: ["2.3", "5.1", "7.2"], path: "Skincare packaging" }`,
and open each whole, `metamorfiles_read_file { path: "brand/process/references/<its project>/2.jpg" }`,
since a contact sheet shows a picture too small to learn from. A picture of this kind the project
already holds, or a brand picture that shows the object, is opened the same way. Then decide what it is and what
it's made of, how the brand gets onto it (the real method, which sets what the graphic can be and
how it catches the light), then the design itself. Say the idea, the surfaces it takes and the method; given a list of
parts and places, the image model places them one by one, and they read as parts stacked.

The design is decided before anything is made, and Studio keeps it with the image as its `plan`:
`from`, the pictures it starts from, each opened while the kit is made; `takes`, one sentence on how
the strongest of them use the object and what the design takes from that, their subjects and marks
staying theirs (the reviewer reads it); and `carries`, the file that carries it onto the object
(passed in its references too). Studio makes no mockup or flat without one, and a new take or an
edit keeps it.

Two kinds of design are made before the photograph, as files the photograph is made from:

- **A design drawn flat first,** when it is more than the logo alone (a label, a lid with a rule
  and a line, a pattern), since otherwise the photograph's prompt is the only place to arrange its
  parts and the model places them one by one; and when another shot shows it too, so every shot
  shows the same one. The object straight on, whole, carrying its design, on a plain field of the
  brand's paper colour. Its prompt is step 4's lines without Scene and Object, its Make line naming the flat
  print:
  `metamorfiles_generate_image { prompt, references: ["brand/logos/logo.svg", "brand/refs/<an anchor>"], plan: { from: ["brand/process/references/skincare-packaging/2.jpg", "brand/process/references/skincare-packaging/5.jpg"], takes: "<what the design takes from them>", carries: "brand/logos/logo.svg" }, width: 1600, height: 1600, ground: "<the paper colour>", folder: "brand/mockups/artwork", name: "serum-label" }`,
  with the files its design draws on as references, and reviewed in the `mockups` queue before any
  photograph is made from it.
- **A design with more words** than a name and a short line (a label's text, a menu, a poster with
  a paragraph) and a screen are set as a page in code (the `artwork` skill, step 5), since the image
  model redraws longer copy.

### 4. The image

All the shots together, each
`metamorfiles_generate_image { prompt, width: 1600, height: 2000, references: ["brand/mockups/artwork/serum-label-1a2b3c4d.png", "brand/refs/<an anchor>"], plan: { from: ["brand/process/references/skincare-packaging/2.jpg"], takes: "<what the design takes from them>", carries: "brand/mockups/artwork/serum-label-1a2b3c4d.png" }, folder: "brand/mockups", name: "serum-on-shelf", wait: false }`,
collected with `metamorfiles_image_status { id }`, its shape the object's (portrait for a bottle,
landscape for a sign). The model draws what it is sent more than the role the words give it, so
each file is chosen for what it shows: the flat or page when one was made first, else the one of
the brand's logo files DESIGN.md lists that fits the design and its method (the whole logo, the name
or the mark alone, in one colour or reversed, as the brand has them), or none when no logo appears;
the character sheet; one or two of the imagery's anchors. Which images may go in: `references/images.md` of the
`studio` skill, "The prompt", with its model family's file.

When the object is the brand's product, or the product carries the design (a print on it, a mark
engraved in it), the product is a picture already passed, and that picture is the object: its sheet,
or the passed photograph that shows the surface closest, goes first, named in Object and never
described again, since a model redrawing a product from words builds its own. Where a passed
photograph already shows that surface at a fitting angle, the mockup is first an edit of it, the
design made into it in its surface and light and everything else kept:
`metamorfiles_generate_image { prompt: "Edit image 1: print the wordmark from image 2 in white across the frosted glass of the bottle, following its curve, in this light. Keep the bottle, its pump, the angle and the scene exactly as they are.", references: ["brand/refs/<the passed photograph>", "brand/logos/logo-reversed.svg"], edit: true, plan: { from: ["brand/process/references/<its kind>/1.jpg"], takes: "<what the design takes from them>", carries: "brand/logos/logo-reversed.svg" }, folder: "brand/mockups", name: "serum-print", width: 1600, height: 2000 }`.

The prompt is the brief written out in plain sentences: the model follows a clear, simple brief
more closely than a long one, and fills whatever isn't said with its defaults. Write it in short
labelled lines, in this order, each a sentence or two holding only its own:

- **Make:** what the photograph is: "A real photograph of Lumen's morning serum bottle."
- **Images:** each by number and the role it plays: "Image 1 is the brand's logo, as the label
  carries it"; "Image 2 is the brand's photograph: its light, grade and palette for the scene".
- **Scene:** the setting, light and camera that show the design best, in the look of the brand's
  imagery and references: the place, the light and its direction, and one shot as `images.md` of
  the `studio` skill says it ("The shot").
- **Object:** the complete object as it's really made, with its parts, hardware and materials you
  can feel (a bottle's cap, glass and label stock; a box's folded seams; a tote's handles and
  stitching), and how it sits or is held. The product is named from its image ("the serum bottle
  from image 1"), its build its image's.
- **Design:** the idea, the surfaces it takes and how it's made, the logo too when it appears, and
  its style, for the model to compose. A design made first is image 1, shown as it is, made into
  the object: following its curve, grain or folds, in the scene's light. A design described as made
  into the object is drawn as part of it; one fenced in by words like "only on the label" is laid
  over the photograph.
- **Words:** every word that appears, quoted, appearing once; the brand's name spelled letter by
  letter, since a misspelled name is wrong in any material.
- **Keep:** what was supplied stays as it is, by name: the object's parts, a design made first, and
  when the logo appears, its word and parts, made in this method. No other text, logos, badges or
  watermarks.

### 5. Review, and fix

Reviewed as each is made, in the `mockups` queue (the `review` skill).
A piece changes only for a must fix or the user's word, and an image gets one new take for each
look, every must fix in it together (`references/images.md` of the `studio` skill, "Edit or redraw"):

- **Only a word or the logo wrong:** an edit of the take the reviewer sent back, the logo file after
  it when the logo is the fault, as "Edit or redraw" says, naming the fault where it is and restating
  the Keep line:
  `metamorfiles_generate_image { prompt: "Edit image 1: the wordmark on the label at the centre of the bottle reads Lumn; redraw it as Lumen with the logo's letters as image 2 draws them, in the label's curve and light. Keep the bottle, the hand and the light exactly as they are.", references: ["brand/mockups/serum-on-shelf-1a2b3c4d.png", "brand/logos/logo.svg"], edit: true, width: 1600, height: 2000, replaces: "brand/mockups/serum-on-shelf-1a2b3c4d.png" }`.
- **Anything else wrong** (a design that isn't part of its object or is made another way than
  named, the object or its physics, a figure): made again from its prompt as a new image, answering
  every must fix the look named (an edit would keep the faulty take's composition), with the line
  that should have said it rewritten to describe what the photograph shows instead. It is made from
  the same flat; when the design itself is what's wrong, the flat changes first.

A piece looked at twice without passing goes to the user as the `review` skill's Run it, step 4,
says. Back to an earlier take, when the user asks:
`metamorfiles_use_take { step: "image", option: "brand/mockups/serum-on-shelf-1a2b3c4d.png", take: 1 }`.
