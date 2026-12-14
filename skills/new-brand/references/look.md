# Palette and type

Read this for the direction step of `SKILL.md`: each direction's palette and faces, taken from its
references and set in the brand's own words.

## Palettes

Each direction has a complete palette, not a swatch list:
- **Colours named from the brand's world**, each named so it reads as a
  colour, since the name travels into the guide and every later piece; the one the brand is known by
  first.
- **Differ in logic, not in hue.** Each palette's logic comes from its path's source: the place's
  own colours, the product's material, the category's habit reversed. Two palettes one tint apart
  are one direction.

## Type

- **Each direction names its faces and the job of each,** chosen as `fonts.md` says ("Choosing"),
  and the directions' faces differ. The logo's lettering is made on the logo step (the `logo` skill).
- **Set them in the brand's words,** the option's `sample`: a line from the brief or the brand's
  voice, in the language the brand writes in, so the faces are judged on what they will set.

## The option

With its references from `research.md`, a direction is one option. Each file is the path the tool
returned, as it returned it:

```
metamorfiles_change_step { step: "direction", changes: [{
  do: "option", id: "<direction>", title: "<its title>", recommended: true,
  line: "<the direction and why it fits this brand, for the user>",
  files: [
    { file: "brand/process/references/<project>/<n>.jpg", caption: "<the project> · <what to take from it>" },
    ...
  ],
  colors: [
    { name: "<colour>", hex: "#rrggbb" }, ...
  ],
  fonts: [
    { family: "<family>", role: "<its job>" },
    { family: "<family>", role: "<its job>" }
  ],
  sample: "<a line from the brief or the brand's voice>"
}] }
```

The user may ask for the palette of one direction with the type of another: make that mix the
option, note what came from where in the step's notes, and ask again.
