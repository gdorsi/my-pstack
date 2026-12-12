# Design checklist

Rules for the rendered page that agents miss and Emil's skills leave out. Read it before you write UI code. Before you call UI work done, render every state the change can reach, and hold each one to every item below.

## Provenance

Every word, number, and label on the page comes from the client's own material, the brief, or the user. Text written only to fill a slot in the layout reads as a template, and an invented fact reads as a lie.

- Leave a slot out when the source has nothing for it. Don't write a tagline, eyebrow, caption, section label, or call to action to fill it.
- Never invent prices, packages, tiers, counts, dates, awards, or testimonials. List each missing fact in your reply as an open question.
- Keep a fact in the sentence it came from. A founding year, a birth year, or a photo count doesn't become a big number in a stat row.
- A short line from the source isn't automatically a label. A phrase that becomes an eyebrow, an aside, or a caption is filler unless it names what the reader is looking at.

## Template tells

Each item makes a page look generated. Delete it unless the brief asks for it. Delete it, don't reword it, because a reworded tell is still a tell.

- Numbered section heads, such as `01 · About`, and a small-caps eyebrow over every heading.
- A short aside in the corner of a section head, such as "Since 2000" or "By appointment".
- The same element repeated in every section, such as a call to action, a count, or a "View all" link.
- A display heading on the left with a muted paragraph on the right, repeated section after section.
- Headings with half their words in italics or in a second color.
- Drop caps, oversized quote marks, and a hairline rule over every section.
- A row of three big numbers with small labels under them.
- Pills or badges laid over photos, such as counts, "New", or "Best seller". Frosted glass (`backdrop-filter`) on buttons and overlays.
- Three pricing cards with the middle one raised, for a business that quotes by appointment.
- Captions of two or three words that name what the photo already shows.
- One layout block stamped once per item when the items differ in weight.
- Effects that are there because the library had them, such as parallax on many elements, clip-path reveals, scroll-driven grayscale or scale, and letter-by-letter intros. Keep one only when you can name what it shows that a static page can't.
- Anything that changes scroll speed, pins the page for longer than one screen, or replaces the scrollbar.

For anything not listed, ask whether the element would look the same on another business's site. If it would, delete it or replace it with the client's own material.

## Browser defaults

Replace each of these browser defaults with a choice from the page's own palette and type:

- `::selection` and `caret-color`.
- A visible `:focus-visible` ring on every focusable element, links included.
- `text-underline-offset` on underlined links.
- `text-wrap: balance` on headings and `text-wrap: pretty` on paragraphs.
- `font-variant-numeric: tabular-nums` on numbers that line up, such as amounts, totals, and counts in tables and lists.

## States

- **Empty.** Say what will appear here and how the user gets the first one, and offer that action when the page has it. "Searches you save appear here. Save one from any results page." tells the user more than "No saved searches."
- **Error.** Name what failed in the user's words, keep what they typed, and give the next step. Raw server text and status codes go to the console.

## Look at it

Screenshot each state and open every screenshot: loaded, loading, empty, error, and after each action. Confirm that every element marked `hidden` or closed is absent from the screenshot, because a CSS `display` value overrides the `hidden` attribute.

Adapted from [impeccable](https://github.com/pbakaus/impeccable) by Paul Bakaus, Apache-2.0.
