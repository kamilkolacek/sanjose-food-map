# Hella Good Food: Info

A video-game-style map of 20 classic, low-cost food spots in and around San Jose.

**Live map:** https://kamilkolacek.github.io/sanjose-food-map/

## Using the map

- Tap a pin to see a spot, with links for Google Maps directions and a YouTube search.
- Filter by cuisine with the chips; **Show all** clears the filter.
- Track places you've been. **Hide visited** removes them from view and **Reset progress** clears your list.
- Use the **♪ Play** button for music.

## Before you go

Spots were researched in November 2026. Hours and prices change, so check before you visit.

## Privacy and connectivity

Your visited list is saved only in your browser (`localStorage`). The page loads fonts and the Leaflet library from public CDNs, so it needs an internet connection.

## Editing

Change `src/data.js` or `src/template.html`, then run `python3 src/build.py` to rebuild `index.html`. See the [README](README.md) for the project layout.

## License

MIT. See [LICENSE](LICENSE).
