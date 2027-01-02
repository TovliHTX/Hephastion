# Hephaestion

A browser-based wiki for the Continent of Alerion. Read online or keep a complete offline copy.

[Open the latest QA-approved reader](https://hephastion.creativechameleon9.chatgpt.site).
Anyone with this link can read it in a browser. Refresh the page to pick up a
new build. The working reader can advance between downloadable releases.

## Alpha v0.5a · Acadia, Thornmark and Wraithtown

[Download the offline reader](https://raw.githubusercontent.com/TovliHTX/Hephaestion/v0.5a/downloads/Hephaestion-Reader-Alpha-v0.5a.zip)
· [Release notes](https://github.com/TovliHTX/Hephaestion/releases/tag/v0.5a)
· [Reader in this repository](releases/v0.5a/Hephaestion.html)

Extract the ZIP and open `Hephaestion.html` in a browser. The single file
contains the articles, illustrations, map and timeline. It works without
a server or internet connection. Keep the ZIP for this exact edition.

### Follow the southern succession

Start with the [Kingdom of Acadia](https://hephastion.creativechameleon9.chatgpt.site/#article/aca-kingdom-of-acadia).
Read about **Gareth III**, then compare the claims to his crown and follow the
First War of Three Crowns in the **Book of Time**. For a view from the coast,
look up **Aldwin Blackwater** and the Free City of Wraithtown.

The **World Codex** now has 343 articles. This edition adds six entries on
the southern realms, the city of Acadia and its bay, plus 31 biographies
and 13 events. The **Book of Time** has 40 dated and two undated entries.

### Explore the map

All 56 places and features on the [map of Alerion](src/artwork/mistmere-map.webp)
now open full articles. Select a name on the map, then the title in the
details pane. **Location map** on the article takes you back to that feature.

- Follow the **Sindar River** from the Pellaspont fork to Shipbreaker Bay.
  Search for **Upper Sindar**, **Middle Sindar** or **Lower Sindar** to find
  the river article. **Sindar** also has a separate entry for the town.
- Open **…** and choose **Wards and satrapies** to explore the five
  Imperial provinces. The **Southwestern Coast** lists Marra as the seat
  of Lord Satrap Corvane. Castle Artiem commands the naval harbour opposite.
- Switch to **Natural features** to find the Great Eastern Forest, or
  look under **World Codex → Geography → Forests**. Waterways and mountain
  ranges remain visible in both map views.

- Zoom with the wheel or a pinch. Drag or swipe to pan. With the map focused,
  use **+** and **−** to zoom, the arrow keys to pan and **0** to fit the continent.
- Zoom in for smaller settlements and landmarks. Both the Southern Wall and
  the Pellaspont River have two labels along their length. Each pair opens
  a single entry.

### More to explore

- In the **Book of Time**, select **History (eras)** to find early
  Mistmere history, including
  The First Moorings and The Encroachment.
- **Continent of Alerion** alternates between the animated capital scenes
  of Mistmere and Pella when you return home. Both respect reduced motion.

### Previous readers

[Alpha v0.45](https://github.com/TovliHTX/Hephaestion/releases/tag/v0.45)
linked all 56 map destinations to articles and added the Imperial satrapies.
[Alpha v0.4c](https://github.com/TovliHTX/Hephaestion/releases/tag/v0.4c)
introduced the Imperial map and restored early Mistmere history.
[Alpha v0.4b](https://github.com/TovliHTX/Hephaestion/releases/tag/v0.4b)
introduced the Holy Pellaspont Empire and the Pella panorama.
[Alpha v0.3b](https://github.com/TovliHTX/Hephaestion/releases/tag/v0.3b)
introduced the interactive Mistmere map.
[Alpha v0.3](https://github.com/TovliHTX/Hephaestion/releases/tag/v0.3)
introduced the Mistmere collection.
[Alpha v0.25](https://github.com/TovliHTX/Hephaestion/releases/tag/v0.25)
introduced the illustrated continent.

## Development samples

The [repository-root reader](Hephaestion.html) and the examples below use
non-canon sample content for development and testing. For the full Alerion
reader, use [releases/v0.5a/Hephaestion.html](releases/v0.5a/Hephaestion.html).

### Capital scenes and faction articles

Each visit to the homepage draws one of eight animated scenes at random.
Reload or return home to see another. The reader avoids consecutive repeats
within a tab when session storage is available. The scene stays in place while
you browse the homepage or switch between **Light** and **Dark**.

The scenes show Mistmere, Pella, Valdris, Karak Karandrim, Port Miraleth,
the City of Acadia, Wraithtown and Thornspire Keep. The background loops
automatically on the homepage. It rests while the tab is hidden and stays
still when the device requests reduced motion.

The reader includes eight illustrated faction themes and sixteen linked samples. Search for
any place or character below, or browse **Location** and **Character** in the
World Codex. Each sample links to its companion article.

| Faction | Location | Character | Artwork |
| --- | --- | --- | --- |
| Mistmere Dominion | Mistmere | Vaelen Stormward | A lamplit library table |
| Holy Pellaspont Empire | Pella | Saint Lysander | Crimson sunburst banners |
| Trade Republic of Valdris | Valdris | Ilyas Fenmar | A sextant, coins and a chart |
| Principality of Thornmark | Thornspire Keep | Aldric Redhand | Chain-hung banners in a highland hall |
| Duchy of Acadia | City of Acadia | Caelen Valdrassis | A court seal and wheat at a scribe’s desk |
| Free City of Wraithtown | Hall of Exchanges | Helena Valdris | A mask, contract and salt on a councillor’s desk |
| Solmarine Sultanate | Port Miraleth | Nura Wind-Rider | Salt crystals and a letter of marque in a desert tent |
| Dwarven holds of Karaz Grundil | Karak Karandrim | Torin the First King | A stone tablet, hammer and chisel beside a forge |

The illustration sets the palette for the whole page in both modes. Article
titles sit over shaded artwork on wide screens. On smaller screens, the scene
fades into the title panel so the illustration and text stay readable.

### Exploring the reader

The following examples use the [development sample reader](Hephaestion.html).
Choose a **World Codex** category to see its featured entries, then select that category’s
heading to browse its full listing. Select **World Codex** to browse all categories. Use the local filter
to narrow the listing by title. Browser Back restores the filter, open groups,
and focus on the originating article link.
In the reader, **Geography** groups recognized feature types under **Oceans and Seas**,
**Lakes and Rivers**, **Landmarks**, **Mountains**, **Forests**, and **Swamps & Wetlands**. Articles without a
recognized type stay under Geography. Maps with linked geographic features use the Geography layer.
**Browse all Events** includes Event articles filed under History. The nested **Events**
list shows entries filed there. **Browse all Groups** lists all groups, and the **Faction** directory
shows affiliated groups under their factions.
**At a glance** links to approved Geography, Faction, and Character articles.
Click **Search** or press Enter in the header search field to find articles by title or alternate
name. Exact titles appear first. Results show an excerpt when available, and
the article type filter narrows the list. The setting title glows on hover or
keyboard focus. Select it to return home.
Use the header's **Light / Dark** switch to change the reading theme.
Hephaestion remembers the choice when the browser allows local file storage.

Try **Iona Vale** under **People** to follow the non-canon beacon survey
through linked character, location, faction, profession, and event articles.

## Authoring and publishing

Open [author.html](author.html) for the internal tools. It starts with the
larger sample workspace. Use **Article types**, **New article**, or
**Configure map** to edit it. **Apply changes** updates the open workspace.

Use **Save author copy** to download an editable snapshot for your next
session. Keep that snapshot or export JSON for backup. **Publish reader
copy** downloads a separate HTML file for reading and sharing. Both editions
work offline.

New articles start as drafts. Change the **Publication status** to Approved
to include an article in a reader copy. Reader copies exclude Draft and
Restricted entries, links and map pins targeting those entries, and all
editorial sources and private notes. Older articles without editorial
metadata retain their existing reader visibility. Each article can also
have a World Codex category and a **Feature on homepage** flag for that
category. The standalone Featured Articles widget shows up to three approved
articles marked **Feature on homepage**.

Use **Review removal** on an article before retiring it. The review lists
the articles, reference fields, and map pins that would be affected.
Confirming removes those references from the open workspace. Existing saved
copies stay available.

**Preview registry JSON** opens a local character file for review without
adding any articles. The preview preserves source IDs and flags duplicate
names, missing IDs, additional field names, and text relationships that
need review. [See an example mapping with a synthetic record](examples/registry-mapping.md).

## Development maps

The development sample reader embeds the
[unlabeled map](src/artwork/alerion.webp) from Alpha v0.25. Use the
[Alpha v0.5a reader](releases/v0.5a/Hephaestion.html) for the interactive
map of Mistmere and the Empire.

### Maps with linked locations

The homepage uses a placeholder in workspaces without a map. In the author
copy, choose **Configure map** and upload a PNG, JPEG, or WebP image
up to 3 MB. Add a short map description, choose an existing location article,
and set its position and optional settlement type. Apply the map changes and
save an author copy to keep the image and markers. Area boundaries are stored
as polygons in workspace JSON.

[Open the map demo](examples/map-demo.html) to try location and region pins
with clearly labeled non-canon articles.
[Open the map scale demo](examples/map-scale.html#map) to try a 2,400 × 1,500
non-canon chart with 120 linked markers across the Locations and Regions layers.
The author fixture has 123 settlement pins for testing denser maps.
The browser tests use a separate survey chart with 15 settlements and
seven areas to exercise the reader's location tools.

Click the homepage map widget to open the full map. Hover over a settlement
name there for a brief lore card drawn from the linked article’s
summary and facts. Move away before the progress bar fills to dismiss the
preview. Once the bar fills, the card stays until you hover over another
name, click elsewhere on the map, or use **×**. Select the name on the map
to open **Location details**, then select the detail heading to read the article.
The panel slides over the left side of the map from the site header to the
bottom of the screen and scrolls independently. Opening it dismisses that
location’s preview. You can still hover over other map names to preview them.
Click the article’s mini map to return to the same location and reopen the panel.
When locations cluster, choose a name from the map picker.

Open **Map filters** at the bottom to search pins by name or alias,
filter by category, and toggle the marker layers. Choosing a search result
opens the corresponding pin and its article link.
If a filter hides your selected pin, its detail pane shows that it falls
outside the filter. The notice clears when the pin matches again.

Open **Map legend** for settlement and geographic name styles and the
settlement starting zoom levels. Capitals and cities appear at 100%, towns at 150%,
villages at 200%, and outposts at 300%.
The **Map areas** toggles control Regional, Political, Water, and Features
names. Hover or focus an area name for a preview, or select it for details.
With motion enabled, wheel and keyboard zoom ease between steps and smaller
settlement names fade at their existing zoom thresholds. Small water and feature
names, such as lakes, forests, and passes, strengthen from 100% to 170% zoom.

## Article layout

Use `## Heading` in the article body for a major section and
`### Subheading` for a subsection. You can use up to six hash marks for
deeper levels. These headings appear in the left-hand article outline.
The infobox uses the populated fields from the article's type, including
references to other articles.

In body prose, use `[[article:ID]]` to display a link with the destination's
current title. Use `[[article:ID|label]]` to supply your own link text. The ID
is the part of the destination address after `#article/` and before any
`?` parameters. Links to unpublished entries are removed from reader copies.

On the homepage, **The Book of Time** shows up to five dated milestones.
Articles marked **Feature on homepage** get priority. Available slots cover the
date span, starting with the oldest and newest when both fit, then filling the
largest gaps. When more than five articles are featured, the same spacing rule
selects five of those. The selected milestones appear from oldest to newest.
Event articles show the current event alongside nearby milestones. Select
a pin to open its article. **Full timeline** opens the complete history,
where you can filter dated entries by category or an inclusive range in
years ago and switch between oldest and newest first. Undated and unplaced
entries have their own section. Back and reload retain the applied filters
and order. Back also restores your position.
In the author copy, keep the source's wording in **Date label**. Add
numeric years before present only when known. The older start sorts before
the later end, and entries with no sortable start appear separately.

Starter types include Location, Character, Event, Faction, Polity, Institution
or Order, Geographic Feature, Era, and Culture & Beliefs. The author editor
offers optional fields and a **Section starters** guide for each. Insert its
headings into an empty body, or write your own outline.

Polities browse under Faction, geographic features under Geography, and eras
under History. Institutions and orders browse under Faction → Groups. When an
institution has a referenced parent faction or polity, it also appears in
that faction's group list. Culture & Beliefs has its own Codex category.
Era entries have the same chronology fields as other History articles.

The reader preview includes a non-canon sample of each new template. Open
Faction, Geography, History, or Culture & Beliefs in the World Codex to find them.
History also contains the Events subcategory and links to The Book of Time.

After importing an older JSON backup into the updated author edition, use
**Article types → Starter template → Add template** to add any missing types.

### Article images

In **Edit article**, add up to four local PNG, JPEG, WebP, or GIF files.
Each file can be up to 2 MB, with a 10 MB total for article media in the
workspace. Add a description and an optional caption. The first attachment
appears in the infobox, and additional attachments appear under **Media**.
Reader article GIFs offer **Play GIF** and **Stop GIF** controls. With reduced
motion enabled, they start on a still frame. Saved and published copies embed
the files for offline reading.

## Homepage appearance

The Mistmere release uses its own city panorama. The sample reader rotates capital scenes.
The author edition, its exports and the map demos keep their existing appearance.

The homepage reads the optional `appearance` object in the workspace JSON. To
preview a change, export a JSON backup from the author copy, edit this object
in a text editor, and import the updated JSON. Save or publish the result.

```json
{
  "introduction": "",
  "theme": "paper",
  "background": "grain"
}
```

Use `paper` or `ink` for the foreground theme, and `solid`, `grain`, or `grid`
for the page background. The introduction is plain text and preserves line
breaks. Older backups without this object use the defaults shown above.

## Building

Use Node.js 22 or newer. Run `npm ci` once and set `HEPHAESTION_BROWSER`
if your Chromium-family browser is installed in a custom location.

The [Alpha v0.5a reader](releases/v0.5a/Hephaestion.html) is a self-contained
release snapshot. The development commands below leave it unchanged.

- `npm run build:mistmere` creates `releases/v0.3b/Hephastion.html` from
  the published v0.3 reader, the current map controller and the Mistmere
  artwork, labels and homepage modules in `src/`. The build checks the
  original v0.3 snapshot and resolves all placement IDs against its public
  articles. No editorial workspace is required.
- `npm run build` regenerates the development sample reader, author edition
  and demos. Use `node scripts/build.mjs --reader` for the sample reader alone.
- For the full suite, run `npm run build` before `npm test` to refresh the
  development fixtures, including the author copy. The tests check both
  builds against their sources and run offline browser checks. Opening the
  standalone reader requires no test dependencies.

### Updating the working reader

After Reader QA approves a standalone build, the orchestrator publishes
that exact file to the existing Site. The [publication workflow](AGENTS.md)
covers staging, deployment and verification. Pass the release tag as the third
argument to `stage-reader-site.mjs` for a versioned reader. Local builds and test runs
do not publish anything on their own.
