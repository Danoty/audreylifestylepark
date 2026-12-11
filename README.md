# The Audrey Lifestyle Park

A responsive, single-page website for The Audrey Lifestyle Park in Siaya, Kenya. It uses plain HTML, CSS and JavaScript, with no build tools or external libraries.

## Publish with GitHub Pages

1. Download and extract this ZIP.
2. Create a GitHub repository for the website, or open the repository you want to use.
3. Upload everything inside the extracted folder to the repository root, including `.nojekyll`, `404.html`, `site.webmanifest` and the entire `assets` folder. Keep the folder structure unchanged.
4. Commit the files to the `main` branch.
5. Open **Settings > Pages**. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/(root)`, then save.
6. Open the Pages URL shown in those settings after deployment completes.

## What's included

- Audrey branding and real venue, guest and entertainment photos.
- Responsive layout, accessible navigation, subtle scroll transitions, search and social sharing metadata, and a custom 404 page.
- Audrey-branded browser icon and web app manifest.
- An interactive full-screen photo gallery, experience highlights, Facebook updates, a WhatsApp booking enquiry form, and map directions.
- No event dates, opening hours, menus or ticket prices that could become outdated.

## Keep information current

The event section directs visitors to Facebook and WhatsApp for confirmed event dates, opening hours, entry prices and booking availability. Update the contact number or social link in `index.html` if the business details change. To add an event, edit the cards in the `#events` section and include its date, entry price and booking conditions only after confirming them. For reliable link previews on Facebook and other social platforms, after publishing replace the `og:image` value in `index.html` with the full GitHub Pages URL to `assets/venue-main-hall.jpg`.

