# 📅 Schema Vecka 5: HTML/CSS

Uppgiften är att göra en sida, som vi kallar  Evently, enligt nedanstående. Utgå från bilder, text och kod-stycken som finns i repot.

RESULTAT (live link): https://anncberti.github.io/evently/
  
## Krav
* Ladda ner repot och använd som grund.
* Kom ihåg att koppla det till er egen github-repo.
* Arbeta med feature-branches sedan som ni mergar in i er main.
* Lägg även in lämplig licens enligt föreläsningen förra veckan.
* Använd de variabler ni anser aktuella av de ni får i style.css som grund för sidans design.
* Ni ska lösa uppgiften enligt den design som anges i bilderna.
* Sidan ska vara responsiv och se bra ut oavsett storlek från ca 300px upp till ca 1920px i bredd.
* Formulär, semantik och navigation ska vara tillgängligt (använd WAVE eller dylikt för att testa).
* Koden ska vara välformatterad och tydligt strukturerad med en genomtänkt namngivning på klasser samt ev kommentarer.
* Inga bibliotek som react, bootstrap, tailwind eller dylikt får användas, endast .CSS och .HTML (ev js för hamburgermeny om ni vill göra den, inget annat).
* Om ni lånar en reset, utility eller dylikt som inte finns i grundkoden - ange källa som kommentar i er kod.

## Extra
Följande är extra och sådant ni inte måste ha med om ni inte hinner/vill/kan
* De tre bilderna högst upp kan ha en enklare design, t ex samma design/storlek i alla lägen.
* Hjärta/bookmark/like-knappen på korten är bara om ni vill och hinner.
* Olika färger på "tags" behövs inte om ni inte vill, använd bara en på alla om ni vill förenkla.
* Använd gärna en diskret transition på hover/focus-visible på knappar och länkar om ni vill.
* Hamburgar-menyn behöver ni bara göra som en ikon, all annan funktionalitet är superextra och inget som vi förväntar oss att ni gör!
* Gör ett mörkt läge med dark-light() om ni har tid och vill
  
## Design
Bilderna för designen ligger under Design-mappen och innehåller bilder för de olika vyerna.

### Desktop
<img src="design/evently_desktop.png" alt="Desktop" style="width:750px;"/>

### Tablet

<img src="design/evently_tablet.png" alt="Tablet" style="width:500px;"/>

### Mobile

<img src="design/evently_mobile.png" alt="Mobile" style="width:350px;"/>


---

## License & Attribution

**Code:** My original contributions are licensed under the MIT License (see
`LICENSE`). These are: the CSS architecture and design tokens in `style.css`
(spacing, colour, radius and typography tokens, BEM class naming, responsive
layouts, component styles) and the restructured, accessibility-improved HTML
in `index.html`.

**Design & Educational Materials:** This project is based on an educational
exercise by Lexicon. Designs, instructions, starter code, and assets owned by
Lexicon are © Lexicon. All rights reserved. These materials are not covered
by my chosen license. This includes the design images, the supplied page
text, the starter CSS (colour variables, reset, scrollbar styling, the
`content-grid` layout pattern and the `visually-hidden` utility) and the
supplied SVG icons.
See `COPYRIGHT.md` for details.

**Third-Party Materials:** Third-party resources remain subject to their
respective licenses and attribution requirements:
- Fonts: Inter and Poppins, loaded from Google Fonts (SIL Open Font License 1.1)
- Images: photos from [Picsum Photos](https://picsum.photos/), which serves
  photographs from Unsplash
- Layout pattern: the `content-grid` technique by Kevin Powell
  (links in the `style.css` comments)
- Icons: [confirm the source, e.g. Feather Icons (MIT), with the copyright
  notice if it requires one]
