# Pureway Travel - Airport Transfer Website

Modern, multilingual website for Pureway Travel airport transfer services in Egypt.

## Features

✅ Multi-language support (English, German, Polish)
✅ WhatsApp booking integration
✅ Comprehensive pricing tables
✅ Interactive booking form
✅ Responsive design (mobile-first)
✅ Egyptian-themed design
✅ SEO optimized
✅ Static site generation for fast performance

## Tech Stack

- **Framework**: Astro 4.0
- **Styling**: Custom CSS with CSS Variables
- **Fonts**: Google Fonts (Poppins)
- **Icons**: Font Awesome 6
- **Deployment**: Cloudflare Pages

## Getting Started

### Installation

```bash
npm install
```

### Development

```bash
npm run dev
```

Visit http://localhost:4321

### Build for Production

```bash
npm run build
```

The output will be in the `dist` folder.

## Deployment to Cloudflare Pages

### Option 1: Cloudflare Dashboard

1. Go to Cloudflare Pages dashboard
2. Click "Create a project"
3. Connect your Git repository
4. Set build settings:
   - Build command: `npm run build`
   - Build output directory: `dist`
5. Click "Save and Deploy"

### Option 2: Wrangler CLI

```bash
npx wrangler pages publish dist
```

## Project Structure

```
pureway-travel/
├── public/
│   └── images/
│       ├── logo.jpg
│       ├── header.jpg
│       └── footer.jpg
├── src/
│   ├── components/
│   │   ├── Header.astro
│   │   ├── Footer.astro
│   │   ├── BookingForm.astro
│   │   ├── PricingTable.astro
│   │   ├── CarTypes.astro
│   │   ├── LanguageSwitcher.astro
│   │   └── WhatsAppButton.astro
│   ├── layouts/
│   │   └── Layout.astro
│   ├── pages/
│   │   ├── en/
│   │   │   ├── index.astro
│   │   │   ├── about.astro
│   │   │   └── contact.astro
│   │   ├── de/
│   │   │   ├── index.astro
│   │   │   ├── about.astro
│   │   │   └── contact.astro
│   │   └── pl/
│   │       ├── index.astro
│   │       ├── about.astro
│   │       └── contact.astro
│   ├── styles/
│   │   └── global.css
│   └── translations/
│       ├── en.json
│       ├── de.json
│       └── pl.json
├── astro.config.mjs
├── package.json
├── tsconfig.json
└── README.md
```

## Customization

### Colors

Edit CSS variables in `src/styles/global.css`:

```css
:root {
  --primary-blue: #1E5BC6;
  --secondary-gold: #E5C687;
  --whatsapp-green: #25D366;
  --text-dark: #333;
  --bg-light: #f9f9f9;
}
```

### WhatsApp Number

Update the WhatsApp number in `src/components/WhatsAppButton.astro` and `src/components/BookingForm.astro`.

### Adding Images

Place your images in the `public/images/` folder:
- `logo.jpg` - Company logo
- `header.jpg` - Hero section background
- `footer.jpg` - Footer background

### Translations

Edit translation files in `src/translations/` to modify text content.

## Contact

- Email: purewaytravel@gmail.com
- Phone: +20 111 220 8447
- Instagram: @pureway.travel

## License

Private - All rights reserved to Pureway Travel