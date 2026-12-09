# Stake Christmas Music Festival

A responsive event invitation webpage for the **Stake Christmas Music Festival**, celebrating the spirit of Christmas through sacred music, fellowship, and the light of Christ.

## Overview

The webpage provides event information, visitor guidance, and sharing functionality for the Stake Christmas Music Festival.

### Event Details

| Detail | Information |
|---|---|
| Event | Stake Christmas Music Festival |
| Theme | Light the World |
| Date | Sunday, December 20, 2026 |
| Time | 5:00 PM GMT |
| Venue | Stake Center |
| Address | 57 Independence Avenue, North Ridge, PMB CT 209, Accra |
| Admission | Free and open to all |

## Features

- **Event landing page:** Presents the festival invitation and essential event details.
- **Live countdown:** Displays the time remaining until the festival.
- **Calendar integration:** Allows visitors to download an `.ics` calendar invitation.
- **WhatsApp sharing:** Generates a preformatted invitation for sharing.
- **Native sharing:** Uses the Web Share API with clipboard fallback.
- **Venue directions:** Provides direct access to Google Maps.
- **Visitor information:** Includes admission, attire, arrival instructions, and programme information.
- **Scripture quotations:** Features selected Bible passages around the Light the World theme.
- **Motion effects:** Includes subtle entrance animations, scroll progress, and a festive confetti effect.
- **Responsive layout:** Adapts to desktop and mobile screen sizes.
- **Accessibility:** Includes semantic HTML, keyboard focus indicators, and reduced-motion support.

## Visual Design System

### Colour Palette

| Token | Hex Value | Usage |
|---|---|---|
| Cream | `#F6F2E7` | Primary background |
| Crimson | `#D11239` | Primary accent and buttons |
| Crimson Dark | `#B00E2F` | Hover states |
| Ink | `#1E1E1E` | Primary text |
| Muted | `#57534E` | Secondary text |
| Gold | `#D4A838` | Decorative accents |
| Hairline | `#E7E1D3` | Borders and dividers |

### Typography

- **Montserrat:** Headings, labels, buttons, and event highlights.
- **Open Sans:** Body text, descriptions, and supporting information.

### Design Direction

The visual identity combines minimalist editorial layouts with festive Christmas accents. The design uses generous spacing, subtle decorative elements, crimson highlights, and restrained motion to create an elegant event experience.

## Technologies

- HTML5
- Tailwind CSS (CDN)
- Vanilla JavaScript
- Motion for JavaScript
- Google Fonts
- HTML Canvas API
- Web Share API
- Blob API for calendar downloads

## Project Structure

```text
stake-christmas-music-festival/
│
├── index.html
└── README.md
```

## Local Development

No build process is required for the current standalone HTML implementation.

1. Clone or download the project.
2. Open the project directory.
3. Open `index.html` in a browser.

Alternatively, run a local development server:

```bash
python3 -m http.server 8000
```

Visit:

```text
http://localhost:8000
```

## Deployment

The webpage can be deployed to any static hosting provider.

Supported options include:

- GitHub Pages
- Cloudflare Pages
- Netlify
- Vercel

### Deployment Steps

1. Ensure the main HTML file is named `index.html`.
2. Place `README.md` in the project root.
3. Push the project to a Git repository.
4. Connect the repository to your preferred static hosting provider.
5. Deploy the project using the repository root as the publishing directory.

No backend server or database is required.

## Pre-Launch Checklist

- [ ] Verify the event date, time, and venue.
- [ ] Confirm visitor arrival and programme information.
- [ ] Test the countdown on desktop and mobile.
- [ ] Test the downloadable calendar invitation.
- [ ] Test WhatsApp sharing.
- [ ] Test native sharing and clipboard fallback.
- [ ] Verify Google Maps directions.
- [ ] Test responsive layouts across screen sizes.
- [ ] Verify accessibility and reduced-motion behaviour.
- [ ] Test WhatsApp and social media link previews.
- [ ] Add a production Open Graph image.
- [ ] Add the final live URL and canonical metadata.
- [ ] Verify all external links before publishing.

## Production Notes

The current implementation uses the Tailwind CSS CDN for convenience. For a more optimized production deployment, consider compiling Tailwind CSS locally and serving generated assets.

The Motion library is loaded as an external ES module. Its animations are progressive enhancements and are not required for the core webpage functionality.

## License

No license has been specified. All rights reserved unless otherwise stated by the project owner.