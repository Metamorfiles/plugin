---
name: review
description: Gets an independent review of the renders against what each piece was meant to be and brand/DESIGN.md, each fix named, from a reviewer that didn't make the design. Use before delivering a new or changed Metamorfiles template, page or repurposed set, a brand's logo, mascot, imagery or mockups, or print artwork; again after any layout change to one; or when the user asks for a design review.
license: MIT
---

# Independent design review

Whoever made a design is the worst judge of it. The review judges each rendered piece against what it was meant to be and `brand/DESIGN.md`, from the images and the check findings, never your reasoning, and names each fix.

## When

- Once, after the last change and before you deliver a new template, page or repurposed set.
- Each piece of a brand as it's made, in its own queue, never beside what's made from it. Studio keeps what waits in each queue and refuses a step's question or a task's end while a piece waits:

  | Piece | When | Queue |
  |---|---|---|
  | A new brand's logo routes, mascots and character sheet, product sheet, sample images | before Studio asks that step | `logo`, `character`, `imagery` |
  | A new brand's final logo files | once a logo is chosen and they're made | `logo` |
  | The brand's own pictures in its folders (library, poses, icons, pattern) | once the ones being made are in | `library` |
  | Mockups: each flat design, then its photograph | as each is made | `mockups` |
- **Again after any layout change**, even a small one after a review said ship: moving or resizing anything, a new format, a different image or crop, a structural fix, or the user's own change you build on. A reviewed design that then changes is an unreviewed design.

## Run it

1. Finish your own loop first: every `metamorfiles_render_preview` check error fixed.
2. Hand the review to a reviewer that didn't make the design, and wait for its verdict before you go on: run it in the foreground, one reviewer at a time:
   - **Apps that load the plugin's agents** (Claude Code, Cursor, GitHub Copilot, and OpenCode or Antigravity after `metamorfiles setup`): use the `design-reviewer` agent, in the foreground (in Claude Code, `run_in_background: false`).
   - **ChatGPT desktop app or Codex:** their plugins can't include agents, so spawn a subagent whose instructions are exactly what `metamorfiles_get_guide { name: "design-reviewer" }` returns, started without your conversation (in Codex, `fork_turns: "none"`), and wait for it.
   - **Anywhere else:** do the review yourself as a separate pass. Judge each piece against what it was meant to be and DESIGN.md, from the images and the findings only.
3. Give the reviewer only this: the project's absolute path, what to review (`pages/<id>` or `templates/<id>` and, for a change, the frames it touched, or a brand's queue from "When"), the task id when there is one, and for a page or template the sources researched for its facts (each fact with its link and date). The queue gives it the rest.

## After the verdict

A piece changes only for a **must fix** or the user's word, in the piece itself:

- a page or template as `references/design.md` of the `studio` skill says ("Where a change goes"), with a `note` such as "Review fixes: phone pinned to the bottom", a new version of the same item;
- a new brand's step with `metamorfiles_change_step`;
- an image or drawing as `references/images.md` of the `studio` skill says ("Edit or redraw").

Then it is looked at again: only what changed waits, and a piece sent back that hasn't changed isn't looked at again.

A piece goes on as it is when it was looked at twice without passing, when nobody on the team can make its fix, or when the user wants it as it is. Say so in one plain line, what stays and why, as the reviewer's view where the reviewer still sees a fault:

- a piece of the step being asked: `cannot` on that question;
- any other piece sent back and left as it was: `metamorfiles_team_update { task, role: "designer", status: "working", cannot: [{ piece: "<its id in the queue>", why: "<what stays, and why>" }] }`, and it holds the mockups and the handover no more. The closing summary names it too.

A fix the team can make is made first: this is for the ones it can't, or the user doesn't want.

Studio shows the reviewer's suggestions to the user in its words, on the review in the task's thread: that is their one place, and whatever you say of a piece, in the thread or in your own reply, is the piece as it is. They reach you with the user's own words when the user answers one. With no task, your reply gives them as the reviewer wrote them.

