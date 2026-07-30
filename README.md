# GreenNest - Map Page Challenge

GreenNest is a modern, responsive web application designed for property search and discovery. This project was developed as a challenge in creating a complex, interactive web interface. The live deployment for this page can be found here [https://cryleafing.github.io/GreenNest/]
## The Challenge

**Objective:** To design and build a functional, professional property search interface that mimics a real-world real estate platform.

**Requirements:**

Dual-Tier Header: Implement a complex header structure including branding, main navigation, and secondary account/utility links.

Search Bar: Build a search component that allows users to filter properties by location, price, bedrooms, and bathrooms.

Responsive Grid Layout: Utilise Flexbox and CSS Grid to create a professional side-by-side view (property listings on the left, interactive map on the right).

## Implementation

This project focuses on clean separation of concerns and maintainable code architecture:

**Semantic HTML:** The structure uses appropriate tags `(header, section, main)` to define the layout, ensuring the page is accessible and logically organised.

**Modular CSS:** Styles are managed in a standalone style.css file. I utilised CSS variables for the colour palette `(--brand-green)` to ensure instant branding updates and consistent colour usage across the entire site.

**Responsive Flexbox:** The header and search bar use Flexbox to maintain consistent alignment, ensuring the navigation does not collapse even when browser windows are resized.

**Object-Fit Property:** Property images use object-fit: cover to maintain consistent aspect ratios within their container cards, preventing distorted imagery.

## Getting Started

No installation or build tools are required for this static project.

Download or clone this repository to your local machine.

Ensure you have an images/ directory containing your property photos (e.g., cottage.jpg, villa.jpg).

Open index.html in your preferred web browser.

Built With

HTML5: Semantic structure.

CSS3: Custom styles, including Flexbox, Grid, and sticky positioning.

Google Fonts (Inter): A clean, modern typeface.
