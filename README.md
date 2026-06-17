#  Sara Beauty — Premium Luxury Salon Website

A modern, elegant, and fully responsive website designed for **Sara Beauty Salon**. This project transitions away from traditional frameworks like Bootstrap for layout components, leveraging the power of **CSS Grid** for the services and pricing modules to match real-world software house development standards.

---

##  Features

- **Premium Hero Section:** High-impact typography, custom badges, and a call-to-action button with smooth hover transitions.
- **Services Grid:** Powered by **CSS Grid** with standard breakpoints (3 columns on desktop, 2 on tablets, 1 on mobile).
- **Psychological Pricing Cards:** 3-tier pricing plans featuring a highlighted "Most Popular" center card to boost conversions.
- ** Gallery:** A 6-image grid showcase with a premium fluid hover-zoom effect (`transform: scale`).
- **Interactive Contact & Booking:** Integrated Info Boxes, embedded Google Maps, and a direct **Book via WhatsApp** button.
- **Responsive Footer:** Clean dark-themed footer with interactive social media icons and dynamic scaling for mobile screens.

---

## 🛠️ Tech Stack Used

- **HTML5:** Semantic structures for better SEO and accessibility.
- **CSS3:** Custom properties (CSS Variables), Flexbox, CSS Grid layouts, and Media Queries for absolute responsiveness.
- **Bootstrap 5:** Used strictly for the Global Grid layout (`.row`, `.col-*`), Utilities, and the sticky navigation bar.
- **Font Awesome 6:** Premium vectorized icon packs.
- **Google Fonts:** *Playfair Display* (for elegant headers) and *Poppins* (for clean body readability).

---

## 📱 Responsiveness Breakdown

The layout dynamically adjusts across all screen dimensions using advanced CSS media breakpoints:
* **Desktop ($>992px$):** Side-by-side split Hero, 3-column Services, and 3-column Pricing cards.
* **Tablets ($768px - 992px$):** Balanced typography, 2-column Services grid, and stacked pricing tables for clean readability.
* **Mobile ($<768px$):** Vertically centered fluid text alignment, touch-friendly single-column cards, and smart-scaled buttons.

---

## 📂 Project Structure


├── index.html          # Main homepage structure
├── css/
│   └── style.css       # Custom styles, CSS grid, variables, and media queries
├── js/
│   └── main.js         # Custom interactions and animations
└── images/             # Local images for hero, services, and gallery sections
