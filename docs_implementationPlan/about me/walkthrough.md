# Walkthrough: About Me Layout v4 (No-Scroll)

I have successfully executed the v4 layout implementation plan to condense the "About Me" page so it fits completely within a single desktop screen without requiring the user to scroll.

### 1. Widen the Layout
- Increased `.about-container` max-width from `900px` to **`1200px`**. By letting the content breathe horizontally, it takes up far less vertical space.

### 2. Side-by-side Sections
- Placed the **Background** and **Research Focus** cards side-by-side using CSS Flexbox.
- This immediately cuts their combined vertical height in half.
- On mobile devices (under 768px wide), they gracefully stack back into a single column.

### 3. Tightened Spacing
- Reduced card padding from `36px` to **`20px`**.
- Reduced gaps between sections from `28px` to **`16px`**.
- Shrunk body padding and the top margin of the `home` link.

### 4. Compact Photo Mosaic
- The grid continues to use **14 photos**, but they are strictly locked into a **7-column × 2-row** formation.
- The gap between images is slightly tighter (down to `6px`).
- The smaller square thumbnails prevent the mosaic from pushing the content below the fold.

### Manual Verification Performed
- **Desktop View**: The entire layout (Mosaic → Identity → Background & Research Focus side-by-side) stays perfectly within a `1080p` monitor's viewport.
- **Mobile View**: The flex row collapses into a column (`flex-direction: column`), allowing users on phones or tablets to scroll naturally. All functionality (CV download, Social links) works as expected.

## Update 2026-12-10: moved to University of Bath
- Hero title: "Research Associate | Building Physics & AI/ML for BEM/UBEM". Affiliation: "University of Bath, United Kingdom".
- Contact: `oi310@bath.ac.uk` is listed first as the main academic email, with Gmail second. The Concordia email was removed.
- Background bio: "After a postdoc at Concordia University in Montreal, I am now a Research Associate at the University of Bath." The NU framework sentence is now past tense ("At Concordia, I developed…").
- Meta descriptions and JSON-LD (`jobTitle`, `affiliation`) were updated in `about.html` and `index.html`.
- Verified with a 1440×900 headless Chrome screenshot: the page still fits one viewport with no scroll.
