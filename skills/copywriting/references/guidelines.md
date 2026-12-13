# Writing the brand guideline

The examples come from Lumen Skincare, Studio's fictional example brand.

DESIGN.md is the brand's guideline, written the way a studio writes one for its client: for
whoever uses the brand (designers, staff, printers, partners) and for the agents that design with
it, who read it the same way. Its tokens are the values; its prose says what each one is and why.
The guideline pages print Overview, Imagery, Voice and Messaging as you write them.

## How it sounds

- The brand as it is, in the present tense: "Lumen is photographed in low morning light."
- Each colour, face and part by what it is and where it comes from: "Clay is the amber of the
  bottles, the colour people know Lumen by."
- Only what is true of every piece. A line in the guide binds everything made after it, so how
  much of a colour a piece uses, where things sit and what it leaves out stay that piece's
  decisions: "Clay is the amber of the bottles" is true of all of them, while "Clay only on
  headings" would hold back the shelf poster that should be all Clay.
- The look said as its register, how anything of the brand is set, coloured and lit, so it holds
  for any piece: "set plainly, like a label, in low morning light".
- Colours and type named by their tokens, so values stay in one place: `**Clay** {colors.clay}`.
- The brand's name is text wherever a sentence names it; only where the logo stands is it the logo.

## Each section

Write each section from the guide as it stands, one section per change
(`metamorfiles_change_guide`, `references/design-md.md` of the `brand` skill): its colours, faces,
logo versions and folders are already in its tokens, in the result of every change and in
`metamorfiles_get_project`. A section says what those values hold, so every sentence stays true of
the kit.

**Overview.** What the brand is, then how it looks and feels: its register and the light, colour,
finish and type that carry it, so a designer can give that look to any picture, object or page; then
one paragraph on the logo and the look: what each is and the idea behind it.

> A small skincare brand for people with a short morning routine. It reads like an honest label:
> every ingredient set plainly, warm stone and linen tones, the amber of its bottles the one strong
> colour, its photographs in low morning light.

**Colors.** A line on the palette as a whole, where its colours come from and the one the brand is
known by, then one line per colour: its name in bold and its token first, then what it is. Give
each colour a line, or its own clause when two share one.

> - **Clay** {colors.clay} is the amber of the bottles, the colour people know Lumen by.

**Typography.** Each face and what it is, in a sentence or two; each piece sets its own sizes and
case.

> **Fraunces**, a warm old-style serif, is Lumen when it speaks large. **Inter**, plain and even,
> sets everything read closely.

**Imagery.** The look every picture of the brand shares, as the imagery step's style block holds it
(`references/imagery.md` of the `new-brand` skill, "The style block"). What a picture shows is its
own, chosen for the piece it's made for, so the section describes how the pictures look and feel.

> Photographs in low morning light from the side, with long soft shadows, a shallow depth of field
> and a muted warm grade. Calm and unstaged.

**Voice.** A chart: [voice-chart.md](voice-chart.md).

**Messaging.** The brand described, ready to copy into a shop, a profile or an About page: in one
line, one sentence and one paragraph, then up to three key messages, a line each. Only facts from
the sources or the brief; the brand's own description word for word where it has one. No claims,
prices, awards or tagline: a tagline is a piece, made when the user asks.

> **One line:** Skincare for a short morning routine.

## What goes elsewhere

| It's about | It goes in |
|---|---|
| What the team supplied or decided, and what it still needs from the user | the handover message (`references/presenting.md` of the `brand` skill) |
| A rule from guidelines the brand was brought in with, quoted as theirs | Do's and Don'ts |
| A file's path | `logos` and `assets` |
