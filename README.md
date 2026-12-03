# Dulux PLP / PDP Colour Filter Prototype

A clickable concept prototype showing how the colour filter on the product listing page (PLP) should behave, based on the Flexa (NL) PLP and PDP. It responds to the "WEB 2.0 color product journey setup" feedback (Case A, Case B, Implications).

**Live prototype:** https://mikec78uk.github.io/Dulux-PLP-PDP-Colour/

Or open `index.html` locally in a browser. No build step.

## What it shows

- **The colour filter belongs to the PLP.** It lives on the existing selected-colour card next to the heading. With no colour, a dashed "Filter by colour" box opens the colour picker.
- **Easy to remove.** "Remove colour" on the card, an × on the colour filter tag, "Clear all filters", and "Show all products" under the results.
- **PLP → PDP, one way.** A PLP colour is pre-selected on the PDP. Changing the colour on the PDP never changes the PLP filter.
- **Opt-in from the PDP.** "See all products available in [colour]" is the only way a PDP colour reaches the PLP, and only when the shopper clicks it.

## Prototype controls

- **Proposed / Current (live site):** Current replays the issues from the deck (a PDP colour, or a ready-made white, silently becomes a PLP filter with no way to remove it).
- **Notes on/off:** numbered markers and a notes panel explain each part.
- **Reset:** clears all state.

Product names follow flexa.nl. Prices, colour names and colour availability are illustrative.
