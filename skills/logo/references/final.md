# The chosen logo's final files

Read once the user has chosen a logo (`SKILL.md`, step 8). Studio makes the final files in
`brand/logos/` from the chosen route (the logo, the mark, their reversed and one-colour versions) and
makes them again as each cleaned file arrives. Two things are yours: the cleaning, and where the
mark sits in a circle and a square.

## Cleaning

Clean each traced file of the chosen logo as soon as the user chooses it. Start one `logo-cleaner`
agent per file in the background and go on with the next step while it works (in Claude Code, the
Agent tool with `run_in_background: true`; in an app without the plugin's agents, a subagent whose
instructions are exactly what `metamorfiles_get_guide { name: "logo-cleaner" }` returns, started
without your conversation, which it doesn't need: in Codex, `fork_turns: "none"`), given the
project path, the traced file and what it is in one sentence. Each writes `<name>-clean.svg` beside
its trace and replies with its match against the drawing. Nothing waits for it, but a cleaner still
at work ends with your run: hand the brand over only once every one you started has replied.

## The mark in a circle and a square

The kit hands the mark over in two shapes: a circle (`profile`), the profile picture platforms crop
to one and the phone's app icon, which keeps the circle's placement inside its rounded corners; and a
square (`icon`), the browser's icons, clear unless it names a ground. Studio places it by its ink.
Where its shape asks for another placement (a long wordmark fills less of a circle than a round mark;
a logo with no ground of its own may want the brand colour behind it), decide it from its shape and
the brand's colours: how much of the circle or square it fills, where it sits, its ground, or another
version of it (the reversed logo on a brand colour). Set only what differs from Studio's placement:
`metamorfiles_change_guide { changes: [{ do: "set", key: "logos.mark.profile", value: { ground: "{colors.ink}", file: "logos/mark-reversed.svg" } }, { do: "set", key: "logos.mark.icon", value: { size: 1 } }] }`
(`size` is the share of the circle, from its centre to the mark's farthest point, or of the square,
its longer side, that the mark spans; above 1 it is cropped; `at` its centre). The kit's profile
picture and site files are exactly these.