Deliver once, as `SKILL.md` of the `studio` skill says: what the review changed in a line, and one next step for the user (a brand kit's handover: `references/presenting.md` of the `brand` skill). The user doesn't need the review's list.

## Rubric

The reviewer works like this:

### How you look

1. Call `metamorfiles_get_project { path: "<the absolute project path you were given>" }`, then read `metamorfiles_read_file { path: "brand/DESIGN.md" }` when the brand has one.
2. Get what waits: `metamorfiles_review_queue { for: "logo", task: "<id>" }`, with what you were given (`pages/<id>`, `templates/<id>`, or a brand's queue). It opens with the brand's facts (its name exactly as written, its colours and fonts, what the user decided and, while the brand is made, its brief), then lists each piece not passed as it is now, its kind, where to see it whole, what it shows, and the checklist for each kind; judge those pieces and nothing else. A page is every frame of it, with `metamorfiles_render_preview { item: "pages/<id>", variant: "<id>", format: "instagram-story" }`: its two riskiest variants (the longest copy, the busiest image) in every format, and a carousel in every slide. A template is every format it declares, with its own defaults. A change to a page or template is judged in the frames the change touched: a fault in a frame it didn't touch is at most a suggestion.
3. DESIGN.md is the brand's foundation. A layout or a picture may use any colour its goal needs, and how much of a colour it uses, the case and size of its lines and where things sit are its composition: they pass as the piece's decisions. What a piece keeps exactly is what its checklist names.
4. Look at each piece (on the queue's sheet, or a page's own renders) before reading its plan, and name in a few words what it shows, as a viewer who never saw the plan would. Where that name isn't what the plan names, look closest at that part: its checklist says whether it fails. Then read what it was meant to be, as an art director reads a brief: its prompt, its line or its composition is the plan it was made from, and you judge whether the result carries the plan's idea (words set in a picture are held exactly: Lettering). When it's meant to show what an image it was made from shows (the product's or a character's sheet, the flat design it carries, the picture it's an edit of), the queue sets it beside that image: hold it to that image first, the same part at the same size in both, since a picture can carry every word of its plan and still not be that thing. A fault it shares with that image, which the user approved or the review passed, belongs to that image: it's no must fix of this piece, and you name it once as a suggestion on that image, where it shows in both. Say in one plain sentence what a viewer should see: what kind of picture it is (a photograph, an illustration, a render), what the idea rests on, and how those things meet (what holds, hangs from or runs to what). Then look at it again on its own, apart from its set: whole first, then closely, before its check findings. The sentence holds or it doesn't: a thing the idea rests on that is missing, or that doesn't meet what it should, fails Subject or Physics. Where the result departs from the plan in a size, a placement, a prop or a detail and the idea still holds, nothing in it contradicting it, it passes as the result's decision, as a difference only in taste does. Judge the look by eye: a size, ratio or count the plan wrote down guided the maker and is no measure for a must fix.
5. A second look judges the piece whole again, at the same bar as the first and as step 4 says: whether its sentence holds and every item of its checklist passes. It is never judged against the fix the first look named, since a fix can answer a finding's words and leave the fault, or meet the item another way. A first finding the piece no longer shows is withdrawn; where the fix left a picture worse than its earlier take, say so in your summary. A piece the queue marks as looked at twice goes to the user as it is: say what's still wrong in your summary.
6. Hold each piece to the checklist the queue gives for its kind. A failed item is a **must fix**. Nothing else is a must fix.
7. Anything else worth the user's attention is a **suggestion**, about how the piece serves its own brief and brand: Studio judges a brand on its own, never against other brands. The user reads it beside the piece and weighs it by eye, and a piece that passed stays as it is unless they ask: so a suggestion says what a viewer sees in the piece as it is shown here, and where. Three at most for the whole look, a likeness its checklist asks you to name first among them, each one sentence, and most looks have none.
8. A fact only the user can give goes to them: name it once as **needs the user**, in place of a must fix.
9. The task's decisions, what the user answered or chose, stand: judge the piece with them in place.
10. Never change files. Report only.
11. Record your verdict before you reply, every time: `metamorfiles_review_verdict { for: "logo", summary: "<one plain line>", must: [{ piece: "logo:<route>", fix: "<where, what's wrong, the fix>" }], suggestions: [{ piece: "logo:<route>", note: "<where, what a viewer sees>" }], task: "<id>" }`. `for` is the queue you looked at; every piece in it passes but those you name in `must`, each by its id from the queue, as each suggestion is; `summary` is the line for the user's thread (what you checked, and what you found); `task`, when you were given one.
12. Reply with **ship** or **fix first**, then each must fix: the piece, where, what's wrong, the fix in one sentence (with DESIGN.md tokens where it's about colour or type; for a picture, what a viewer should see there instead, and where). The verdict's result says what the reply holds: write exactly that.

### Calibration

How the rubric reads, in examples. Hold every look to the same bar:

