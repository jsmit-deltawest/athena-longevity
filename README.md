# Athena Longevity — Next.js Website

Built with Next.js 15 + TypeScript + Tailwind CSS. Deploy to Vercel in one click.

## Getting Started

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

## Project Structure

```
app/
  page.tsx          # Homepage
  about/            # About Dr. Peterson
  book/             # Books page
  podcast/          # Podcast page
  insights/         # All articles & podcasts
  contact/          # Contact / consultation form
  layout.tsx        # Root layout (Navbar + Footer)
  globals.css       # Design tokens (CSS variables)

components/
  layout/
    Navbar.tsx      # Sticky top navigation
    Footer.tsx      # Site footer
  sections/
    HeroSection.tsx
    TopicsBar.tsx
    JourneySection.tsx
    BooksSection.tsx
    PodcastSection.tsx
    GuideCtaSection.tsx
    AboutSection.tsx
  ui/
    ContentCard.tsx # Reusable article/podcast card

lib/
  content.ts        # All site content (swap with CMS later)

types/
  index.ts          # TypeScript types
```

## Adding Your Images

Drop images into `public/images/`:
- `public/images/hero.jpg` — Hero background photo
- `public/images/dr-peterson.jpg` — Dr. Peterson portrait
- `public/images/books/brain.jpg` etc. — Book covers
- `public/images/content/[slug].jpg` — Article/podcast thumbnails

## Connecting a CMS

Content lives in `lib/content.ts`. To connect a CMS (Contentful, Sanity, etc.):
1. Replace the arrays in `lib/content.ts` with API calls
2. Add `revalidate` to pages that need ISR

## Deploying to Vercel

```bash
npx vercel
```

Or connect your GitHub repo at vercel.com — zero config needed.

## Email Signup

The guide CTA form in `components/sections/GuideCtaSection.tsx` has a 
`TODO` comment — wire it to Mailchimp, ConvertKit, or any email provider.
