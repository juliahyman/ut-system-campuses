# UT System Campuses: a story map

An interactive [StoryMapJS](https://storymap.knightlab.com/) tour of the five University of Tennessee System campuses, hosted on GitHub Pages.

**Live site:** https://juliahyman.github.io/ut-system-campuses/
**Text version:** https://juliahyman.github.io/ut-system-campuses/text.html

This is a revised version of the [original Knight Lab draft](https://uploads.knightlab.com/storymapjs/05be4ebf95d6444371e14069b6f9ccf8/ut-system-campuses/draft.html).

## What changed and why

### Accuracy fixes
| Slide | Original | Revised |
|---|---|---|
| UT Memphis | Linked to the **University of Memphis** Wikipedia page, which is a different school outside the UT System | Renamed to its official name, **UT Health Science Center**. Added a note explaining it is not the University of Memphis. |
| UT Memphis | Established 1912 | **1911**, when UT moved its medical and dental departments from Nashville to Memphis (per UTHSC and the Tennessee Encyclopedia) |
| UT Martin | "Founded in 1900 by a Tennessee Baptist Convention" | 1900 was the founding of **Hall-Moody Institute**, an earlier school on the same site. UT took over the site in **1927** as UT Junior College. It became UT Martin in 1967. |
| UT Knoxville | Source link had a trailing period (`fact-book/.`) | Fixed the link |
| Overview | "five locations" | Explains the five campuses *and* the statewide institutes |

### Story and structure
- **A clear story:** slides now follow the order each campus *joined UT* (1794 → 1911 → 1927 → 1969 → 2021). Each slide shows that year in the date field, so the orange path traces how the system grew.
- **The same facts for every campus, in the same order:** Founded → Joined UT → Role → Fall 2025 → Mascot. Enrollment comes from one source (the UT System release, where the campuses add up to 64,866). The original had statistics only for Knoxville.
- **New slides:** "Beyond the five campuses" (UT Space Institute, UT Institute of Agriculture, Institute for Public Service) and "Sources & further reading."
- **Better zoom:** campuses are shown at zoom 15 so you can see the campus itself, not just the city.
- **Custom markers:** each kind of site has its own map pin (in [`markers/`](markers)): an orange pin for the four main campuses, an orange pin with a cross for the Health Science Center, and a gray star for the statewide institutes.
- **A closing overview:** the "UT System today" slide zooms back out to show the whole system, instead of pinning an arbitrary spot on the map.
- **Enrollment chart:** the closing slide compares Fall 2025 enrollment across the five campuses in a small bar chart. It is plain HTML in `storymap.json`, so it also appears in the text version and screen readers read it as a list.
- **Overview framing:** on wide screens StoryMapJS framed the overview as if the text panel weren't there, which hid Knoxville behind it. `index.html` now fits every pin into the visible part of the map.

### Media
- Replaced the Giphy GIFs, a low-resolution Google thumbnail, and the embedded Wikipedia pages with **freely licensed Wikimedia Commons photos**. Each photo has a photographer and license credit.
- Every image has a caption that describes it.
- "Beyond the five campuses" shows the 16-foot supersonic wind tunnel at Arnold Air Force Base (1960, U.S. Air Force, public domain).

### Accessibility and publishing
- Added a **text version** (`text.html`) built from the same `storymap.json`, so it never gets out of sync with the map. It works with screen readers and on slow connections.
- Added a page title, description, and social-preview metadata; a fallback message if JavaScript fails; and UT orange for the route line.
- Removed the Knight Lab analytics tag from the embed.
- **Shareable slide links:** the address bar follows the current slide (`?start_at_slide=3` opens UT Martin). StoryMapJS 0.9.6 ignored that parameter, so `index.html` handles it. Each section of the text version links to its slide on the map.
- **Keyboard navigation:** the left and right arrow keys move between slides. When the map itself has focus, the arrows pan the map as usual.
- **Readable links:** the text version uses a darker orange (#B35500, 5:1 contrast) for link and year text, because UT orange on white is only 2.5:1. Dark mode keeps UT orange.
- **Social preview image:** links shared on social media show Ayres Hall.
- **Wording:** UT Martin is described as the only public four-year university *headquartered* in West Tennessee outside Memphis, since the University of Memphis also has its Lambuth campus in Jackson.

## Ideas for further expansion
1. **Satellite locations:** UTHSC's sites in Knoxville, Chattanooga and Nashville; UTM's centers in West Tennessee; and UT Extension's 95 county offices.
2. **Short audio or video clips:** for example, a student from each campus.
3. **Enrollment over time:** extend the closing chart with past years for each campus.
4. **Primary sources:** historic photos from UT Libraries' digital collections, such as Blount College or Hall-Moody Institute.

## Editing
All content is in [`storymap.json`](storymap.json). It uses StoryMapJS's standard format, so you can edit it by hand or paste it into a Knight Lab StoryMap. `index.html` loads StoryMapJS 0.9.6 from Knight Lab's CDN and renders the JSON.

To change a slide's map pin, edit its `location` in `storymap.json`: `"use_custom_marker": true, "icon": "markers/<name>.svg", "iconSize": [36, 46]`.

To preview locally, run `python -m http.server` in this folder and open http://localhost:8000. Opening the file directly won't work, because browsers block `fetch()` for `file://` pages.
