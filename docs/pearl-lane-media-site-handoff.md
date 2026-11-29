# Handoff: pearllanemedia.com updates

For the Pearl Lane Media Website project. Goal: make pearllanemedia.com the hub that cross-promotes every Pearl Lane property, including Veteran Voices and Pearl Lane Wellness, and support the Veteran Voices SITREP sponsorship. Background is in `cross-promotion-plan.md`.

## Current state

The home page presents Pearl Lane Media as a software company. Sections: hero ("apps, web platforms and websites"), service tiles, "Our apps" (Qynello, Prioraday, Prospio, Budgetiva, Relay Pal, plus coming-soon Relationship IQ and Tapzio), "Websites" (recent work: Larry Folding Art), About (veteran-owned), Contact.

## Changes requested

1. **Widen the framing beyond software.**
   - Update the hero and intro copy so it covers media and websites as well as apps.
   - Rename the "Our apps" section to something like "Our work", grouped as Software, Media and Websites. Keep the existing app cards unchanged.
2. **Add a Veteran Voices card** in the Media group.
   - Short description of Veteran Voices and the SITREP podcast, with a "Listen to SITREP" button.
   - Link to the Veteran Voices site (URL to be confirmed by the owner).
   - Include the line "Sponsored by Pearl Lane Media" for SITREP.
   - Mention near the card that Pearl Lane Media is veteran-owned.
3. **Add a Pearl Lane Wellness card.**
   - Keep the copy compliant: a drug-free patch for everyday wellness, with a "Book a call to learn more" button.
   - No health benefit claims and no product names.
   - Link to the Wellness site (https://pearllanewellness.com, confirm it is live) and the booking page https://tidycal.com/pearllanemedia/x39-info.
4. **Keep Larry Folding Art** in the Websites group with its existing link.
5. **Add a vanity redirect `/sitrep`** that goes to the SITREP page, with UTM tags such as `?utm_source=sitrep&utm_medium=podcast`. The host will say this URL on air.
6. **Add `Organization` / `parentOrganization` structured data** (schema.org JSON-LD) on the home page, listing the child properties.
7. **Use UTM-tagged outbound links** on every card, for example `?utm_source=pearllanemedia&utm_medium=hub`.
8. **Make the footer wording match the other sites**: "Part of the Pearl Lane Media family", linking to pearllanemedia.com.

## Questions for the owner

- Veteran Voices site URL and a one-line description.
- SITREP page URL for the redirect, and its show notes location.
- Confirm Pearl Lane Wellness is live at pearllanewellness.com.
- Which other apps or sites (other repos in the parent folder) should get cards.

## Done when

- Veteran Voices and Pearl Lane Wellness appear on the home page with working links.
- `/sitrep` redirects correctly with UTM tags.
- Structured data validates in Google's Rich Results Test.
- Section and hero wording no longer implies software only.
