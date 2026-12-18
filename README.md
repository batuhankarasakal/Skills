# Batu's skills

My agent skills for design and building software.

## Skills

- [ui-casing](skills/ui-casing/SKILL.md): keeps the letter case of UI text consistent. Finds the casing rule for each role (buttons, titles, tabs, labels…), writes it into the repo so every future change follows it, and fixes the strings that break it. [Demo](https://itsbatu.com/skills/ui-casing/)
- [line-illustrations](skills/line-illustrations/SKILL.md): draws Linear-style isometric line art, one recognizable object per item. The agent writes each drawing as a few parts with thickness and height; a zero-dependency renderer turns them into clean SVG for light and dark that draws itself like a technical drawing. [Demo](https://itsbatu.com/skills/line-illustrations/)
- [text-motion](skills/text-motion/SKILL.md): makes text that changes feel crafted. Only the digits that change roll, with tabular figures so the width never jitters; hero words slide out of their slots; streamed AI replies fade in word by word without jumping back; IDs decode. A zero-dependency runtime (roll, swap, stream, scramble) plus a checker that finds the classic janks in a codebase. [Demo](https://itsbatu.com/skills/text-motion/)
- [perceived-speed](skills/perceived-speed/SKILL.md): makes a product feel fast without making the server faster. Skeletons in the exact final shape, with one soft sheen, hand off to their content line by line with no layout shift; a thin-arc spinner waits 300 ms and then stays 500 ms, so it never flashes; likes pop and roll only the changed digit, and deflate and roll back gently if the server says no; routes keep the old page until the new one is ready; images come into focus out of a colored placeholder; progress springs forward and never goes back. A zero-dependency runtime (handoff, delayedSpinner, spinner, optimistic, pop, tally, swapWhenReady, revealImage, progress) plus a checker that finds the problems in a codebase and measures real CLS and LCP in headless Chrome. [Demo](https://itsbatu.com/skills/perceived-speed/)
- [surface-morph](skills/surface-morph/SKILL.md): makes surfaces open from where they came from and close back into it. Menus and popovers scale from the point nearest their trigger; dialogs grow out of the button that opened them; cards morph into their detail and collapse back; a one-line composer opens in place. Durations by distance, faster exits, reversal mid-flight, focus and reduced motion handled. A zero-dependency runtime (openFrom, morph, growInPlace, viewMorph) plus a checker that finds the classic janks in a codebase. [Demo](https://itsbatu.com/skills/surface-morph/)
- [interaction-states](skills/interaction-states/SKILL.md): makes every control answer the user at every moment. Hover only where a pointer can hover, a press that sinks in 100 ms and springs back, one focus ring that grows out of the edge, disabled controls that explain why, loading buttons that keep their width and morph into a check, toggles that pop once, copy buttons that say Copied without a jump, deletes that ask twice, and errors that shake once next to the field. A zero-dependency runtime (pending, status, press, invalid, toggle, confirm) with a CSS file, plus a checker that finds removed focus rings, sticky hovers, clickable divs, small targets and unguarded submits. [Demo](https://itsbatu.com/skills/interaction-states/)
- [list-motion](skills/list-motion/SKILL.md): makes lists and grids that change without jumping. New rows arrive as the rest make room; removed rows fade, then their gap closes; sorts and filters glide every row to its new place (FLIP) and stay smooth when interrupted; dragged rows lift while siblings part, with a full keyboard path; feeds keep the reader's place with a "3 new" pill. A zero-dependency runtime (flip, enter, exit, keepScroll, reorder) plus a checker that finds the classic janks in a codebase. [Demo](https://itsbatu.com/skills/list-motion/)
- [toast-stack](skills/toast-stack/SKILL.md): makes notifications and toasts feel crafted. New toasts slide in while older ones stack behind, scaled and offset, three at most; hovering or focusing fans the stack out; timers scale with the text, only run while a toast can be read and pause on hover, focus and a hidden tab; a promise toast morphs from loading to success in place; destructive actions happen at once with an Undo toast; repeats merge into a ×3 count; swipe to dismiss toward the stack's edge; polite and assertive live regions, a hotkey to the stack, no stolen focus, no layout shift, reduced motion. A zero-dependency runtime (toast, promise, undoable, dismiss, createToaster) with a CSS file, plus a checker that finds toasts without a live region, timers that don't pause, confirm dialogs for reversible actions, stolen focus, unlimited stacks and toasts in loops. [Demo](https://itsbatu.com/skills/toast-stack/)
- [drag-physics](skills/drag-physics/SKILL.md): makes anything you drag follow the finger 1:1 and let go with physics. Bottom sheets snap to peek, half or full by projected momentum and close on a flick; cards and toasts swipe away while they fade; list rows reveal their actions and commit past a threshold with a tick of resistance; pull to refresh holds while it loads; a floating video is thrown into the nearest corner. Releases leave at the finger's speed on a critically damped spring, limits rubber-band, and everything can be caught mid-flight, with a keyboard path for every gesture. A zero-dependency runtime (sheet, swipe, swipeActions, pull, throwable) with a CSS file, plus a checker that finds touch and mouse listeners, missing touch-action, top/left drags, distance-only releases and missing pointer capture. [Demo](https://itsbatu.com/skills/drag-physics/)
- [hover-intent](skills/hover-intent/SKILL.md): makes menus, tooltips and hover cards read what the pointer means. Submenus and mega menus open when the pointer slows down, not after a fixed delay, and hold through the safe triangle while it cuts toward them; tooltips wait once, then slide between buttons with no delay; hover cards stay open on the way in; links prefetch on intent and pointerdown. Touch never opens hover UI, the keyboard reaches all of it. A zero-dependency runtime (menuAim, tooltips, hoverCard, prefetchOnIntent) with velocity tracking and the triangle geometry, plus a checker that finds submenus with no aim, tooltips with no group, hover-only content and title tooltips. [Demo](https://itsbatu.com/skills/hover-intent/)
- [dimensional-icons](skills/dimensional-icons/SKILL.md): makes a consistent set of Airbnb-style 3D icons with an image model and brings them to life. One prompt template for the miniature, emoji-like icon language, one approved style anchor passed as a reference to every later icon, and a zero-dependency cutout that turns the white background into clean alpha (no halo on dark) and lines every icon up at the same size. A `<dim-icon>` web component plays the actions measured from Airbnb's tab icons (press, float, rattle, hop, rock) with a highlight sweep and a contact shadow, respects reduced motion, and can play an image-to-video clip for richer motion. Includes a generator for your own OpenAI or Gemini key and a checker. [Demo](https://itsbatu.com/skills/dimensional-icons/)
- [table-behaviors](skills/table-behaviors/SKILL.md): makes data tables behave like a crafted product instead of a default `<table>`. Sticky header and pinned column with a shadow only once rows are under them, sorting that cycles ascending, descending and none with aria-sort while rows glide and the arrow rotates, columns that resize with a live guide, autofit and persist, shift-click ranges with an indeterminate select-all and a bulk bar whose count rolls, row actions that are always visible on touch, rows that open on click without swallowing their buttons or a text selection, a keyboard grid with one focus ring that follows the cell, inline edits that don't move the layout, expandable rows, density without a jump, and loading, empty, error and refetch states that never blank the table. A zero-dependency runtime (table, sortable, resizable, selectable, grid, rowClick, expand, density, refetch) with a CSS file, plus a checker that finds div tables, missing aria-sort, misaligned numbers, hover-only actions, see-through sticky headers and tables that blank on refetch. [Demo](https://itsbatu.com/skills/table-behaviors/)

## Add a skill

1. Create `skills/your-skill-name/` using lowercase letters and hyphens.
2. Copy [the skill template](templates/SKILL.md.example) into that folder as `SKILL.md`.
3. Replace every placeholder with your own instructions.
4. Optionally copy [the Codex metadata template](templates/openai.yaml.example) to `agents/openai.yaml` inside the skill folder.
5. Add a link and short description to the Skills section above.

```text
skills/
  your-skill-name/
    SKILL.md
    agents/
      openai.yaml       Optional Codex display metadata
    references/        Optional detailed guidance
    scripts/           Optional executable helpers
    assets/            Optional output resources
```

Start with `SKILL.md` alone. Add supporting files only when the skill needs them, and link to them from its instructions.

Read [AGENTS.md](AGENTS.md) for authoring conventions. Templates live outside `skills/` so they are not offered as installable skills.

## Install

```bash
npx skills add batuhankarasakal/Skills
```

To install a particular skill:

```bash
npx skills add batuhankarasakal/Skills --skill ui-casing
```

For Codex, invoke an installed skill with `$your-skill-name`. For Claude Code, use `/your-skill-name`.

### Claude Code plugin

```text
/plugin marketplace add batuhankarasakal/Skills
/plugin install batu-skills@batu-skills
```

## Inspiration

The repository organization is inspired by [Jakub Krehel's skills](https://github.com/jakubkrehel/skills). His skill content is not included here. The skills published here will be my own.

## License

[MIT](LICENSE).
