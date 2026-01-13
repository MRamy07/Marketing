# Ramyka Marketing Website

A modern marketing website built with Next.js, TypeScript, and Tailwind CSS.

## Design System

### Colors
- **Background**: Very dark warm black (`#121110`)
- **Primary Text/Headings**: Muted beige/champagne (`#D8CFC4`)
- **Body Text**: Light grey (`#A1A1A1`)
- **Accent/Buttons**: Deep royal blue (`#0a0a60`)

### Typography
- **Headings**: Playfair Display (Serif)
- **Body**: Inter (Sans-serif)

## Getting Started

### Installation

First, install the dependencies:

```bash
npm install
```

### Development Server

Run the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

### Build for Production

```bash
npm run build
npm start
```

## Project Structure

```
├── app/
│   ├── page.tsx                      # Home page
│   ├── blog/page.tsx                 # Blog (Coming Soon)
│   ├── newsletter/page.tsx           # Newsletter signup
│   ├── free-marketing-analysis/      # Free analysis page
│   ├── cookies-privacy/              # Privacy policy
│   ├── layout.tsx                    # Root layout
│   └── globals.css                   # Global styles
├── components/
│   ├── Layout.tsx                    # Main layout wrapper
│   ├── Navbar.tsx                    # Navigation bar
│   ├── Footer.tsx                    # Footer component
│   ├── Button.tsx                    # Reusable button
│   └── Logo.tsx                      # Logo component
└── tailwind.config.ts                # Tailwind configuration
```

## Pages

- **Home** (`/`) - Hero section, feature comparison, differentiation, and CTA
- **Blog** (`/blog`) - Coming soon page
- **Newsletter** (`/newsletter`) - Newsletter signup page
- **Free Marketing Analysis** (`/free-marketing-analysis`) - Lead generation page
- **Cookies + Privacy** (`/cookies-privacy`) - Privacy policy

## Features

- ✅ Fully responsive design (mobile-first)
- ✅ Next.js App Router with TypeScript
- ✅ Tailwind CSS for styling
- ✅ Custom color scheme and typography
- ✅ Reusable components
- ✅ Active navigation states
- ✅ Lucide React icons

## Customization

### Colors

Edit the color scheme in `tailwind.config.ts`:

```typescript
colors: {
  background: "#121110",
  foreground: "#D8CFC4",
  muted: "#A1A1A1",
  accent: "#0a0a60",
}
```

### Fonts

Fonts are configured in `app/layout.tsx` using Google Fonts:
- Playfair Display (Serif)
- Inter (Sans-serif)

## License

This project is private and proprietary to Ramyka Marketing.
