# proto-bar

The builder chrome from the EDLock prototypes, pulled out so any clickable prototype can
wear it: a dark, LTR bar over the stage with a screen picker, whatever pickers the job
needs, a review group on the right, and a hide button that collapses the whole thing to a
draggable corner pill.

Plus the review notes: pins dropped on the screen with a sentence each, saved to a file in
the repo so the agent reads them on "look at the notes", collected off the public link when
there is one.

Plus the **handoff** variation: the same bar for the version that goes to the developers.
The name is fixed and wears a Handoff mark, and the tail holds what a developer reaches
for — a Code menu with a prompt for their coding agent and downloads, every state, what
changed, and the implementation notes — with a pack for their agent built beside the page.

Nothing in it knows what project it is in. There is no router and no screen registry —
what goes in the slots is yours.

```bash
cd ~/dev/proto-bar && npm run dev      # the demos, port 4710: the review bar at /, the handoff bar at /handoff/
```

## Using it in a project

Copy `src/` (minus `main.tsx`, `demo.css` and `Example.tsx`) into the project, and for
the notes `vite-notes.ts` + `notes-sync.ts` beside `vite.config.ts` (or `next-notes.ts` +
`notes-sync.ts` in a Next app — see below). It needs **React 19** and **Tailwind v4** — the
tokens file is an `@theme` block, imported once after `@import "tailwindcss";`:

```css
@import "tailwindcss";
@import "./proto-bar/tokens.css";
```

Then compose a bar. `src/Example.tsx` is a whole one; the shape is:

```tsx
<BarFrame
  caption="Acme redesign"                       // hidden under 1600px
  lead={<Segments … />}                         // optional — a prototype switch, a logo
  leadCompact={<Segments … />}                  // what lead becomes on a phone
  primary={<BarSelect primary label="Screen" options={SCREENS} value={screen} onChange={setScreen} />}
  tail={<><ModeButton … /><ReadyMark ready={…} /></>}   // the review group, flush right
  onCollapsed={setCollapsed}
>
  <BarSelect label="Version" … />               // everything about what is on the stage
  <ViewportSwitch viewport={viewport} onViewport={setViewport} />
  <BarSelect label="State" … />
</BarFrame>
```

When `collapsed`, render `<CollapsedPill title={…} onExpand={…} />` instead, and wire `\`
with `useBarKeys({ "\\": () => setCollapsed(c => !c) })`. Bind a different key and pass it
as `hideKey` to both `BarFrame` and `CollapsedPill`, so their tooltips name it. Keys work
whatever language the keyboard is in. Put the screen in a `Stage` (desktop fills the
window, mobile is a real 390×844 frame) — or your own `flex-1 min-h-0 relative` box, so it
gives up the bar's second row when the bar wraps.

If the page has a sticky header of its own, give it `top: var(--proto-bar-h, 0px)`: the
bar keeps that variable at its own height, and 0px while it is hidden.

**State in the address.** `useUrlState(key, fallback, allowed)` is `useState` kept in the
query string, so a link opens the same screen, viewport and state. It touches only its own
key. `Example.tsx` keeps `screen`, `version`, `v`, `state` and `notes` there, and starts the
viewport on `mobile` when the link is opened on a phone.

### Notes

Three parts, all in `src/notes/`, and one dev-server plugin:

```ts
// vite.config.ts
import { notesFile } from "./vite-notes.ts";
plugins: [react(), tailwindcss(), notesFile()]          // writes notes.json in the repo
```

```tsx
const { notes, write, where } = useNotesStore();        // the whole file; { route } if not /__notes
const here = notes.filter(n => n.screen === screen && n.viewport === viewport);
const openHere = here.filter(n => !n.done);

// in the bar's tail
<NotesMenu notes={notes} here={openHere.length} hereAll={here.length}
  on={notesOn} onToggle={…} showDone={…} onShowDone={…} where={where} onJump={…} />