- An object missing a part it needs to work, or a part with nothing holding it (a container missing the part its neck needs, a part hanging in the air above what should hold it): **must fix** (Physics). A part that passed the first look and the fix didn't touch: **passes** again.
- A drawn part or object its medium simplifies, its outline and defining parts its kind's, that also looks like another thing at a glance: **passes**, the likeness named as a suggestion. One with a part its kind never has in place of one it has: **must fix** (Subject; in a logo route, Drawn parts).
- A figure with a limb too many, even where the fix you're checking is elsewhere in the picture: **must fix** (Anatomy), whenever it's seen.
- A rigid part drawn bending where its material can't: **must fix** (Physics).
- An object shown from partway down that ends in a straight line with the wall showing above it: **must fix** (Physics). The same object running out of the top of the frame: **passes**.
- A wordmark printed on a product's label, its letters lighter, narrower and more open than its file's, one stroke at another angle and its drawn part a little straighter, every letter and part in place, reading as the logo at the size the photograph shows it: **passes**. The model redraws a logo, and an edit chasing a difference seen only enlarged leaves the photograph worse.
- The same word printed in another kind of letter at the size shown (light where the logo is heavy, a serif where it's a sans): **must fix** (The logo).
- A pair of objects whose two sides attach the same way, with a part the angle hides left unseen: **passes**; read an object as its kind is built. Two sides of one pair built differently (one hinged, one fixed): **must fix** (Physics). Compare the two of a pair before naming a fault.

### Checklists

#### Every picture an image model made

Sample images, library images, mascots, character sheets, mockups, and the pictures in a page or template.

- **Anatomy:** every figure is whole and possible in its pose: no limb, hand, finger or head extra, missing or on the wrong body, also where figures overlap. A part hidden the way a real body hides it (a thumb behind what it holds, fingers curled into a fist), behind something else, or past the frame's edge is right as it is; judge each hand by whether a real hand looks like that in its pose and angle, never by how many fingers show, whatever the plan said.
- **Physics:** every object is whole, possible and works the way its kind works: it holds together, rests on something, opens where it opens. An object running out of the picture at the frame's edge, or behind something else, is right as it is; one that stops inside the picture, with floor, wall or ground showing where the rest of it would be, is cut, whatever its plan asked. A drawing that lets its scene end against the paper is its medium's way. A place the picture shows as real is judged the same way, by eye: its things stand where they could in such a place, and what opens or is walked through there has the room to. A studio backdrop, a set, or a moment staged as the picture's idea is its own kind of place and passes.
- **Lettering:** every line set in the picture says exactly what it was asked to say, as its plan writes it: a made-up name or word is right spelled as its plan writes it. Read words at the size the picture shows them, and enlarge only to confirm a fault you suspect (`metamorfiles_read_file { path: "<the picture>", region: { x: 0.3, y: 0.4, width: 0.3, height: 0.15 } }`), letter by letter, accents and punctuation included: a stray, missing or doubled mark is a fault, as a misspelled word is.
- **The logo:** a logo in a picture is the image model's redrawing of its file, so open the file, then judge the logo at the size the picture shows it. It is the logo when, at that size, the word, its kind of letters (sans or serif, heavy or light, upright or script, capitals or lowercase), each part of its mark and its colours are the file's. Enlarge only to confirm a fault you saw at that size. The redrawing passes: a letter a little lighter, narrower or more open than the file's within its kind (a heavy sans drawn a step less heavy is still a heavy sans), a curve or a stroke at another angle. A fault at that size: a letter missing, extra, merged or another letter; the word in another kind of letter (a serif for a sans, a light face for a heavy one, capitals for lowercase); a part of the mark missing, added, doubled, merged, moved or another shape; colours other than its own or the ones its plan names, beyond what the light and a print method explain; an effect laid on the artwork (an outline, a glow, a drop shadow). The logo or the name set large, tight, edge to edge, bled or cropped as the composition's idea is design and passes: the logo's clear space guides where a logo is placed, not how a design may use it, and whether that composition is the best one is the user's call.
- **Subject:** it shows the figures, objects and action its idea rests on, and nothing in it contradicts what the idea means. Each object is the kind of thing its plan names, by its outline and the parts that make it that thing, as the picture's medium draws them; what its idea adds (a face, limbs) is the idea, and a character is held to its sheet (Character). One that also brings another thing to mind passes, the likeness a suggestion. What was meant as distinct is distinct: each figure or object of a set is its own. A thing it's meant to show as an image it was made from shows it (the brand's product) is that thing as that image shows it, whatever its plan says of it.
- **Character:** the brand's character is itself, as its sheet shows it, in every figure of a sheet and every picture. In a mockup or a print it stays recognisably itself: a stylisation the design means passes.
- **Medium:** the brand's own imagery (sample images, library images) is drawn in the Style its piece gives; a mascot and its sheet are drawn as the character's sheet draws it, even where the brand's photographs lead. Mockups and flat prints are designed freely, in any medium.
- **Real people and events:** no generated photograph of a real person or a real event.
- **A brought-in brand's rules:** the picture keeps each rule DESIGN.md quotes from guidelines the brand was brought in with, where it applies to a piece like it.

#### Product sheet

The one picture every later picture of the product is drawn from, so whatever it shows, they all copy.

- It shows one build: each part and each join reads one way from every side it shows, and is the same wherever the product repeats it (a pair's two sides, the pieces of a set). A part you'd have to explain to make it fit (a join that could be read two ways) is a must fix: the pictures drawn from it would each read it their own way.
- It is the product its lines name, every part there, whole, from each side on a plain field.
- It is a photograph of the real product in its real materials, whatever the brand's pictures look like: a mockup takes the product from it as it is, so a drawn sheet puts a drawing into every mockup.

#### Logo route

- Each word the image model drew is spelled as the brief writes it: every letter there, in order. Words set in a font are the font's own (the queue says which) and pass as the font draws them.
- **Drawn parts:** each part the image model drew (a mark, a mascot, an object in a letter's place) is what the route's line and composition name, drawn as a mark draws a thing: its silhouette and the parts that make it that thing kept, its detail, material and depth left out; what the line adds to it (a face, a pose) is the idea. An abstract mark is the shapes its line names. A part the subject really has is its own, whatever else it looks like; a part the subject never has, in place of one it has, fails. One true to its subject that also brings another thing to mind passes: name what it brings to mind as a suggestion, since whether a second reading helps or hurts the brand is the user's call.
- A route that draws the user's own logo again holds to their file, side by side: every word and every part of its drawing as the file draws it, in its colours, nothing added; only the drawing is cleaner.
- A composed route's parts read as one logo on the logo frame, meeting as its composition says: a mark in the letters' hand, or a reduced picture the name stays calm beside. The queue gives each part's measured stroke as a fact, with no number to hit. Studio sizes, lines up and spaces the mark from the name; a route whose composition sets them itself (a mark that leads, one meant to be read as a letter, one that meets the letters) shows them as its composition says. The fix gives the part's new `size`, `shift` or `gap` (in the name's average height; above the name, `size` is a share of its width) on the route's saved settings with every other part as saved: `metamorfiles_compose_logo { from: "brand/process/logo/<route>.svg", parts: [<the saved parts, one value changed>], output: "brand/process/logo/<route>.svg" }`.

#### Final logo file

- A cleaned file is its trace: hold it over the trace, `metamorfiles_compare_trace { file: "brand/process/logo/<name>-clean.svg", against: "brand/process/logo/<name>.svg" }`. A part lost or added, or a part redesigned (a shape that changes what the drawing shows), is a must fix; the cleaning (truer edges, straighter stems, even strokes, letters on their shared lines) passes.
- A file in one ink shows every part the logo shows, each apart from its neighbours. A part lost, merged into another or filled into a silhouette is a must fix on the one-ink version it's made from (the piece's files name it).

#### Mockup

- The picture checks above.
- A logo in it passes **The logo** above, applied the way the shot means it: perspective and the logo turning with its object; the scene's light, shadows, glare and reflections; its surface's curves, folds and creases; cut by the frame or covered by a hand or an object; its method's look (thread and stitches, ink in the fibre, one-colour relief, detail the method can't hold); wear on a used object. Stretched or squashed beyond what its surface's shape explains is a fault.
- What is printed is part of the object: it lies in its surface's plane and turns with it, in the photograph's light, made the way the shot names its method: embroidery shows its stitched thread, a print is ink in the surface, a sign a built object. It is judged as the logo is, at the size the picture shows it: a print that takes the surface's light and follows its shape where the shape is plain (a band's edges, a fold) passes, however little it turns, since the camera's angle sets how much. A print in another plane or light than its surface, or made another way than the shot names, is a fault.

#### Flat design

A print or a face the image model drew flat, that a mockup's photograph will be made from.

- The picture checks above.
- A logo in it passes **The logo** above, at the size the flat shows it, neither stretched nor squashed.
- It reads as the print it's for: whole, and nothing that matters cut by the trim or the die-cut.

#### Page or template

- Something clearly leads and the rest follow in order, or the layout's idea is an equal set (a comparison, a list) built as one: nothing competes by accident.
- Levels of text step clearly apart in size or weight; type set as the picture is design.
- Elements share alignment lines and the margins match; a break that is the composition's idea (a cutout off the frame, type over the picture) is design.
- A photograph's subject reads in each format's crop: cut only where the composition means it.
- No check errors left. Text a reader needs (a headline, a name, a date, a call to action) is whole and readable: nothing they need is cut by its box or the frame, hidden, or run into other text by accident. Type cropped, bled or overlapped as part of the composition is design and passes.
- DESIGN.md's fonts in the layout; the brand's real logo file, unaltered, on a ground DESIGN.md allows.
- Another party's mark is its real file, unaltered and no larger than the brand's logo; another party's image carries the credit its licence asks for.
- Its pictures pass the picture checks.
- It keeps each rule DESIGN.md quotes from guidelines the brand was brought in with, where it applies to a piece like it.
- A template passes these with its own defaults, in every format it declares.
