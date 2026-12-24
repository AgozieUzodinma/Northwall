# Northwall demo website

Four static pages, one stylesheet (`styles.css`), one script (`site.js`). There is no build step: open `index.html` or upload the files to any host.

- **Every file sits in one folder, with no subfolders.** Upload them all together and the photos and fonts will load.
- **Colours and spacing** are the variables at the top of `styles.css`.
- **Header, demo label and footer** are repeated in each page. When porting to a framework, move them into one shared layout.
- **The quote form and WhatsApp buttons** are placeholders handled in `site.js`. Nothing is sent or saved. Links such as `contact.html?for=fabrication#quote` preselect the service.
- **Placeholders to replace:** sample projects, certification slots, team roles, company story, office, hours, phone and email. There is no map because no street address is shown.
- **Wording:** the copy avoids certification claims, safety guarantees and completed-project claims. Add those only with evidence.
- **Before going live**, change `og:image` in each page to a full web address, because social sites ignore relative ones. Also remove the `noindex` line, which keeps this demo out of search results.
- **Photos** are free stock and don't show Northwall's work, sites or staff, so keep the notes that say so.
  - Unsplash (image file IDs): `hero-pipework.jpg` photo-1513828583688-c52646db42da, `welder-closeup.jpg` photo-1504328345606-18bbc8c9d7d1
  - Pexels: `plant-yard.jpg` 5884386, `drawing-review.jpg` 3862135, `steel-tube.jpg` 15508178, `site-team.jpg` 41353498, `workshop-welder.jpg` 35635220, `ppe.jpg` 8487720, `steel-yard.jpg` 36003989, `crane-lift.jpg` 34831719, `pipe-support.jpg` 38867658, `substation.jpg` 33915172
- Space Grotesk and Inter are included under the SIL Open Font License (`FONT-LICENSE.txt`).

Demo concept by Em & A Studios. Northwall is fictional.
