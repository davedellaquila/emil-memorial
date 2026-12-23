# Emil Dell'Aquila — In Remembrance

A public memorial site for Emil Dell'Aquila, intended to live at
https://emil.dellaquila.com/ (GitHub Pages + the CNAME in this repo; it goes
live once Dave adds the DNS record).

A warm, static page (hand-written HTML/CSS/JS, no build step) where family and
friends can remember Emil and share stories and photographs of him.

This page is one of two per-person memorial pages created Nov 29, 2026, when
Dave split the combined Emil & Martha site
(https://davedellaquila.github.io/emil-and-martha/, repo `emil-and-martha`)
into a page of Emil's own and a page of Martha's own
(https://martha.dellaquila.com/, repo `martha-memorial`). Emil's three stories
and photographs from the combined site moved here verbatim.

## How stories get here — the email-intake model

There is no account system and no form. Contributing works entirely by email,
by Dave's design:

1. A visitor emails **dave@dellaquila.com** with the subject line
   **Emil Dell'Aquila**.
2. Whatever they write in the email body becomes their article on the page;
   photos attached to the email appear in the article.
3. The article is published automatically under the sender's name, with their
   email address shown — exactly as the "Share a Story" section on the page
   describes.
4. A story about both Emil and Martha (subject **Emil and Martha**) is placed
   on both pages.

An intake job watches Dave's inbox for those subjects, appends each story to
`stories.json` (photos land in `images/`), and pushes. The page renders purely
from `stories.json`, so each push simply appears on the wall as a dated entry.

Every photograph on the page — the portrait and the story photographs — opens
in a full-screen lightbox when tapped or clicked (the same viewer pattern as
the Gazette papers): the photo is shown as large as the viewport allows on a
dark backdrop; close with the ✕ button, a tap on the backdrop, or Esc. When a
story has more than one photograph, prev/next arrows, arrow keys, and swipe
move between them, with a small position count ("2 / 3").

### stories.json format

```json
[
  {
    "id": "2026-11-03-001",
    "name": "Contributor Name",
    "email": "contributor@example.com",
    "date": "2026-11-03",
    "title": "Optional headline",
    "paragraphs": ["First paragraph.", "Second paragraph."],
    "images": ["images/2026-11-03-001-1.jpg"]
  }
]
```

An image entry may also be an object — `{"src": "images/x.jpg", "caption": "…"}`
— in which case the caption shows under the photograph and in the lightbox.
(Dave's "Photographs" entry, added Dec 22, 2026, uses this form; its images
are web-sized copies — the originals are preserved in the upload archive.)

## Removing a story

Dave asks Astro. Astro deletes the story's entry from `stories.json`, deletes
its files from `images/`, and pushes — the story disappears from the wall on
the next Pages build.

## Guardrails

- Posts appear automatically; Dave does not pre-approve them.
- Dave gets a notification for each new post.
- Spam filtering happens at intake; anything off can be removed in one step
  (above).
