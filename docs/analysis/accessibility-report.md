# Accessibility Audit Report for CrossFit Felix

This report details the findings of an accessibility audit conducted on the CrossFit Felix website (https://www.crossfitfelix.com/). The audit is based on the WCAG 2.1 guidelines.

## Summary of Findings

The website has several accessibility issues that need to be addressed. The most critical issues are the lack of alternative text for images and incorrect heading hierarchy.

| Category | Status | Notes |
| :--- | :--- | :--- |
| Alt Text | Fail | Many images are missing descriptive alt text. |
| ARIA Labels | Warning | While some elements use ARIA attributes correctly, others could benefit from them. |
| Color Contrast | Warning | A full analysis was not possible, but some text on background images may have insufficient contrast. |
| Keyboard Navigation | Fail | The website is missing a "skip to main content" link. |
| Heading Hierarchy | Fail | The heading structure is not always logical, which can confuse screen reader users. |
| Form Labels | Pass | No forms were found on the audited pages. |

## Detailed Findings

### 1. Alt Text (WCAG 2.1 - 1.1.1 Non-text Content)

**Status:** Fail

Many images on the website are missing `alt` attributes, or have empty ones. This makes the content inaccessible to screen reader users.

**Examples:**

*   On the homepage, images of coaches and the facility are missing alt text. For example: `<img decoding="async" width="750" height="938" src=".../Coach-Carter-Alldredge-...jpg" class="attachment-large size-large wp-image-1339" alt="">`
*   The site logo\'s alt text is empty: `<img fetchpriority="high" decoding="async" width="512" height="512" src=".../cropped-Felix_Site_Icon.png" class="attachment-large size-large wp-image-1495" alt="">`
*   The footer logo for Firebreather Media is also missing alt text.

**Recommendation:**

Add descriptive alt text to all images that convey information. For decorative images, use an empty `alt` attribute (`alt=""`).

### 2. ARIA Labels (WCAG 2.1 - 4.1.2 Name, Role, Value)

**Status:** Warning

While the website uses some ARIA attributes correctly (e.g., for popups and social media icons), there are missed opportunities to improve accessibility.

**Examples:**

*   Icon-only buttons could benefit from `aria-label` to describe their function.
*   The carousel next/prev buttons are `divs` with `role="button"` and `tabindex="0"`, which is good, but they could also have more descriptive `aria-label`s than "Previous slide" and "Next slide" if the context is not clear.

**Recommendation:**

Review all interactive elements and ensure they have appropriate ARIA labels where necessary.

### 3. Color Contrast (WCAG 2.1 - 1.4.3 Contrast (Minimum))

**Status:** Warning

A full color contrast analysis was not performed, but a manual inspection revealed potential issues.

**Examples:**

*   The homepage features white text on a video background. The contrast may not be sufficient depending on the video frame.
*   Text on background images throughout the site should be checked for sufficient contrast.

**Recommendation:**

Use a color contrast checker tool to ensure that all text has a contrast ratio of at least 4.5:1 against its background.

### 4. Keyboard Navigation (WCAG 2.1 - 2.1.1 Keyboard)

**Status:** Fail

The website is missing a "skip to main content" link. This makes it difficult for keyboard-only users to navigate past the header to the main content of the page.

**Recommendation:**

Add a "skip to main content" link at the beginning of the page\'s tab order.

### 5. Heading Hierarchy (WCAG 2.1 - 2.4.6 Headings and Labels)

**Status:** Fail

The heading structure on the homepage is not logical. This can be confusing for screen reader users who use headings to navigate the page.

**Examples:**

*   The homepage uses `<h2>` elements for top-level sections, and then other `<h2>` elements for sub-sections, where `<h3>` would be appropriate.
*   The "connect" page starts with an `<h2>` instead of an `<h1>`.

**Recommendation:**

Restructure the headings to follow a logical hierarchy. There should be only one `<h1>` per page, and sub-sections should use `<h2>`, `<h3>`, etc. in a nested manner.

### 6. Form Labels (WCAG 2.1 - 3.3.2 Labels or Instructions)

**Status:** Pass

No forms were found on the audited pages (`index.html`, `connect.html`), so there are no issues to report in this category.
