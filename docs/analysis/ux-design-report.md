## Section 1: Design System Foundation (Design Tokens)

### Color Tokens
Based on the visual design analysis, the palette is energetic and high-contrast.

| Token Name | Hex Value | Description |
|---|---|---|
| `--color-primary` | `#D52626` | Vibrant red for CTAs, links, and highlights. |
| `--color-secondary` | `#154F8F` | Deep blue for overlays and accents. |
| `--color-accent` | `#FFC107` | A suggested vibrant yellow for secondary accents, not present in the original design. |
| `--color-neutral-dark` | `#0E0E0E` | Black for backgrounds and dark text. |
| `--color-neutral-medium`| `#4A4A4A` | A suggested medium gray for borders and secondary text. |
| `--color-neutral-light`| `#F5F5F5` | A suggested light gray for backgrounds. |
| `--color-neutral-white`| `#FFFFFF` | White for text on dark backgrounds and card backgrounds. |
| `--color-semantic-success` | `#28A745` | For success states. |
| `--color-semantic-warning` | `#FFC107` | For warning states. |
| `--color-semantic-error` | `#DC3545` | For error states. |

### Typography Scale
Using a modern sans-serif font like **Inter** is recommended for its clean aesthetic and excellent readability on screens.

*   **Font Family**: `'''Inter, sans-serif'''`
*   **Base Font Size**: 16px

| Size | REM Value | Font Weight | Line Height | Letter Spacing | Tailwind Class |
|---|---|---|---|---|---|
| xs | 0.75rem (12px) | 400 | 1.5 | +0.025em | `text-xs` |
| sm | 0.875rem (14px) | 400 | 1.5 | +0.025em | `text-sm` |
| base | 1rem (16px) | 400 | 1.625 | +0.025em | `text-base` |
| lg | 1.125rem (18px) | 400 | 1.625 | 0 | `text-lg` |
| xl | 1.25rem (20px) | 500 | 1.5 | -0.01em | `text-xl` |
| 2xl | 1.5rem (24px) | 600 | 1.4 | -0.02em | `text-2xl` |
| 3xl | 2rem (32px) | 700 | 1.2 | -0.025em | `text-3xl` |
| 4xl | 2.5rem (40px) | 800 | 1.1 | -0.03em | `text-4xl` |

### Spacing System
A 4px base unit provides a consistent and scalable spacing system.

| Token | Pixels | REM | Tailwind Class |
|---|---|---|---|
| space-1 | 4px | 0.25rem | `p-1`, `m-1` |
| space-2 | 8px | 0.5rem | `p-2`, `m-2` |
| space-3 | 12px | 0.75rem | `p-3`, `m-3` |
| space-4 | 16px | 1rem | `p-4`, `m-4` |
| space-6 | 24px | 1.5rem | `p-6`, `m-6` |
| space-8 | 32px | 2rem | `p-8`, `m-8` |
| space-12 | 48px | 3rem | `p-12`, `m-12` |
| space-16 | 64px | 4rem | `p-16`, `m-16` |

### Border Radius Tokens

| Token | Pixels | Tailwind Class |
|---|---|---|
| none | 0px | `rounded-none` |
| sm | 4px | `rounded-sm` |
| md | 8px | `rounded-md` |
| lg | 16px | `rounded-lg` |
| full | 9999px| `rounded-full`|

### Shadow Tokens

| Level | `box-shadow` Value | Tailwind Class |
|---|---|---|
| sm | `0 1px 2px 0 rgb(0 0 0 / 0.05)` | `shadow-sm` |
| md | `0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1)` | `shadow-md` |
| lg | `0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1)` | `shadow-lg` |
| xl | `0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1)` | `shadow-xl` |

### Breakpoints

| Name | Value | Tailwind Class |
|---|---|---|
| sm | 640px | `sm` |
| md | 768px | `md` |
| lg | 1024px| `lg` |
| xl | 1280px| `xl` |
| 2xl | 1536px| `2xl` |

---

## Section 2: Component Specifications

### Header Component
*   **Purpose**: Provides consistent site navigation.
*   **Visual Description**: A fixed (sticky) header with a dark background. It contains the logo on the left and navigation links on the right.
*   **Dimensions**: `h-16` (64px) height, full-width. Padding `px-4` or `px-6`.
*   **Color/Typography**: Background `bg-neutral-dark`, text `text-neutral-white`.
*   **States**:
    *   **Default**: Logo and navigation links.
    *   **Hover (Links)**: Link text changes to `text-primary`.
    *   **Active (Links)**: Link text is `text-primary`.
*   **Responsive Variants**: On mobile (`< md`), navigation links collapse into a hamburger menu.
*   **Content Slots**: `logo`, `navLinks`.
*   **Tailwind Classes**: `fixed top-0 left-0 right-0 z-50 h-16 bg-neutral-dark flex items-center justify-between px-4 md:px-6`

