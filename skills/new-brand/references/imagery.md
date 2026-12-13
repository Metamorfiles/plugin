# Imagery

Read this for the imagery step of `SKILL.md`, after `images.md` of the `studio` skill, which
holds how to prompt each image model and which images may be passed as references. This file is
what a new brand's imagery needs on top: a locked style, anchors the user approves, and a library
grown from them.

## Contents
- The mode
- The style block
- The product
- Seeds, then anchors
- The library

## The mode

Decide it from the chosen direction and the brief, and say it in the thread:
- **Illustration:** drawings carry the brand.
- **Photography:** real product, place and people. Lumen, the example brand, is photographic.
- **A character:** the brand's mascot hosts its pictures. Only when the logo step gave the brand one
  (step 8 of the `logo` skill); otherwise the imagery takes another mode.
- **Graphic:** shapes, a pattern, or type itself as the image, with no pictures at all. Seeds are compositions:
  made with the image model in a flat graphic style, or drawn by you as SVG when they are pure
  geometry.
- **3D:** rendered objects and materials, for products and technology that live in them.

Most brands lead with one and let another support it. Say which. The rest of this file holds for
every mode: a locked style, seeds the user approves, and a library grown from them.

## The style block

One paragraph, recorded once on the step before the seeds,
`metamorfiles_change_step { step: "imagery", changes: [{ do: "style", text: "<the style block>" }] }`.
Studio adds it to every seed and library image, and writes it into the brand's imagery guide, so
every image is drawn by the same hand; a prompt holds only its scene. Describe the look the way an art director briefs an illustrator, in what it is ("flat
cut-paper shapes in a few colours, little or no shading"; `images.md` of the `studio` skill,
"The prompt"): a thing the block names tends to be drawn, even when it's named to keep it out.
The reviewer reads the block as a look to recognise.

Write what would be true of any picture of this brand, with or without people or the product in it:
its medium and technique, its light, how its colour is rendered (flat, washed, true to life, its
grade), its texture and finish, how forms are rendered, and its mood. For a drawing that includes the line (heavy and
even, thin and wavering, like a felt pen) and the ground in the brand's paper colour; for a
photograph, "real photograph", then the light (hard morning sun, on-camera flash), the depth of
field, the grade and the grain. Every line of the block lands in every prompt, so anything in it
that belongs to one picture would be drawn into all of them: what a picture shows, which colour
paints what in it, and the camera's place and lens are each scene's own, and what the product is
made of is its lines' (The product).

## The product

When the brand's pictures show a thing it makes and no picture of it exists yet, the product is
settled once, before any seed. Otherwise each picture invents its own build, and one picture from
one angle leaves its hidden sides for every later picture to guess, each its own way. As with a
character (`references/sheet.md` of the `character` skill), a model given one picture copies it,
angle and all; given every side, it learns the thing.

