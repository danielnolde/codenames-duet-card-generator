
# Codenames Duet Key Card Generator

## Purpose

Generates 4x4 double-sided key cards for the board game "Codenames Duet" on two pages for landscape print on a DIN A4 paper sheet (each key card measuring 74.25 mm x 52.5 mm) – no other paper formats supported currently.

With these you will be able to play new key card variations for your existing Codenames Duet game, or you could play other variants of the Codenames game series (classic, undercover, pictures) in the collaborative Duet mode.

Each card shows its hex random seed+index (0-F), so you can
a) check that front- and back-sides of a card pair up correctly and
b) are able to re-create the exact same card set (see below).

## Usage

Open in a browser to generate 16 double-sided Codenames Duet key cards (front + back pages), e.g.:

https://danielnolde.github.io/codenames-duet-card-generator

Optionally pass a querystring `?number=<hex>` (up to 8 hex digits, e.g. ?number=3FA90C7E) to (re-) create a specific deterministic card set; otherwise a random 8-digit hex seed is chosen.

* Print at 100% scale (A4 landscape, background graphics on), using one of the following methods:
  * **automatic duplex** (if you can (bind on short side)
  * **print on two sheets and glue** them together (flip on short side)
  * **manual duplex** – print both pages on the same paper sheet:
    * mark one corner of the next paper sheet in your printer'S tray so you know
    * print page 1 only
    * orient that paper sheet so the marked corner is at the same place again
    * flip sheet along the short edge (left <-> right)
    * re-insert the exact same paper sheet in the paper tray
    * carefully align the sheet as straight as possible
* Laminate optionally, if possible (make cards much more durable)
* Cut the finished print along the crop marks

## Rules

The following rules are applied by the generator:

- 5x5 = 25 cells total
- Green Agents (15 unique across both sides, 9 per side):
  - 3 are Green on both sides (overlap)
  - 6 per side are exclusive (5 are Neutral and 1 is Assassin on the other side)
- Assassins / Black (3 per side):
  - 1 is Green on the other side
  - 1 is Neutral on the other side
  - 1 is Assassin on both sides
- Neutral Bystanders / Beige (13 per side, 7 Neutral on both sides)
- Orientation: Players sit opposite each other across the table while the card
  stands upright between them, so Back's upright view is rotated 180 deg vs. Front.

