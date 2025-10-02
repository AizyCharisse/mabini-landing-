# Mabini Tourism Landing Page - Design Guidelines

## Design Approach
**Reference-Based**: Drawing inspiration from premium travel platforms like Airbnb and Booking.com, combined with nature photography sites to create an immersive, ocean-inspired experience that showcases Mabini's diving heritage and natural beauty.

## Core Design Principles
- **Immersive Visual Storytelling**: Use rich imagery to transport visitors to Mabini's underwater world and mountain vistas
- **Ocean-Inspired Elegance**: Blend deep sea blues with tropical accents for emotional connection
- **Effortless Discovery**: Smooth animations and intuitive navigation guide exploration
- **Trust & Authenticity**: Showcase real attractions with credible information and local culture

## Color Palette

### Primary Colors
- **Deep Ocean Blue**: 210 85% 25% (header, footer, primary buttons)
- **Turquoise**: 180 60% 50% (accents, interactive elements)
- **Sandy Beige**: 40 35% 85% (backgrounds, light sections)

### Accent Colors
- **Coral**: 15 80% 60% (CTAs, highlights)
- **Seafoam Green**: 160 45% 70% (subtle backgrounds, hover states)

### Neutral Colors
- **White**: 0 0% 100% (text on dark, card backgrounds)
- **Charcoal**: 210 15% 25% (body text)
- **Light Gray**: 210 10% 95% (section dividers)

## Typography

### Font Families (Google Fonts)
- **Headings**: 'Poppins' - Modern, friendly, weights 600-700
- **Body**: 'Inter' - Clean, readable, weights 400-500
- **Accents**: 'Playfair Display' - Elegant serif for taglines, weight 600

### Type Scale
- **Hero Headline**: text-5xl md:text-7xl, font-bold (Poppins)
- **Section Headings**: text-3xl md:text-5xl, font-semibold (Poppins)
- **Subheadings**: text-xl md:text-2xl, font-medium (Poppins)
- **Body Text**: text-base md:text-lg, font-normal (Inter)
- **Tagline**: text-2xl md:text-3xl, font-semibold (Playfair Display)

## Layout System

### Spacing Units (Tailwind)
- **Primary set**: 4, 8, 12, 16, 20, 24 (p-4, p-8, p-12, etc.)
- **Section padding**: py-16 md:py-24 lg:py-32
- **Content gaps**: gap-8 md:gap-12 lg:gap-16
- **Container**: max-w-7xl mx-auto px-6 md:px-8

### Grid Structure
- **Hero**: Full-width with overlay, min-h-screen
- **Attractions Carousel**: 1 column mobile, 2 columns tablet, 3-4 columns desktop
- **Content Sections**: Single column with max-w-6xl for readability

## Component Library

### Header/Navigation
- Sticky header with backdrop blur on scroll
- Logo placeholder (left), nav menu (right)
- Mobile: Hamburger menu with slide-in drawer
- Height: h-20 md:h-24
- Background: bg-ocean-blue/90 with backdrop-blur-md on scroll

### Hero Section
- Full-width hero image with gradient overlay (from-ocean-blue/70 to-transparent)
- Centered content with tagline: "Discover Paradise in Mabini, Batangas"
- Subtitle: "Where World-Class Diving Meets Mountain Adventures"
- CTA button: "Explore Attractions" with subtle pulse animation
- Height: min-h-screen with flex centering

### Attractions Carousel
- 4 featured attractions with auto-rotating slideshow
- Cards with image, title, short description (2-3 lines)
- Navigation dots and arrow controls
- Smooth fade/slide transitions (duration-700)
- Attractions: Anilao Diving, Mt. Gulugod Baboy, Sepoc Beach, Local Delicacies

### Attraction Cards (Static Grid)
- Rounded-2xl cards with shadow-xl
- Hover: scale-105 transform with duration-300
- Image: aspect-video with object-cover
- Text overlay or below image
- Icon integration from Heroicons (map-pin, camera, mountain)

### CTA Section
- Full-width with ocean gradient background (from-turquoise to-ocean-blue)
- Centered heading: "Ready to Experience Mabini?"
- Large CTA button: "Plan Your Visit" with coral background
- Button hover: subtle brightness increase and scale-105

### Google Maps Integration
- iframe with rounded-xl borders
- Height: h-96 on desktop, h-64 on mobile
- Section with location info sidebar (2-column layout on desktop)

### Footer
- Dark ocean-blue background (bg-ocean-blue)
- 3-column layout on desktop (About, Quick Links, Contact)
- Social media icons with hover glow effect
- Contact: Email, phone, address with icons
- Bottom bar: Copyright and credits

## Animations

### Scroll Animations
- Fade-in on scroll for sections (opacity-0 to opacity-100)
- Stagger delay for card reveals (delay-100, delay-200, etc.)

### Hover Effects
- Cards: transform scale-105 with shadow-2xl
- Buttons: bg-brightness and subtle scale
- Links: underline decoration with color transition

### Hero Animation
- Gentle parallax effect on scroll (background moves slower)
- Tagline fade-in with slide-up (translate-y-8 to translate-y-0)

### Carousel Transitions
- Crossfade between slides (opacity transition)
- Smooth slide indicators (width/height animation on active)

## Images

### Hero Image
**Large ocean/diving hero image** showing crystal-clear waters with divers or underwater scene from Anilao. Overlay gradient from deep blue to transparent. Full-screen, high-resolution, compressed for web.

### Attraction Images
1. **Anilao Diving**: Vibrant underwater coral scene with tropical fish
2. **Mt. Gulugod Baboy**: Panoramic mountain peak view with grasslands
3. **Sepoc Beach**: White sand beach with turquoise water and islands
4. **Local Delicacies**: Colorful spread of Batangas specialties (bulalo, lomi, kapeng barako)

### Supporting Images
- Resort/accommodation photos for credibility
- Marine life close-ups (nudibranchs, seahorses) in gallery section
- Cultural/local life images for authenticity

All images: High-quality, optimized WebP format, aspect-ratio maintained, lazy-loaded except hero.

## Responsive Breakpoints
- Mobile: < 768px (single column, stacked navigation)
- Tablet: 768px - 1024px (2-column grids, simplified carousel)
- Desktop: > 1024px (full multi-column layouts, enhanced animations)

## Accessibility
- High contrast text (WCAG AA minimum)
- Focus states on all interactive elements (ring-2 ring-turquoise)
- Alt text for all images
- Semantic HTML structure
- Keyboard navigation support for carousel