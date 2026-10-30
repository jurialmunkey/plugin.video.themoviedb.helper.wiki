## Currently Watching

`sync_currentlywatching` combines next-to-watch entries and paused playback in a
single list, ordered by activity with the normal sync-list pagination.

List titles combine **Currently Watching** with the localized type: **Movies**
for `type=movie`, **Episodes** for `type=tv`, and **Combined** for `type=both`.
Mixed directory menus use the same type suffixes; type-specific menus use
**Currently Watching**, following the standard directory-label behavior.

```text
plugin://plugin.video.themoviedb.helper?info=sync_currentlywatching&type=movie
```

For `type=movie`, the list combines [Your Next Movies](Lists-Sync-Next-Movies)
collection recommendations with partially watched movies. Playback progress must
be greater than zero and less than 100 percent. A movie appears once; when both
sources contain it, the collection recommendation and its collection watch
activity take precedence. Other paused movies use their pause timestamps.
Collection recommendations retain their collection properties and **Drop
collection** context action. Dropping hides the collection recommendation; a
separately paused movie can still appear as an in-progress movie.

For `type=tv`, the existing next-episode and paused-episode combination is used.
For `type=both`, the list combines those TV entries with paused movies only.
It does not include Your Next Movies or read the collection index.