1. **Its lines,** recorded once: its parts, what each is made of and how each joins the next, as
   one build, with a part the product repeats said once for all of it ("a frosted glass bottle; a
   white pump screwed onto its neck, its nozzle facing the label"), the real product in its real
   materials as it's made before anything is printed on it, since what goes on it is each mockup's
   design and how it's drawn is each picture's style:
   `metamorfiles_change_step { step: "imagery", changes: [{ do: "product", text: "<its lines>" }] }`.
   Studio adds them to the sheet's prompt and to every prompt that passes the sheet, so no prompt
   describes the build again.
2. **Its sheet:** a studio photograph of the real product alone and whole, from the sides its
   pictures will show and close on each join, on a plain backdrop in even light, in one image. A
   photograph whatever the brand's pictures look like: an illustration redraws the product in its
   own style from it, and a mockup, a photograph of the real thing, takes it as it is, so a drawn
   sheet would put its drawing into every mockup.
   `metamorfiles_generate_image { prompt, width: 1536, height: 1024, folder: "brand/product", name: "sheet" }`,
   the prompt saying only what the sheet is ("A studio product photograph of Lumen's serum bottle:
   the front, the back, the side, and close on the pump, on a plain grey backdrop"). Set it,
   `metamorfiles_change_step { step: "imagery", changes: [{ do: "product", sheet: "<its path>" }] }`,
   and have it reviewed alone in the `imagery` queue: Studio draws no seed before it passes. A
   sheet sent back for a part or a join that reads two ways is fixed in its lines first, the join
   said so it reads one way (step 1), then drawn again from them, since an edit keeps the build the
   picture already has.
3. Every picture that shows the product passes the sheet as image 1, "Image 1 is the brand's
   product, from every side: take it exactly as it's built", and names it without describing it.

## Seeds, then anchors

1. Make four seeds, together:
   - **What each tests:** a different job the brand's images will really do (the touchpoints and
     the kit's uses: a different subject, scale and framing each), so the user sees whether the
     style holds across them. Their subjects and props are the business's own (what it makes and
     uses, its people and places, as the brief's research names them), which keeps the category's
     and the place's clichés out. The chosen direction gives every seed its look, through the style
     block and its card: every later picture is grown from the seeds the user keeps and copies what
     they show. A character brand's seeds are the character in the brand's moments.
   - **The prompt:** written as "The prompt" of `images.md` of the `studio` skill says.
   - **The call:**
     `metamorfiles_generate_image { prompt, width: 1600, height: 2000, folder: "brand/process/imagery", ground: "<the direction's paper>", wait: false }`,
     at the shape the brand's images will mostly be used at (here 4:5). `ground` is the chosen
     direction's paper (the plain background its pictures sit on, never a colour a subject is
     painted in), for drawings on a flat paper field, so they already sit on it; a photograph takes
     no `ground`. A character brand's seed passes its sheet, `references: ["<the character sheet>"]`,
     and a seed that shows the product passes its sheet (The product). Studio adds the chosen
     direction as the last reference, for its palette, light and mood. The logo never goes in, since
     a model shown a logo draws it into the picture.
   - **Collecting:** each with `metamorfiles_image_status { id }`; the step's frame fills as each
     arrives.
2. Each seed is one option of the imagery step, titled by what it shows ("The serum close-up"). The
   user uses them all, or has single ones redone or edited first ("Redo the serum close-up", "Edit
   the serum close-up …: warmer light"), each the seed's new take with `replaces` (`SKILL.md`,
   "At every step"). A redo takes as references only images the user approved or the reviewer
   passed (`images.md` of the `studio` skill): the other seeds the reviewer passed, or for a seed
   with the character its sheet alone, since a seed passed in brings its figure's face with it;
   never the seed it replaces. Say what to keep ("the same composition")
   and what to change ("fewer, bolder lines").
3. The seeds the user keeps are the **anchors**: Studio moves each into the library folder,
   `brand/refs/`, and lists them in DESIGN.md as the library's anchors. The library below is grown
   from two or three of them (`references: ["brand/refs/<anchor>", ...]`); which images are
   references, then and after the kit: `images.md` of the `studio` skill, "The prompt".

## The library

The library is the look every later picture of the brand is shown, so it carries the style across
the subjects and scales the brand's pieces will need. Grow six to ten images from the anchors into `brand/refs/`, the library folder:
`metamorfiles_generate_image { prompt, width, height, references: ["brand/refs/<anchor>", ...], folder: "brand/refs", wait: false }`.
Studio gives each the seeds' ground. Each is made at the shape
it will be used at (1024 × 1024 for a spot, 1600 × 2000 for a 4:5 scene):
- **Spots:** single objects the business sells or uses, centred with space around them.
- **Scenes:** the business's moments and people in the brand's look, each composed for itself:
  every piece made later makes its own picture in this look, around its own words.

A character's images carry its sheet first and its Character lines (`images.md` of the `studio`
skill, "The prompt").
