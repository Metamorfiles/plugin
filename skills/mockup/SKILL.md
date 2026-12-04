---
name: mockup
description: Shows a brand on its real objects as real photographs in Metamorfiles Studio: a pack, tin, bottle, box, range, bag, sign, card, tag, cup, garment or merchandise. Use for a new brand's mockups and whenever the user wants to see their brand, a product or a range on the real thing, even if they only say "a mockup" or "show it on a bottle".
license: MIT
---

# Mockups

A mockup is a real photograph of a real brand product. The image model makes it whole, from one
prompt and the brand's files as references: nothing is ever pasted or placed onto a photograph. It
looks real when the design on the object is one idea, made by the object's own material and method,
and it looks laid on when the prompt describes a separate picture set on top. The design is a brand
product made from everything the brand has (its guide, logo files, character, imagery, palette, type
and voice), and its composition decides what it carries, as a designer's would: the logo, the name
lettered another way, a line, or only an illustration.

## Checklist

```
- [ ] 1. The shots: one idea each, from the brand's world
- [ ] 2. Each object designed in your notes before any image: the best of its kind, the idea, the composition, how it's made
- [ ] 3. Each photograph made whole from one prompt, all together
- [ ] 4. Reviewed; each image fixed once per look, every must fix together: an edit when only a word or the logo is wrong, else made again
```

### 1. The shots

Read [references/taste.md](references/taste.md) for what strong packaging photography looks like.
One idea per photograph, each a different part of the system, from the brand's own world: what it
really makes and the moments and places it lives in. For skincare made for short mornings: the
serum on a steamed-up bathroom shelf at seven, one hand reaching in. Each object is shown in a
moment of its real use, where it lives, since that moment is what makes the shot this brand's. The
brand's products are one packaging system across the shots, as a real range is; a business with no
product to show gives its shots to what it uses (a sign, merch, a bag, a placement). People appear
as cropped hands and arms, a face only when the shot is about a person.

### 2. Design each object

The image model draws a design the way its prompt describes it: given one idea, it composes the
face around that idea; given a list of parts, it stacks them. So design each object first, as the
business's designer would, and write it in your notes before any image:

1. **The best of its kind.** Start from the brand's references, which `metamorfiles_get_project`
   lists with what to take from each, and when none shows this kind of object, search for it,
   `metamorfiles_search_references { query: "skincare packaging" }`, and keep the three or four
   pictures that show the object to look at them:
   `metamorfiles_collect_references { pictures: ["2.3", "5.1", "7.2"], path: "Skincare packaging" }`.
   Name how the strongest use the object's space (how they compose it, not what they show) and take
   that way of composing whole. Their subjects and marks stay theirs.
2. **The idea.** One graphic idea that carries the whole design, from what only this business has:
   its name and what it means, its place, what it makes and from what, its rituals and its people.
   Say it as what of the subject becomes what on the object: "the morning's two minutes become the
   label's clock face". Weigh two or three ideas of different kinds (a metaphor, an exaggeration,
   type as the image, the object itself large, a pattern as the material) and keep the strongest
   for this brand. A sentence that would fit a competitor's object names the category; keep looking
   until it fits only this one.
3. **The composition,** for how the object is met: picked from a shelf, it reads from a few metres;
   turned in the hand, up close; on a body or a wall, across a room. Say what reads first, second
   and third, and what of the brand it draws on. Whether the logo appears, and how, is part of this:
   a pack on a shelf usually carries the name so it can be found and bought, while a shirt, a tote
   or a poster can be all illustration, or carry the name lettered in the illustration's own hand.
   A logo drawn in the look of a thing (a sticker, a stamp, a badge) is still a logo, made on each
   object by that object's method like any design.
   Then look at the plan as it will be met: what does someone take in first, and with any logo
   covered, is it still this brand? Change the plan now, while it is words.
4. **How it's made:** how a printer, signwriter or factory really makes this object and the design
   on it, where, how large and by what method (screen print, embroidery, a printed label, foil, paint
   on a sign), in the colours and detail this design wants and the method can give.

