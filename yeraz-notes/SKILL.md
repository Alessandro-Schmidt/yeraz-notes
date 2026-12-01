---
name: yeraz-notes
description: Take notes on a topic in Yeraz, as many small linked notes rather than one long page, using everything Yeraz draws (@ mentions that become threads on the map, YouTube players, math, Mermaid diagrams, callouts, tables, tasks, toggles, footnotes, images, PDFs). Use when the person runs /yeraz-notes, or asks to take, write or file notes about something "in Yeraz" or under one of their Yeraz projects, Families or subtrees. Arguments are the topic, then where it goes, e.g. "/yeraz-notes the Krebs cycle in Biology/Metabolism".
---

# Take notes in Yeraz

Yeraz keeps notes as Markdown files in the person's own GitHub repositories (or a folder on
their device) and draws them as a map: every note is a node, every link between notes a
thread. Good notes here are **many small notes, well connected**, because that is what makes
the map worth looking at. Your job is to turn a topic into that shape.

## 1. Read the request

`/yeraz-notes <topic> in|under <where>`. *Where* is one of:

- a **Family** (a repository or folder with `.yeraz.json` at its root): the notes go in as a new Tree,
- a **Tree or subtree** inside one (`Biology`, `Biology/Metabolism`, or a note such as `Biology/cell.md`): the notes go under it,
- nothing: ask which Family, and suggest the Tree that already fits best.

Find the Family: a folder the person names or you are in; otherwise `gh repo list --limit 200`,
find the repository whose `.yeraz.json` matches, and `gh repo clone` it. If `.yeraz.json` has
`"root": "notes"`, every path below starts inside `notes/`. Read the Family's `CLAUDE.md` if it
has one, and look at the target subtree (titles, emojis, how long its notes are) so the new
notes match what is there. Search for notes that already cover parts of the topic: link to
them, never duplicate them.

## 2. Plan the notes before writing

Split the topic into **concepts, one note each**: a definition, a mechanism, a person, a
theorem, an example, a tool. A note should be readable in a minute; if a section could be
linked to from somewhere else, it is its own note. Then:

