# Checks

Studio measures every route's logo when it's given to the logo step, and again after every fix,
and says what it found in the result. Outside a new brand, measure a logo with
`metamorfiles_check_logo { file, ground: "<its ground's hex>", dark: "<the brand's dark hex>" }`, its ground and the brand's
dark colour. Act on what it reports; the look is the reviewer's (the `review` skill):

| It reports | Fix |
| --- | --- |
| `lostInOneColour`, with `merged` boxes | That part only works through colour. Before the choice it stays as it is; once chosen, that drawn file gets its one-ink version (`final.md`) |
| With `word`: the result says the model redrew some letters | Draw the part onto the word again, the prompt holding every letter as it is (`symbol.md`, "Compose it on the word") |
| `off`, letters moved off their line | Keep a move the route's composition means; set back one it doesn't |
| `boxes`, each piece's place | Where a `keep` box comes from (`drawn.md`, "Other versions of it") |
| Stroke weights of a lockup's parts | Facts for the reviewer, which its queue gives beside the route's composition: how close they sit is the composition's (`symbol.md`) |