How much the brand says on its objects comes from the brief and DESIGN.md's Voice: one brand prints
only its name, another fills a face with lines in its voice. Real words only: the brand's name, its
product names (proposed as the `copywriting` skill's Names says when the brief gives none) and its
lines, from the brief or written in its voice as the `copywriting` skill says. A fact not supplied
(a person's name, a price, a figure, an ingredient, a claim) is left out of the line; the line
itself is still written, in the voice.

Two kinds of design are made before the photograph, as files the photograph is made from:

- **A design seen in more than one shot** (a pack another shot shows too) is drawn flat first, the
  whole print straight on, on a plain field of the brand's paper colour, so every shot shows the
  same one. Its prompt is step 3's lines without Scene and Object:
  `metamorfiles_generate_image { prompt, references: ["brand/refs/<an anchor>"], width: 1600, height: 1600, ground: "<the paper colour>", folder: "brand/mockups/artwork", name: "serum-label" }`,
  with the files its design draws on as references, and reviewed in the `mockups` queue before any
  photograph is made from it.
- **A design with more words** than a name and a short line (a label's text, a menu, a poster with
  a paragraph) and a screen are set as a page in code (the `artwork` skill, step 5), since the image
  model redraws longer copy.

### 3. The photograph

All the shots together, each
`metamorfiles_generate_image { prompt, width: 1600, height: 2000, references: ["brand/refs/<an anchor>"], folder: "brand/mockups", name: "serum-on-shelf", wait: false }`,
collected with `metamorfiles_image_status { id }`, its shape the object's (portrait for a bottle,
landscape for a sign). The references are the files the design draws on, each with one role: its
flat or page when it was made first, the logo file it uses when it carries the logo, the character
sheet, one or two of the imagery's anchors. Which images may go in: `references/images.md` of the
`studio` skill, "The prompt", with its model family's file.

The prompt says what the photograph is for, its subject, what is happening, where, and how it
looks, in plain words: the model follows a prompt stated clearly and simply more closely than a
long one, and fills whatever isn't said with its defaults. Write it in short labelled lines, in this
order, each a sentence or two holding only its own:

- **Images:** each by number and the role it plays in the design: "Image 1 is the brand's logo,
  foil-stamped on the box's lid"; "Image 2 is the brand's illustration: take its hand and palette for
  the label's drawing".
- **Scene:** a real photograph of a real moment, as someone there would take it: the place (as
  "Scene" in `references/images.md` of the `studio` skill says), the light and its direction, the
  camera's distance and angle, and a sign of real use. A studio shot is the one place for studio
  wording ("professional", "editorial", "cinematic"), since it pulls toward a retouched ad.
- **Object:** the complete object as it's really made, with its parts, hardware and materials you
  can feel (a bottle's cap, glass and label stock; a box's folded seams; a tote's handles and
  stitching), and what is happening: how it sits or is held, the action, and where each thing is
  once the action is done. The model draws the action's result only when the prompt says it.
- **Design:** the design from your notes in a sentence or two, the idea first, then what reads
  first, and which images it draws from and how it adapts them (the mascot from the character sheet
  in a new pose, the anchor's imagery as the label's illustration). The idea in words lets the model
  compose it; positions measured out part by part are copied as given and read as parts stacked.
- **Print:** the method and material, the design made in it: following the surface's curve, grain
  or folds, in the scene's light and shadow, under the object's hardware where it has some. The
  model draws what the prompt says the design is made of, so say the logo too, when there is one,
  as this method makes it (stitched in thread, ink in the cotton, pressed foil). A print described
  as made into the object is drawn as part of it; one fenced in by words like "only on the label"
  is laid over the photograph.
- **Words:** every word that appears, quoted, appearing once; the brand's name spelled letter by
  letter, since a misspelled name is wrong in any material.
- **Keep:** what must hold, by name: the object's parts, a design made first, and when the logo
  appears, its word and parts, made in this method. No other text, logos, badges or watermarks.

### 4. Review, and fix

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
  that should have said it rewritten to describe what the photograph shows instead (the design, the
  object and its moment, or the print, as step 3 says).

A piece looked at twice without
passing goes to the user as the `review` skill's Run it, step 4, says. Back to an earlier take,
when the user asks:
`metamorfiles_use_take { step: "image", option: "brand/mockups/serum-on-shelf-1a2b3c4d.png", take: 1 }`.
