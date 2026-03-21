# ITC Tax - Astro + SCSS Website

A production-ready, fully responsive, and SEO-optimized recreation of the ITC Tax website built with **Astro** and **SCSS** (no Tailwind).

## 🚀 Features

- **Astro Static Site Generation** - Fast, zero-JavaScript by default
- **SCSS with BEM Architecture** - Maintainable, scalable styling with design tokens
- **Fully Responsive Design** - Mobile-first approach, tested on all breakpoints
- **Component-Based Architecture** - Reusable, maintainable Astro components
- **SEO Optimized** - Meta tags, Open Graph, JSON-LD structured data, sitemap
- **Accessibility** - ARIA attributes, semantic HTML, focus management, skip links
- **TypeScript Support** - Type-safe component props and configurations
- **Production Ready** - Minified, optimized builds ready for deployment

## 📁 Project Structure

```
src/
├── pages/                 # Astro pages (auto-routed)
│   ├── index.astro       # Homepage
│   ├── services.astro    # Services page
│   ├── about.astro       # About page
│   ├── contact.astro     # Contact page
│   └── 404.astro         # Error page
├── components/           # Reusable Astro components
│   ├── Header.astro      # Navigation & branding
│   ├── Footer.astro      # Footer with links & offices
│   ├── Hero.astro        # Hero sections (home & page variants)
│   ├── Section.astro     # Section wrapper with variants
│   ├── Card.astro        # Card container
│   ├── ServiceCard.astro # Service feature cards
│   ├── StatCard.astro    # Statistics display
│   ├── SectionHeader.astro # Section titles & subtitles
│   ├── ContactForm.astro # Contact form
│   ├── FAQ.astro         # Accordion FAQ
│   ├── TestimonialCard.astro # Testimonial blocks
│   └── Button.astro      # Button component
├── layouts/              # Shared layouts
│   └── BaseLayout.astro  # Master layout with SEO
└── styles/               # SCSS styles
    ├── global.scss       # Global styles & reset
    └── abstracts/        # SCSS abstracts
        ├── _variables.scss  # Design tokens (colors, typography, spacing)
        ├── _mixins.scss     # Responsive mixins & utilities
        ├── _functions.scss  # SCSS functions
        └── _index.scss      # Abstracts barrel export

public/                  # Static assets
├── favicon.svg
└── robots.txt

package.json             # Dependencies
astro.config.mjs         # Astro configuration
tsconfig.json            # TypeScript configuration
```

## 🎨 Design Tokens & Colors

The site uses a professional color palette suitable for a tax consulting firm:

- **Primary**: Deep Navy Blue (#1a365d) - Trust & Authority
- **Accent**: Gold (#c9a227) - Premium & Success
- **Neutrals**: White, grays, black variants

All colors are defined as SCSS variables for easy theming.

## 📦 Installation & Setup

### Prerequisites
- Node.js 16+ (recommended: 18+)
- npm or yarn package manager

### Installation

```bash
# Clone the repository
git clone <repo-url>
cd v0-astro-scss-website

# Install dependencies
npm install

# Start development server
npm run dev

# Open in browser
# http://localhost:3000
```

## 🛠️ Available Scripts

```bash
# Development server with hot reload
npm run dev

# Production build (generates /dist folder)
npm run build

# Preview production build locally
npm run preview

# Astro CLI commands
npm run astro -- [command]
```

## 📄 Pages & Routes

| Page | Route | Description |
|------|-------|-------------|
| Homepage | `/` | Main landing page with hero, services, stats, CTA |
| Services | `/services` | Detailed service offerings with FAQs |
| About | `/about` | Company background, values, differentiators |
| Contact | `/contact` | Contact form, methods, office locations |
| 404 | `/*` | Custom error page |

## 🔧 Component Examples

### Basic Button
```astro
<Button href="/contact" variant="primary" size="lg">
  Get Started
</Button>
```

### Section with Header
```astro
<Section padding="lg">
  <SectionHeader 
    title="Our Services"
    description="Comprehensive tax solutions"
  />
  <!-- Content here -->
</Section>
```

### Service Card Grid
```astro
<div class="grid">
  {services.map((service) => (
    <ServiceCard 
      title={service.title}
      description={service.description}
      icon={service.icon}
    />
  ))}
</div>
```

## 🎯 Responsive Design

The site is designed mobile-first with breakpoints:

- **Mobile**: Default (320px+)
- **Tablet**: 768px+ (`md`)
- **Desktop**: 1024px+ (`lg`)
- **Large Desktop**: 1440px+ (`xl`)

All layouts tested and optimized for each breakpoint using SCSS mixins:

```scss
@include respond-to('md') {
  font-size: $font-size-lg;
}
```

## ♿ Accessibility Features

- Semantic HTML elements (header, nav, main, section, footer)
- ARIA labels and roles for interactive elements
- Focus management and visible focus indicators
- Alt text for all meaningful images
- Skip navigation links
- Proper heading hierarchy
- Form labels and error handling
- Color contrast compliance (WCAG AA)

## 🔍 SEO Optimization

- **Meta Tags**: Title, description, canonical URL, robots
- **Open Graph**: Social media previews (og:title, og:description, og:image)
- **Twitter Cards**: Twitter-specific sharing metadata
- **Structured Data**: JSON-LD schema for organization, services, FAQs
- **Sitemap**: Auto-generated via @astrojs/sitemap plugin
- **robots.txt**: Search engine crawling guidelines

## 🚀 Deployment

### Vercel (Recommended)
```bash
# Connect repository to Vercel
# Vercel will auto-detect Astro and build

npm run build  # Test locally first
```

### Other Platforms
1. Build: `npm run build`
2. Deploy `/dist` folder to your hosting
3. Configure server to serve `index.html` for SPA routes

## 📊 Performance

- **Zero Runtime JavaScript** - Astro ships no JS by default
- **Optimized CSS** - SCSS compiled to minified CSS
- **Static HTML** - Pre-rendered pages load instantly
- **Fast Metrics**: Excellent Lighthouse scores

## 🔐 Security

- No external dependencies for styles (pure SCSS)
- Type-safe component props with TypeScript
- No form submission handling (use separate backend/service)
- Minimal dependencies for smaller attack surface

## 🎓 Learning Resources

- [Astro Documentation](https://docs.astro.build/)
- [SCSS Documentation](https://sass-lang.com/documentation)
- [BEM Methodology](http://getbem.com/)

## 📝 Notes

- All pages have proper SEO meta tags and structured data
- Contact form requires backend integration (currently a static form)
- Images referenced in components use placeholder paths (update as needed)
- Customize content in individual page files

## 📄 License

This project is part of the v0.app development workflow.

---

**Built with ❤️ using Astro + SCSS**
