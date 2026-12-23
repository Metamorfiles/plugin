# The chosen logo's final files

Read once the user has chosen a logo (`SKILL.md`, step 8). Studio makes the final files in
`brand/logos/` from the chosen route: the logo and its mark set for the kit, each in one colour and
reversed, and the name alone when the logo sets the name beside a drawn mark. It makes them again as
each file they come from changes. Two things are yours: the cleaning, and each drawn file in one ink.

## Cleaning

Clean each traced file of the chosen logo as soon as the user chooses it. Start one `logo-cleaner`
agent per file in the background and go on with the next step while it works (in Claude Code, the
Agent tool with `run_in_background: true`; in an app without the plugin's agents, a subagent whose
instructions are exactly what `metamorfiles_get_guide { name: "logo-cleaner" }` returns, started
without your conversation, which it doesn't need: in Codex, `fork_turns: "none"`), given the
project path, the traced file and what it is in one sentence. Each writes `<name>-clean.svg` beside
its trace and replies with its match against the drawing. Nothing waits for it, but a cleaner still
at work ends with your run: hand the brand over only once every one you started has replied.

## Each drawn file in one ink

The one-colour and reversed files show the logo in a single ink, so each drawn file of the chosen
logo (a logo drawn whole, a lockup's drawn part, the mark) needs a version of itself in one ink.
Studio recolours one itself when it measures that one colour loses nothing of it. Any other is listed
in the guide's `needs` (`metamorfiles_get_project`), and its one-ink files wait for it. Look at that
drawing and decide how it holds in one ink:

- **A recolour**, when cutting colours out keeps every part apart. A drawing of lines with coloured
  fills becomes line art, its line colour the ink and every fill cut out, so the ground shows through
  and keeps its details; a drawing of solid shapes becomes one solid shape with its inner details cut
  out. Map each colour as it appears in the file:
  `metamorfiles_make_logo_variant { file: "brand/process/logo/<file>.svg", output: "brand/process/logo/<file>-ink.svg", colors: { "<line colour>": "<the brand's darkest colour>", "<fill colour>": "knockout" } }`
- **A redraw**, when parts stay apart only through colour (a fill that meets its neighbour, details
  drawn on another colour): an edit of the drawing in one ink, traced. Its prompt says what changes
  and where, in place words (an outline cut between the features, a gap left open), and that
  everything else stays as the drawing has it:
  `metamorfiles_generate_image { prompt: "<what changes, where, and that the rest stays>", width: 1024, height: 1024, edit: true, references: ["brand/process/logo/<file>.svg"], folder: "brand/process/logo", name: "<file>-ink", trace: { colors: ["<the brand's darkest colour>"] } }`.
  It is a traced file of the chosen logo, so clean it like the others.

Give the logo step every version, each with the drawn file it stands for; Studio makes the final
files from them:
`metamorfiles_change_step { step: "logo", changes: [{ do: "versions", versions: [{ file: "brand/process/logo/<file>-ink.svg", of: "brand/process/logo/<file>.svg" }] }] }`

Once every cleaner has replied and nothing is owed, the final files wait for the reviewer in the
`logo` queue (the `review` skill); the mockups carry them, so no mockup starts before they've passed.
A must fix on a final file is made in what it comes from, the cleaned copy or the one-ink version, and
Studio makes the file again. When neither holds the fault, it goes on as the `review` skill's "After
the verdict" says.