// over the stage
<Stage viewport={viewport} overlay={notesOn && (
  <NotesLayer notes={showDone ? here : openHere}
    where={{ screen, viewport, context: { version, state } }}
    onAdd={n => write([...notes, n])} onEdit={…} onToggle={…} onDelete={…} newId={newId} />
)}>
```

Wire `n` in `useBarKeys` to toggle the layer. `Example.tsx` has all of it, including the
jump back to where a note was written: set the screen, then pass the note's id as the
layer's `focus` and it scrolls the pin into view and opens it.

A note records the screen and viewport it was dropped on and shows only there; whatever
else you put in `context` (a version, a state) is written down for the jump and the list
but never hides a pin. A dialog that carries `data-note-scope="name"` gets its own notes,
measured against its own box and drawn only while it is open. Hold ⌥ to click through the
layer to the screen (`hint={false}` drops the reminder; phones never show it). Done notes
stay in the file, off the screen. The first note someone writes asks their name; it is
remembered in that browser and shown with the date on every note.

**Where notes go.** On the dev server, `notes.json` in the repo — commit it, it is the
record. On a deployed copy (`server.cjs`, a static server with a `/__notes` inbox that
survives redeploys on a `/data` volume), what reviewers do lands in the inbox, and the link
shows the deployed `notes.json` with the inbox laid over it. The dev server collects the
inbox the next time it runs, given `notesFile({ inbox: "https://…/__notes" })` — new notes,
edits, "done" and deletes alike — and the link keeps showing them until the next deploy
brings the repo file that has them. With no endpoint at all they live in the browser and
the panel says so, with Copy all as the way out. The rules are in `notes-sync.ts`.

**In a Next app**, the same endpoint is a route:

```ts
// app/api/notes/route.ts
import { notesRoute } from "@/proto-bar/next-notes";
export const { GET, POST } = notesRoute({ file: "notes.json", inbox: "https://…/api/notes" });
export const runtime = "nodejs";
export const dynamic = "force-dynamic";
```

Under `next dev` it writes the repo file; in production it is the inbox. Point the page at
it with `useNotesStore({ route: "/api/notes" })`, and name the file in the panel with
`<NotesMenu file="notes.json" …/>`.

**Dialogs in the app.** A modal dialog blocks every click on itself, so notes can't be
written on it, and it closes when you press the bar. `useNotesMode()` says when the notes
layer is up and `isChrome(target)` says a press landed on the chrome. Make the dialog
non-modal while notes are on, and don't let a chrome press count as "outside":

```tsx
const notes = useNotesMode();
<Dialog modal={!notes}>
  <DialogContent onInteractOutside={(e) => isChrome(e.detail.originalEvent.target) && e.preventDefault()}>
```

Dialogs rendered at the end of the page (most libraries do) are found wherever they are.

### Working the notes

- **A fix marks its note done in the same commit, and says so** — "Closes notes 3 and 5."
  Only a note that was actually built gets marked; a question, or anything not done yet,
  stays open.
- **Collecting the live inbox never deletes anything that holds a status.** Notes move
  into the repo; a mark the live link is still reading (a "ready" mark, say) must not be
  wiped by the collect. The inbox marks what it hands over rather than deleting it for
  this reason.

## Handoff

The bar for the version that goes to engineering. Same frame, two ends swapped:

- **Lead:** `<HandoffName />` — "HANDOFF  Shop admin v1.1". No version picker: every
  decision is closed.
- **Tail:** `<HandoffTail screen={screen} />` — Code, States, Changes (with a dot while
  this browser has not seen one), Implementation notes. The three pages open in one sheet
  beside the prototype, which stays live.

The **Code** menu, in the order a developer needs it: **Copy for your agent** (a prompt for
the screen on the page: get the pack, read AGENTS.md, then that screen's brief, then plan),
**Download** (this screen with its brief, pictures and source; its brief; its pictures; the
whole pack; all the notes), the screen's files and the shared ones (each opens on GitHub at
the commit the page was built from, with its path a click from the clipboard), and the whole
repo last. Each entry on **Changes** has its own Copy for your agent, for a developer who
built the last version: change only that, don't rebuild the screen.

`src/HandoffExample.tsx` is a whole one, at `/handoff/` in the demo.

### Adding it to a project

1. **Copy** `src/handoff/` beside the rest of `src/` (it uses `parts.tsx`, `chrome.ts` and
   `tokens.css`), and `vite-handoff.ts` + `handoff-pack.mts` beside `vite.config.ts`. If
   `src/` lands somewhere else, fix the one import at the top of each of those two files.
2. **Install** the build-time pieces: `npm i -D marked puppeteer-core`. Nothing ships to the
   page.
3. **Write `handoff.config.ts`** at the root (the demo's is the template): name, slug,
   version, the deployed `address`, the GitHub `repo` (leave it out to keep the source off
   GitHub — the pack carries it and the Code menu's files copy their path), `private: true` when the page
   sits behind a password (an agent can't fetch the pack, so Copy for your agent tells the developer to
   download Code › The whole pack instead of `curl`), and for every screen its `files`, the
   `notes` sections it carries and its `states`, each a query string that opens it. The
   prototype has to open any state from its address — `useUrlState` does that.
4. **Write the notes and changes** — `handoff/NOTES.md` (one `## Title {#id}` section per
   rule) and `handoff/CHANGES.md` (the comment at its top says how an entry is written).
   `PRODUCT.md` is optional: where it goes in the product and what to set up first.
