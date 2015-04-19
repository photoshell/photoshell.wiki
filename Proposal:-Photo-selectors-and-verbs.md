As part of the search-centric UI proposal, I'd like to come up with a system of "verbs" and "selectors". Selectors may be chained (via the usual conjunctions), and executed to return a selection containing all matching photos. Verbs can be used to perform some action against the resulting selector.

Note that this isn't really a syntax proposal; internally we want to design the methods that do these actions to take selector/selection objects (which are possibly the same thing, one's just been executed already?) anyways, so the syntax could just be "give them access to a Python REPL and let them call internal functions" or it could be designing our own simple query language. This is more about the idea of the thing rather than the specific syntax. I'm using a simple made-up syntax here just for the sake of having an easy way to lay things out.

## Selecting vs. Searching

The terminology is a bit confusing here: "Selection" does not map to "highlighted in the UI", but instead means "shown in the UI (highlighted or no)" or "search results". This will make more sense from the user perspective (where they'll be using a separate `SEARCH` and `SELECT` (or `HIGHLIGHT`?) verb to do each action). The scope of the search (all photos vs within the current selection) is a matter for a selector (eg. `in:current`), the actual behavior (show as search results vs. show highlighted) is determined by the verb (`SEARCH` vs. `SELECT` or `HIGHLIGHT`).

Alternatively: Maybe we don't have any concept of "highlighting" a few photos. Maybe whatever action you perform is _always_ performed on the entire search. If you want something smaller (eg. a single photo) you can "drill down" into the search by performing a sub-search. The previous searches could be put on a stack and when you've finished you could either start over (destroying the stack) or go back up the stack as needed. Eg. you might search for `tag:backpacking`, decide you like the first photo, do a subsearch for `current[0]`, do some action (tagging, editing, etc.), then `exit` or `pop` to get back to the previous search where you could select more photos, etc.

## Verbs

- `SEARCH selector` — Executes the selector(s) and returns a selection (shows the photos in the current UI view if the UI is open)
- `SELECT [selector]` — Selects a subset of the current photos (highlights them in the UI?). This is probably a shortcut for a search that includes some tag (eg. `SEARCH in:selection ...`). Selects the entire search 
- `DELETE [selection]` — Deletes the given selection from the library / disk
- `REMOVE [selection]` — Removes the given selection from the library
- `EDIT [selection]` — Opens the editor in the UI (or creates some sort of batch edit object in the CLI)
- `VIEW [selection]` — Opens the viewer in the UI. If a single photo is selected, make it full, otherwise, show the grid (scaled to some reasonable default)
- [`DEBUG [selection]`][i149] — Dump debug information related to the current photos

We could also have some UI / context specific verbs that don't do anything in the CLI:

- `ZOOM [±X/FULL] [selection]` — zoom in or out in the viewer
- `SPLIT [SELECTION]` — Split view between several photos
- ... etc.

## Selectors

Some selectors (and any arguments they take):

- Tag `string`
- Before `datetime` (possibly combined with `after` into one `datetime` selector?)
- After `datetime`
- Exif `string`
- Metadata `string` (searches all raw metadata; gives us a way to construct searches on things that don't really have support)

[i149]: https://github.com/photoshell/photoshell/issues/149
