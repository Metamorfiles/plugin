# Research and direction

Read this for the brief and the direction step of `SKILL.md`: what is true of the business, what
its category looks like, three paths into it, and the directions their references become.

## Contents
- The subject, first
- The brief
- Touchpoints
- Material for ideas
- Three paths
- The reference hunt
- Directions

## The subject, first

Read everything the user gave about the brand itself before any reference: their own files, the
brief's "Where it is today" links, and any site, profile or handle in their words.

**Their files** are in the folder they work in and in `brand/sources/yours`. The folder may hold what
the brand is for (a game, a site's code, a product's documents), so look through it and open what tells
you what this is and how it looks: its README and notes, its own words and data, its screens and
pictures. Files about something else, and private ones (keys, accounts, people's records), stay closed.
Where a picture shows something real that the brand will show too (a product, a screen, a place, a
world), bring it in, `metamorfiles_write_file { path: "brand/sources/yours/<name>.png", from: "<absolute path>" }`,
so the brand's pictures are made from it (`images.md` of the `studio` skill, References).

**Their links:** open each with
`metamorfiles_look_at_page { url: "<the page>" }` (it spends the daily page budget, as collecting
references does) or a web fetch.
- **A person:** what they've made, the words they use about themselves, what they post and how their
  feed looks.
- **A business:** its offer and prices, its place, its reviews' phrases, its founders, one odd fact.
- **Behind a login or empty:** take what's public, never guess.

Never search for the brand or the person by name: a name finds namesakes, and what represents them is
theirs to give. With nothing given, build from their words and the category.

## The brief

`brand/process/brief.md` starts with the user's answers: they are theirs, never rewritten. Below
them Studio writes the team's research, which you send briefly, from the subject's files and pages, with
`metamorfiles_change_step { step: "direction", changes: [{ do: "research", facts, world, category, avoid, keep, touchpoints }] }`:
- **Facts** (only when the user gave files or pages): what its own places, products, features and
  people are called, as it writes them, the main ones with the file they're in: a piece that shows
  more of them (a menu, a price list, a map) takes the rest from that file; what it makes, for whom, where, at what price, the
  languages it speaks to its customers in, and anything true and specific: hours, process, tools,
  materials, founders, rituals, a word the customers use: three to five phrases from the subject's
  own files, pages or reviews, and one odd fact, each with its source, and for a page the date you read it ("(their
  menu page, 9 Oct)"): prices, hours and offers change. A line that only
  repeats the user's request isn't a fact.
- **World:** the place, when there is one: its signs, materials, colours and light, and two or three
  things only it has. An online business has a world instead: its customers' homes, their commute,
  their feed.
- **The category's codes:** the colours, symbols, type, imagery and voice its businesses share: the
  category in a line, what it always does and this brand avoids (`avoid`, one to three, knowingly:
  room to be different), and what it keeps because it earns trust or helps a customer (`keep`). A
  place has codes too: its tourist look comes in only when the idea changes it.

## Touchpoints

The objects and screens this business's customers really meet, moment by moment: finding it,
arriving or opening it, buying or signing up, using it, taking it home or receiving it, coming back.
They are the research's `touchpoints`, specific to this business, starting with every piece and
scene the brief's "What they asked for" names:

| Kind of business | Its touchpoints might be |
|---|---|
| A dog daycare | the collar tag, the pickup report card, the treat bag, the play room door, the booking message |
| An app | the store listing, the app icon, onboarding, a notification, the receipt email |
| A law firm | the proposal cover, the meeting room wall, the invoice, the email signature |
| A product | the pack, the shipping box, the insert card, the product page |
| A venue or event | the door, the ticket or wristband, the menu, the cup, the poster |

They decide what the kit shows the brand on (`mockups.md`) and which templates come first.

## Material for ideas

The research is the material ideas are made from. Places to look in it:

| Where | Look for |
|---|---|
| The name | its meaning, sound, letters, an accent, a word inside it |
| The craft | the material, the tool, the process, the mark it leaves |
| The place | its signs, streets, light, its own palette |
| The people | who runs it, who comes in |
| The moment | the hour, the ritual, the season, the queue |
| A reversal | the category's habit, and its considered opposite |

## Three paths

The research ends with three paths: three ways into the brand, so each search looks for
something different. They differ in feel: in register (vernacular,
heritage, minimal, loud, hand-made, character-led, editorial, material), in how the mark is made and
in what the imagery is. Once the brief's research is written, and before any search, record them
with Studio, which shows them under the brief and starts the directions from them: each with its
name, the feel it gives the brand and which of the category's codes it avoids or keeps, and the
plain words to search for it:
`metamorfiles_change_step { step: "direction", changes: [{ do: "paths", paths: [{ name: "<the path's name>", line: "<the feel it gives the brand; the code it avoids or keeps>", search: "<the plain words to search for it>" }, ...] }] }`,
all three at once. Studio collects references only for the paths it holds.

A path is a guess the research tests: one that finds nothing good changes or gives way to a better
one the references show, recorded again with all three.

## The reference hunt

Designers start from the best of what exists, the way they browse it, one hunt for each path:
- **Search** Studio's index of the design press (BP&O's reviews, logos and collections, Identity
  Designed) with `metamorfiles_search_references { query: "<the kind of business> <the kind of work>" }`, in plain words: the
  kind of business, the kind of work (packaging, mascot, lettering, signage, menu), a colour, a type
  style or a place. It answers in words and downloads nothing: the best matches, each with what its
  site files it under (its industry, colours, typefaces, kind of work) and its pictures numbered (2.4
  is project 2's fourth) with what each shows. A search that finds nothing lists the words to use
  instead.
- **Choose from the words:** the projects whose filings and pictures fit the path, genuinely good
  whatever their category, then about six pictures across them chosen by what each shows (the
  lettering or logo, a pack or object, the colour, the imagery, the brand in use), so the moodboard
  shows a whole brand. Keep them with the path's name:
  `metamorfiles_collect_references { pictures: ["2.4", "3.1"], path: "<the path's name>" }`. Only those
  are downloaded, and it returns them on one sheet: look at it, and swap any picture that doesn't
  serve the path for another from the list.
- **The work the user loves** (the brief's "Work they love") comes first, with no path: it is their
  taste. Look at the links they gave, and the work they named once found by its name on the web, with
  `metamorfiles_look_at_references { links: [...] }`, which shows each project's pictures small and
  numbered without keeping any; keep the ones that serve a path the same way. When a page shows
  nothing of a work, look for the work on another page: their taste is what the directions build
  on, so it reaches them as pictures, not only as a note. A project a search lists without its
  pictures is looked at the same way.
- `metamorfiles_look_at_page { url: "https://..." }` shows a single page when you need to read one
  more closely, such as a type specimen or the business's own website.

The open web is as good a source as the index: when the index is thin for a path (few projects of
its kind, or none genuinely good), search the web with your own web search, in the path's plain
words with "branding" or "case study" (the Dieline for packaging, Brand New, the studios' own
sites), choose three real, credited projects with their images on the page, and look at them the
same way. A link on a site Studio won't open is skipped, and the result says so; never try that
site again and never ask the user about it.

Each link looked at outside the index opens a page from the project's daily page budget; searches and
the index's projects spend none. The tool reports what's left.

## Directions

Each path that holds up becomes a direction, the references showing what it really is, and the best of any
path may serve another; each is one option of the direction step, with its palette and faces from
`look.md`. A direction is the brand's look and feel: one feeling a reference set agrees on, carried by
a register, how the brand's own pages, objects and pictures are set, coloured and lit and how it
speaks (each identity in `library/` names its own under Register). Every later picture, object and page
takes the register on around its own subject from the business, so say it as a way of setting things any of them can take:
- **Title:** the direction's name, in a few words.
- **Line:** what meeting this brand feels like, said as its register and why it fits the brief, and
  where it takes a risk.
- **Files:** the six or so references kept for it, by attribute (a logo, type, imagery, a layout,
  an application), so the direction shows the whole brand.
- **Captions:** the project, then what to take from it: "Harbour Study · a loose, confident script as the
  hero". What to take is a principle, never the look to copy.
