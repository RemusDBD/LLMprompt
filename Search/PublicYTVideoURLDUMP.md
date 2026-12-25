# Task: Fetch All Public Video URLs from a YouTube Channel (Oldest → Latest)

## Inputs (given by user)
- Channel URL: &lt;e.g. https://www.youtube.com/@{INPUT}/videos&gt;
- Channel Content ID: &lt;e.g. {INPUT}&gt;

## Procedure (follow exactly, minimize searching)

1. **Construct the auto-generated "Uploads" playlist ID** from the Content ID:
   - Take the Content ID, drop the leading `UC`, and prefix it with `UU`.
   - Example: `UC1234567890ABCDEFGHIJKL` → playlist ID `UU1234567890ABCDEFGHIJKL`
   - Playlist URL: `https://www.youtube.com/playlist?list=UUxxxxxxxxxxxxxxxxxxxxxx`

2. **Fetch the playlist page via a markdown-preserving proxy** (this keeps the
   `watch?v=` links intact, unlike raw page fetchers that strip them):
   - Open: `https://r.jina.ai/https://www.youtube.com/playlist?list=&lt;PLAYLIST_ID&gt;`
   - If that fails, retry without the proxy, then try the channel `/videos` URL.

3. **Extract every video entry**: each item has an index number, a
   `https://www.youtube.com/watch?v=&lt;VIDEO_ID&gt;` URL, and a title.
   - The playlist is ordered NEWEST → OLDEST.
   - Verify the count matches the "N videos" header. If N &gt; 100, paginate via
     the continuation/older-entries mechanism or fetch remaining pages.

4. **Reverse the order** so it runs OLDEST → LATEST.

5. **Output format** — numbered list, one per line:
   `N. https://www.youtube.com/watch?v=&lt;VIDEO_ID&gt; — &lt;video title&gt;`

## Rules
- Do NOT web-search for individual titles unless the playlist fetch fails.
- Do NOT invent video IDs; every URL must come from the fetched data.
- If the channel has hidden/private videos, note the discrepancy.
- State the total count at the end.
