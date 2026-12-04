<div align="center">

# 🛒 Amazon Clone

### E-commerce Homepage UI | HTML & CSS

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Font Awesome](https://img.shields.io/badge/Font_Awesome-528DD7?style=for-the-badge&logo=fontawesome&logoColor=white)
![Project](https://img.shields.io/badge/Project-Frontend-232F3E?style=for-the-badge)

*A desktop-oriented recreation of the Amazon India storefront, built from scratch to practice core frontend development concepts.*

[Explore Source Code](https://github.com/SantoshM09/Amazon_clone) · [Report an Issue](https://github.com/SantoshM09/Amazon_clone/issues)

<img src="main-image.jpg" alt="Promotional banner used in the storefront" width="100%" />

</div>

---

## 📖 Project Overview

Amazon Clone is a static e-commerce homepage inspired by Amazon India. The project focuses on translating a real-world website design into structured HTML and custom CSS without relying on a frontend framework. It recreates the visual hierarchy of a shopping website, including navigation, promotional content, product displays and customer-oriented footer sections.

## ✨ Key Features

| Component | Description |
| --- | --- |
| Navigation bar | Brand logo, delivery location, category selector, search field and account/cart UI |
| Secondary navigation | Shopping categories, deals and promotional links |
| Hero section | Large promotional banner using local image assets |
| Product showcase | Repeated offer cards arranged with CSS Flexbox |
| Hover effects | Visual feedback on navigation elements using CSS pseudo-classes |
| Sign-in section | Styled sign-in button and new-customer prompt |
| Footer | Multi-column informational and customer service sections |

> This is a frontend UI demonstration. Search, authentication, shopping cart, orders and payments are not implemented as functional services.

## 🛠️ Technology Stack

| Technology | Purpose |
| --- | --- |
| HTML5 | Page structure, form controls and content |
| CSS3 | Layout, typography, spacing, colors and hover states |
| CSS Flexbox | Navigation alignment, card arrangement and footer layout |
| Font Awesome | Search, location, menu and cart icons via CDN |
| Git & GitHub | Version control and source code hosting |

## 🖼️ Visual Assets

The following images are used in the actual storefront design; they are not full-page screenshots.

| Promotional strip | Product showcase |
| --- | --- |
| ![Sale banner](amazon-sale.jpg) | ![Product offer](box1.jpg) |
| ![Product promotion](box2.jpg) | ![Brand promotion](box4.jpg) |

<!-- After capturing a real browser screenshot, upload screenshots/homepage.png and uncomment the following line:
![Homepage screenshot](screenshots/homepage.png)
-->

## 📂 Project Structure

```text
Amazon_clone/
├── index.html         # Homepage structure
├── style.css          # Custom styles and layout
├── amazon-logo.png    # Brand logo
├── amazon-sale.jpg    # Promotional navigation image
├── main-image.jpg     # Hero banner
├── india.avif         # Country flag
├── box1.jpg           # Product offer image
├── box2.jpg           # Product offer image
├── box4.jpg           # Product offer image
└── README.md          # Project documentation
```

## 🚀 Getting Started

No package installation, database or backend server is required. An internet connection is needed to load the external icon stylesheet.

**1. Clone the repository**

```bash
git clone https://github.com/SantoshM09/Amazon_clone.git
cd Amazon_clone
```

**2. Run the project**

Open the folder in VS Code and launch `index.html` using the Live Server extension. Alternatively, if Python is installed, run:

```bash
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) in your browser.

## 🧠 Technical Concepts Demonstrated

- Structuring a multi-section webpage using HTML elements and reusable CSS classes.
- Aligning interface components with Flexbox and controlling wrapping and spacing.
- Applying the CSS box model, background images and percentage-based widths.
- Creating visual interaction states using `:hover`.
- Integrating external icon libraries and managing local assets.
- Recreating an existing interface while maintaining separate markup and styling files.

## 📌 Current Scope & Future Roadmap

- [x] Storefront homepage layout
- [x] Navigation and product card UI
- [x] Promotional images and footer
- [ ] Mobile and tablet layouts using media queries
- [ ] Accessibility improvements and semantic markup cleanup
- [ ] JavaScript-based product search and filtering
- [ ] Functional shopping cart with local storage
- [ ] Product detail pages and user authentication
- [ ] Backend API and database integration
- [ ] GitHub Pages deployment

## 👨‍💻 Author

**M Santosh Kumar**

[![GitHub](https://img.shields.io/badge/GitHub-SantoshM09-181717?style=for-the-badge&logo=github)](https://github.com/SantoshM09)

## ⚠️ Disclaimer

This is an independent educational project, not affiliated with or endorsed by Amazon. Amazon branding and third-party imagery belong to their respective rights holders. No real transactions or customer data are processed.

---

<div align="center">

**Built to learn. Designed to improve.**

If you find this project useful, consider giving the repository a ⭐.

</div>