5. **Wire the plugin:** `plugins: [react(), tailwindcss(), handoff(config)]`, and add
   `src/handoff/virtual.d.ts` to what TypeScript sees (it is, under `src/`).
6. **Compose the bar:** `lead={<HandoffName />}`, `tail={<HandoffTail screen={screen} open={open} />}`.
   `open(query)` opens a state in place; leave it out and a state's link loads its address.
   With `pages: true` every screen also has a page of its own at `<address><key>/`, with only
   its states, files, notes, changes and pack (see below).
7. **Build and pack:** `vite build && node handoff-pack.mts` (`npm run handoff` here). Pass
   `--dist` and `--base` when the build is not `dist` at `/`. Deploy `dist` as it is: the
   pack is static files beside the page.

Every file the config names is checked when the page builds and again when the pack does,
so a screen that moved stops the build rather than shipping a link to nothing.

### The pack

`handoff-pack.mts` writes beside the built handoff page `pack.zip`, `pack/` (the pieces the
Download list links to) and `llms.txt`, and adds a line to the page's HTML that sends an
agent fetching it to `llms.txt`, since the page needs JavaScript. Unzipped into
`.handoff/<slug>/` in the developer's repo, with a `.gitignore` that keeps it out of git and
out of their agent's searches:

| File | What it is |
|---|---|
| `AGENTS.md` (+ `CLAUDE.md`) | How to work from the folder; the screens; the rules that hold everywhere; what the prototype fakes |
| `screens/<key>.md` | One brief per screen: every state with its address and picture, the files to read, what they import, its rules |
| `shots/<key>/*.jpg` | A picture of every state, with the bar cropped off |
| `source/` | The screens' files and everything they import, minus `source.skip` |
| `changes/<id>.md` (+ `.diff`) | One brief per change: what changed, its impact, the files the commit that added it touched, and its diff |
| `PRODUCT.md`, `notes.md`, `changes.md`, `VERSION` | Where it goes; the notes whole; the changes whole; version and commit |

It is built from a commit and says so, so it refuses uncommitted files (`--dirty` to try
it). A file that looks like it holds a key stops it: the pack is as public as the page.
Pictures need a Chrome — set `HANDOFF_CHROME`, or
`npx @puppeteer/browsers install chrome-headless-shell@stable` in the project; it runs over a
pipe, so it ends with the script. `--no-shots` packs without them.

### A page per screen

`pages: true` in the config gives every screen its own short link, `/handoff/orders/`, for a
ticket about that screen alone. The page is the same built page: `handoff` (from
`src/handoff`) then holds only that screen, so the bar, the sheets, the prompts and the
downloads need no filter of their own. The host has to serve the handoff's page for every
address under it. The page at `/handoff/` still shows every screen.

- `pageScreen` is the screen the address names. `notFound` is the name when no screen has it:
  show "not found". `allPages` lists every page. A screen's `names` are other names it answers to.
- A state's query loses the part that names the screen: `/handoff/orders/?state=empty`.
- The pack beside it (`/handoff/orders/pack.zip`) holds only that screen: its brief, pictures and
  source, its sections of the notes, its changes. A change is for the screen its **Opens**
  opens, or for the ones a `- **Screens** orders, home` line names (`all` for every one).
