# The chosen logo's final files

Read once the user has chosen a logo (`SKILL.md`, step 8): cleaning its traced files, the final files
in `brand/logos/`, and the mark alone.

## Cleaning

Clean each traced file of the chosen logo for the final files as soon as the user chooses it. Start
one `logo-cleaner` agent per file in the background and go on with the next step while it works (in Claude Code, the
Agent tool with `run_in_background: true`; in an app without the plugin's agents, a subagent whose
instructions are exactly what `metamorfiles_get_guide { name: "logo-cleaner" }` returns, started
without your conversation, which it doesn't need: in Codex, `fork_turns: "none"`), given the
project path, the traced file and what it is in one sentence. Each writes `<name>-clean.svg` beside its
trace and replies with its match against the drawing. Nothing the user is asked waits for it, and a
cleaner still at work ends with your run: before the final files, wait for every one you started.
A cleaner is done when it replies (in Claude Code, the notice that the background agent finished),
never when its file appears: the clean file appears with its first draft and changes until then.

## The final files

Make the final files in `brand/logos/` from the cleaned files, with the same tools and settings,
each with an `output` there. A cleaned drawing reaches it as one part:
`metamorfiles_compose_logo { layout: "stack", parts: [{ file: "<the cleaned .svg>" }], output: "brand/logos/logo.svg", background: "#f6f1ea" }`
(`metamorfiles_generate_image` never saves into `brand/logos/`). The other colours come from
`metamorfiles_make_logo_variant { file, output: "brand/logos/logo-reversed.svg", colors: { ... }, background: "#1f1a17" }`:
the reversed version is made here for the first time, the same way as the one colour, both from the
redrawn version's cleaned copy when the chosen logo has one (`drawn.md`, "Other versions of it"). Run
`metamorfiles_check_logo` on each. Give each tool the ground its file is made for as `background`,
and name each file for its version (`logo.svg` the primary, `logo-reversed.svg`, `logo-one-colour.svg`,
`mark.svg`): Studio lists every final file in DESIGN.md `logos` under that name, on that ground, and
the face the logo is set in in `fonts` with `logo: true`. Every colour the final files paint is one
of DESIGN.md's `colors`: one the drawing gave beyond the palette joins them, named for its job in
the logo (`metamorfiles_change_guide`, `references/design-md.md` of the `brand` skill).

The brand's mark is the chosen route's own mark (the file marked `mark: true` in the route's files),
or the mascot the user chose, in its cleaned file, when they asked for the mascot as the brand's icon.
Make it into `brand/logos/` from that file, with its versions like the others: Studio marks it as the
mark, since the kit's profile picture and site files are composed from it. A logo with neither has
none: Studio composes them from the main logo, and nothing is made or asked for it. Another the user asks for
later is made as a page.

## The mark alone

Last, compose the mark for the two shapes the kit hands over: a circle (`profile`), the profile
picture platforms crop to one and the phone's app icon, which keeps the circle's placement inside
its rounded corners; and a square (`icon`), the browser's icons, clear unless it names a ground. Studio places it by its ink, on the guidelines' Logo versions page. Where its shape asks
for another placement (a long wordmark fills less of a circle than a round mark; a logo with no ground
of its own may want the brand colour behind it), decide it from its shape and the brand's colours:
how much of the circle or square it fills, where it sits, its ground, or another version of it (the
reversed logo on a brand colour). Set what differs from Studio's placement as the mark's `profile`
and `icon`:
`metamorfiles_change_guide { changes: [{ do: "set", key: "logos.mark.profile", value: { size: 0.9, ground: "{colors.ink}", file: "logos/mark-reversed.svg" } }, { do: "set", key: "logos.mark.icon", value: { size: 1 } }] }`
(`size` is the share of the circle, from its centre to the mark's farthest point, or of the square,
its longer side, that the mark spans; above 1 it is cropped; `at` its centre). The kit's profile
picture and site files are exactly these.