- one **hub note** for the topic, a short overview whose list @-mentions every part, and a
  **concept map**: a ` ```mermaid ` `flowchart` of how the parts connect (nodes named like the notes),
  the big picture before the detail,
- **sub-notes** under it for its parts (`krebs-cycle.md` + `krebs-cycle/citrate.md`),
- **threads** wherever one concept uses another, across Trees too: that is the map's value,
- **ghosts** for concepts worth a note later: link to a path that doesn't exist yet; the map shows it as a note to write.

Show the plan (titles with emojis, where each goes, the links) in a few lines, then write.
For a small topic, write straight away.

## 3. The format (keep to it exactly, or the map breaks)

- A note is a `.md` file. **Line 1 is its title**, with an emoji that says what it is about: `# 🔐 Keycloak`. **Every note gets an emoji of its own**: the most specific one for its subject, different from its siblings' and its parent's, so each note is recognisable on the map at a glance.
- **Every note gets a cover** on line 2: `<!-- yeraz {"cover":"/assets/krebs-cycle-cover.jpg"} -->`. Choose a picture of the subject itself (not a generic stock image), freely licensed (Wikimedia Commons, Unsplash, Pexels, public-domain archives), landscape, sharp at about 1500 px wide. Download it into `/assets/` named after the note, so it can't break later, and credit it (author, licence, link) under the note's Sources. Set `coverPosition` (% from the top) when the subject isn't in the middle. Siblings get different covers.
- Line 2 holds only that metadata comment; never write text on it.
- File names are short kebab-case and never change; the title can.
- **Sub-notes** live in a folder named like the note, beside it: `keycloak.md` + `keycloak/realms.md`.
- A folder without a same-named `.md` is a branch; its text goes in its `README.md` (line 1 is the branch's title).
- Files and images go in `/assets/`. Write UTF-8 without a BOM (on Windows PowerShell 5.1, pass `-Encoding utf8`, or use your file tools).

## 4. Everything Yeraz draws: use it where it helps

| What | Write | Use for |
|---|---|---|
| **@ mention / thread** | `[Citrate](/biology/krebs-cycle/citrate.md)`, a root-relative path | every reference to another note: a chip in the text, a thread on the map (in the app the person types `@`) |
| Ghost | a link to a note that doesn't exist yet | a concept to write later |
| **YouTube** | an iframe alone on its line, as YouTube's Share › Embed gives it: `<iframe width="560" height="315" src="https://www.youtube.com/embed/ID?start=90" title="…" allowfullscreen></iframe>` | a lecture or demo, played in place, from that second |
| **Math** | `$E = mc^2$` inline, `$$ … $$` on their own lines (KaTeX) | formulas, derivations |
| **Diagram** | a ` ```mermaid ` fence | processes, cycles, sequences, hierarchies |
| Code | a fence with its language | snippets, commands |
| **Callout** | `> [!NOTE]` (or `TIP`, `IMPORTANT`, `WARNING`, `CAUTION`) as the quote's first line | the key idea, a pitfall, an exam tip |
| Toggle | `<details><summary>Proof</summary>` … `</details>`, each its own paragraph | proofs, answers, long asides |
| Table | a GitHub table | comparisons |
| Tasks | `- [ ] read chapter 4` | things to do or study |
| Footnote | `text[^1]` … `[^1]: source` | sources, side remarks |
| Image | `![Cycle](/assets/krebs.png "width=60%")`, the width a % of the column | figures; ask before downloading any |
| PDF, video | a paragraph that is only `[Paper](/assets/paper.pdf)` or a `/assets/*.mp4` link (subtitles `talk.en.vtt` beside it) | opens or plays in place |
| Repository card | a paragraph that is only a link to a GitHub repository | a project |
| Bookmark | a paragraph that is only a titled link, `[MDN: fetch](https://…)` | a page to come back to |
| Drawing | an `.ink.svg` in `/assets/` | the person draws it in the app: suggest one, never hand-write it |
| Template | `.yeraz/templates/*.md`, with `{{title}}`, `{{date}}`, `{{tree}}` | if the Family has one for this kind of note, start from it |

Line 2's metadata, only when it helps: `cover` (an image on top), `coverPosition`,
`coverAspect` (`slim`, `tall`, `"W:H"`), `icon` (an image instead of the emoji),
`collapsed: true` (a big hub's children folded on the map), `hidden: true`.

## 5. Write well

- Short notes, one idea each. Link instead of repeating.
- The person's words and voice when they gave any; plain, exact sentences otherwise. No filler, no opinions presented as facts.
- Open each note (after the cover's line 2) with its **one-line summary**, the whole idea in one sentence: `> [!TIP]` then the sentence. It is what the note's preview shows on the map.
- Where you have a real point of view (what matters most, what's overrated, how you'd learn it, where sources disagree), add **Claude's take** near the end: `> [!NOTE]` with first line `**Claude's take:**`. Keep it short, argued, and only there: everything outside it stays factual and sourced.
- A diagram beats a long description of a process, a table a long comparison, an equation words for a formula.
- Never touch `.yeraz.json`, other notes' text or `assets/` you didn't add, unless asked. Adding a mention of the new hub to its parent note is fine: say so.

## 5b. Every note ends with a video, a bibliography and its sources

Search the web for these; **never invent a link, a title or an author**. Check every link you
cite exists (cheaply, see §7) and drop it if it doesn't; read a page only when the note uses what it says.

- **The best video on the note's subject**, as a YouTube iframe on a line of its own, blank lines
  around it (see the table in §4), so it plays in place: the clearest explanation from a reputable
  source (a university lecture, a known teacher, the author of the idea), at the right level, recent
  enough. The host must be `www.youtube.com/embed/`: Yeraz leaves a `youtube-nocookie.com` iframe as plain text. Add `?start=<seconds>` to start at the part that matters. Never a video from elsewhere
  as an iframe: only YouTube plays; anything else is a titled link. One line above it says why this one (`Lecture by …, 18 min, covers …`). If no
  video is good enough, write none rather than a weak one.
- `## 📚 Bibliography`: two to five books, papers or courses to go deeper, best first, each with
  author, title, year and one line on what it gives (`- Lehninger, *Principles of Biochemistry*, 2021: chapter 16, the cycle step by step`).
  Link the ones that are free online.
- `## 🔗 Sources`: every resource the note's text relies on (pages, papers, the video), as a list
  of titled links with their site and, where known, author and date. Cite them in the text with
  footnotes (`[^1]`) where a claim comes from one source. A hub may gather its sub-notes' main
  sources instead of repeating them all.

## 6. Save and report

- If the `yeraz` CLI is at hand (a clone of Yeraz: `npm run -s yeraz -- check --dir <family folder>`), run it to catch broken links and bad titles; filter its output to the new notes' paths. Ghost warnings for links you meant as ghosts are fine.
- Stage only the files you added, by path, and look at `git diff --cached --stat` before committing.
- A GitHub Family: commit with a message naming the topic and push; ask first if the branch isn't the default one. Yeraz shows it on Refresh.
- A folder Family: the files are already where Yeraz reads them.
- Report the hub, the notes written, the threads to existing notes, and the ghosts left to write.

## 7. Work lean: fewest tool calls, least read

Every tool call re-sends the whole conversation, and every file or page read stays in it. So:

- **Look, don't read.** List the Family with one command (`git ls-files`, or `gh api repos/O/R/git/trees/HEAD?recursive=1 --jq '.tree[].path'` with no clone), always filtered and capped: only the target's direct children and a grep for the topic's words, never a whole subtree printed. Read only line 1 of the notes you need (`head -n1`). Open a full note only to link into it precisely. Clone with `--depth 1 --filter=blob:none`.
- **Search in parallel, once.** Send all web searches for the topic in a single turn (videos, books, sources for every note together); answer from the results' snippets, and fetch a page only when the note's facts depend on it.
- **Check links in one script**, not one by one: `curl -s -o /dev/null -w '%{http_code} %{url}\n'` over the list; for a video, `https://www.youtube.com/oembed?url=<video>` returns its title and channel, or 404 when it's gone. Use `curl -sL` (it follows every redirect, 308 included) with a browser user agent: a 403 from a publisher (science.org, many journals) means it blocks scripts, not that the link is dead, so for a DOI check where it redirects (`%{url_effective}`) and accept that. Check a paper's title and year through `export.arxiv.org/api/query?id_list=…` or `api.crossref.org/works?query.bibliographic=…`.
- **Covers from Wikimedia Commons:** get each file's URL, size, licence and author in one call to `commons.wikimedia.org/w/api.php?action=query&prop=imageinfo&iiprop=url|size|extmetadata&iiurlwidth=1920&titles=A|B|C`, then download with `curl -sL` and a user agent that names the tool and a URL (`yeraz-notes/1.0 (https://github.com/Alessandro-Schmidt/yeraz-notes)`), a few seconds apart: anonymous or rapid downloads get 429. Download every cover in the same script.
- **Write every note in one call**: one script with a heredoc per file (or several file writes in one turn), then `check`, commit and push in a single command. Never re-read a file you just wrote.
- **Plan in your head** for up to ~8 notes; show the plan only for bigger topics.
- **Report in a few lines**: the hub's path, the notes' titles, the ghosts. Don't repeat the notes' content back.