- `PRODUCT.md` is cut the same way, by a section per screen (`## Orders {#orders}`). A screen
  with no section gets no `PRODUCT.md`.

`shots.phone: "v=mobile"` draws every state a second time in the phone frame, beside the first.

## What is in the box

| Piece | What it is |
|---|---|
| `BarFrame` | The header. Four slots — `lead`, `primary`, `children`, `tail` — then the hide button. Wraps rather than overflows; on a phone it is one row and a ⋯ tray. |
| `BarSelect` | A picker. Native `<select>` laid transparently over a label that is already as wide as its longest option, so the pick changing moves nothing. `primary` fills it; `sizeTo` sizes it to other lists it can switch to. |
| `Segments` / `Segment` | A segmented control for a choice small enough to show whole. `showLabel` says what it is for inside it. |
| `ViewportSwitch` | Desktop / mobile, on `Segments`. |
| `ModeButton` | A bordered toggle that is visibly on, for a builder page shown instead of a screen. Four hues so two in a row can be told apart. |
| `ReadyMark` | "Nothing open here" — a statement, not a control. Always present, lit green or faded back, so the bar's end never moves. |
| `Widest` | The width trick behind `BarSelect`: every possible label stacked invisibly under the live one. |
| `CollapsedPill` | The bar minimised: draggable, remembers where it was put, click reopens. |
| `Stage` | Everything under the bar: desktop fills, mobile is a 390×844 frame, on a phone the frame is the window. `overlay` is where the notes layer goes. |
| `NotesMenu` | The bar's notes control: a toggle with the open count, and the list of every note with a jump back to each. |
| `NotesLayer` | The pins, the composer, the ⌥ pass-through, the overlay scoping. |
| `useNotesStore` / `notesStore` | The whole file as state, and where it is being kept. `route` for a server elsewhere. |
| `vite-notes.ts` / `next-notes.ts` / `server.cjs` | The notes servers: Vite dev, a Next route (dev and deployed), a deployed static site. `notes-sync.ts` holds the rules they share. |
| `useNotesMode` / `isChrome` / `chrome` | For the app's own dialogs: is the notes layer up, and did a press land on the chrome. |
| `useUrlState` | `useState` kept in the query string, one key each. |
| `useBarKeys` | Single-key shortcuts, ignored while typing. |
| `usePhone` / `PHONE_PANEL` | The 640px line, as a hook and as the classes a menu panel wears to sit under the bar on a phone. |
| `trigger` / `triggerPrimary` / `iconBtn` | The three class strings every control is built from, for anything you add. |
| `HandoffName` / `HandoffTail` | The handoff bar's two ends: the fixed name with its mark, and Code, States, Changes and Implementation notes with the sheet they open in. From `src/handoff`. |
| `CodeMenu` / `Sheet` / `StatesList` / `ChangesList` / `NotesDoc` | The pieces `HandoffTail` is made of, for a tail arranged differently. |
| `vite-handoff.ts` / `handoff-pack.mts` / `handoff.config.ts` | The handoff's plugin (`virtual:handoff`), its pack builder, and the one file both read. |

## The rules it keeps

- **The bar does not move when the screen does.** Every control is `shrink-0` and every
  label that changes per screen sits on `Widest`. A control you put in the tail that
  carries a counter should reserve room for its widest count the same way.
- **It never runs off the window.** A row that does not fit wraps; the tail drops whole
  onto a second row and sits flush right. A bar that pushes the page wider scrolls the
  document sideways under the prototype, which is the one thing chrome must never do.
- **Builder chrome is not product.** `ui-*` tokens only, LTR whatever the stage is, never
  themed by the thing under it. Nothing the stage draws should be able to pass for the
  bar, or the other way round.
- **The pill stays where the button was.** Hide and show swap a 28px control in the same
  spot; nothing appears to jump.

## Not included, on purpose

The open-questions menu (answer an open question both ways from the bar, with replies
filed against it) and the saved-versions picker are EDLock's — each is wired to a screen
registry that would come along with it. They are what the `tail` slot is for. When one is
wanted a second time, that is the day to lift it out.

From the handoff: the rail of every flow down the side, a Restart key, and redrawing only
the pictures a change touched. Each belongs to the project it grew in; the pack draws every
state each time, which takes seconds at this size.