### Hero Section
*   **Purpose**: To make a strong first impression and present the main value proposition.
*   **Visual Description**: Full-screen section with a video background (`CrossFit+Felix+Banner+Video.mp4`) and a semi-transparent blue overlay. A large, bold heading is centered on top.
*   **Dimensions**: Full viewport height (`min-h-screen`).
*   **Color/Typography**: Overlay `bg-secondary/60`, heading `text-neutral-white` `text-4xl` font `extrabold`.
*   **Content Slots**: `heading`, `subheading`, `ctaButton`.
*   **Tailwind Classes**: `relative flex items-center justify-center min-h-screen text-center text-white overflow-hidden`

### Card Component (for Staff, Services, etc.)
*   **Purpose**: To display content in a structured and repeatable format.
*   **Visual Description**: A card with a white background, rounded corners, and a subtle shadow.
*   **Dimensions**: Padding `p-6`.
*   **Color/Typography**: Background `bg-neutral-white`. Heading `text-xl` `font-bold` `text-neutral-dark`, body `text-base` `text-neutral-medium`.
*   **States**:
    *   **Default**: Standard shadow `shadow-md`.
    *   **Hover**: Increased shadow `shadow-lg`, slight upward transform `transform -translate-y-1`.
*   **Tailwind Classes**: `bg-white rounded-lg shadow-md hover:shadow-lg transition-all duration-300 p-6`

### CTA Button Component
*   **Purpose**: To guide users to take a specific action.
*   **Visual Description**: A button with a solid primary color background, white text, and rounded corners.
*   **Dimensions**: Padding `py-3 px-6`.
*   **Color/Typography**: Background `bg-primary`, text `text-neutral-white` `font-semibold`.
*   **States**:
    *   **Default**: `bg-primary`.
    *   **Hover**: Slightly darker background (e.g., `hover:bg-red-700`).
    *   **Active**: Even darker background.
    *   **Focus**: `focus:ring-2 focus:ring-offset-2 focus:ring-primary`.
*   **Tailwind Classes**: `inline-block bg-primary text-white font-semibold py-3 px-6 rounded-lg shadow-md hover:bg-red-700 transition-colors duration-300`

---

## Section 3: Page Layouts

### Page Structure
*   **Grid**: A 12-column grid should be used for main content areas, providing flexibility for various layouts.
*   **Hierarchy**:
    1.  **Header**: Sticky at the top.
    2.  **Hero Section**: The first element a user sees.
    3.  **Content Sections**: A series of full-width sections, each with its own heading and content organized within the grid.
    4.  **Footer**: At the bottom of the page.
*   **Navigation**:
    *   The primary navigation in the header should link to key pages: Home, About, Services, Schedule, Contact.
    *   A "skip to main content" link should be the first focusable element for accessibility.

### Hero Section Treatment
*   Utilize the `CrossFit+Felix+Banner+Video.mp4` file as a looping, muted background video.
*   Apply a dark blue overlay (`--color-secondary` with ~60% opacity) to ensure the white heading text has sufficient contrast and is readable.

---

## Section 4: Accessibility Requirements

### Per-Component Requirements
*   **Header**: The hamburger menu on mobile must be focusable and operable by keyboard. Use `aria-controls` to associate the button with the menu panel.
*   **Hero Section**: The video should have `role="presentation"` as it is decorative. The heading must be a `<h1>`.
*   **Cards**: All images within cards must have descriptive `alt` text. For example, a staff photo should have `alt="Photo of [Coach Name]"`.
*   **CTA Buttons**: Must have clear, descriptive text. Avoid vague labels like "Click Here."

### ARIA Roles and Labels
*   Add `role="navigation"` to the main navigation `nav` element.
*   Use `aria-label` for icon-only buttons (like social media links in the footer) to describe their purpose (e.g., `aria-label="CrossFit Felix on Instagram"`).

### Keyboard Navigation
*   Implement a "Skip to Main Content" link that is visually hidden until focused.
*   Ensure all interactive elements (links, buttons, form fields) are focusable and have a clear focus state (`focus:ring`).
*   The tab order must be logical and follow the visual flow of the page.

### Color Contrast
*   All text must meet a minimum AA contrast ratio of 4.5:1 against its background. This is especially critical for the white text over the hero video. The blue overlay helps achieve this, but it must be tested.

---

## Section 5: Recommended Next.js File Structure

```
/app
|-- /components
|   |-- /ui
|   |   |-- Button.tsx
|   |   |-- Card.tsx
|   |   |-- Heading.tsx
|   |-- /layout
|   |   |-- Header.tsx
|   |   |-- Footer.tsx
|   |   |-- MobileNav.tsx
|   |-- /sections
|   |   |-- Hero.tsx
|   |   |-- About.tsx
|   |   |-- Services.tsx
|   |   |-- Staff.tsx
|   |   |-- Reviews.tsx
|-- /lib
|   |-- content.ts       // To hold static text content
|   |-- data.ts          // To hold data like staff profiles
|-- /styles
|   |-- globals.css      // Tailwind directives and base styles
|   |-- fonts.ts         // Font loading (e.g., with next/font)
|-- layout.tsx           // Root layout
|-- page.tsx             // Homepage
|-- /about
|   |-- page.tsx
|-- /services
|   |-- page.tsx
|-- /schedule
|   |-- page.tsx
|-- /contact
    |-- page.tsx

/public
|-- /videos
|   |-- CrossFit+Felix+Banner+Video.mp4
|-- /images
    |-- ... all other image assets
```
