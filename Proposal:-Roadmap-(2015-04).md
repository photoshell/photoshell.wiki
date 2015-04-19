Current roadmap as I see it:

- [#155][i155] Decide on how the esarch / CLI actions work (the CLI in my mind is basically just our search syntax outside of a UI)
- [#122][i122] Decouple core logic from the UI (designing our internal methods to work based on the principles outlined in the previous step, eg. selection objects, selectors, etc.)
- [#53][i53], [#54][i54] Design keyboard shortcuts and touch interactions (more generally, define a system that maps certain keyboard / touch interactions to search/selection actions so that we don't have a bunch of random keyboard logic floating all over the code)
- [rawphoto#9][rawphotoi9] Make rawphoto a libraw wrapper (or whatever we decide to do there)

Once these things are done we can get back to making new features, but I think we shouldn't go too much farther without this restructure.

[i155]: https://github.com/photoshell/photoshell/issues/155
[i122]: https://github.com/photoshell/photoshell/issues/122
[i53]: https://github.com/photoshell/photoshell/issues/53
[i54]: https://github.com/photoshell/photoshell/issues/54
[rawphotoi9]: https://github.com/photoshell/rawphoto/issues/9