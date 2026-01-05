# 🚗 Car Rental Website

[![Live Demo](https://img.shields.io/badge/demo-online-green.svg)](https://rentacar-drab.vercel.app)
[![Deployed on Vercel](https://img.shields.io/badge/Vercel-deployed-black?logo=vercel)](https://vercel.com/onurceyhans-projects/rentacar)
[![Vue 3](https://img.shields.io/badge/Vue-3-42b883?logo=vue.js)](https://vuejs.org/)
[![Vite](https://img.shields.io/badge/Vite-5-646cff?logo=vite)](https://vitejs.dev/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A modern and responsive car rental website built with Vue 3 and Vite. This project showcases a clean UI design with smooth animations, responsive layouts, and modern web development practices.

## 🌐 Live Demo

**[View Live Demo →](https://rentacar-drab.vercel.app)**

Experience the full functionality of the website deployed on Vercel.

![Car Rental Website](https://images.unsplash.com/photo-1618843479313-40f8afb4b4d8?w=1200&q=80)

---

## 📖 Table of Contents

- [Features](#-features)
- [Technologies Used](#️-technologies-used)
- [Live Demo](#-live-demo)
- [Installation](#-installation)
- [Build for Production](#-build-for-production)
- [Deployment](#-deployment)
- [Project Structure](#-project-structure)
- [Design Features](#-design-features)
- [Responsive Breakpoints](#-responsive-breakpoints)
- [Performance](#-performance)
- [Browser Support](#-browser-support)
- [Key Components](#-key-components)
- [Customization](#-customization)
- [About the Developer](#-about-the-developer)
- [License](#-license)

---

## ✨ Features

- **Modern UI Design**: Clean and professional interface with smooth animations
- **Responsive Layout**: Fully responsive design that works on all devices
- **Vue 3 Composition API**: Built with the latest Vue 3 features
- **Fast Development**: Powered by Vite for lightning-fast HMR
- **Component-Based Architecture**: Modular and maintainable code structure
- **Interactive Elements**: Dynamic car cards, search form, and newsletter subscription
- **SEO Friendly**: Semantic HTML and proper meta tags

## 🛠️ Technologies Used

- **Vue 3** - Progressive JavaScript framework
- **Vite** - Next generation frontend tooling
- **CSS3** - Modern styling with custom properties
- **Google Fonts** - Poppins font family
- **Unsplash API** - High-quality stock images

## ⚡ Quick Start

Get up and running in less than 2 minutes:

```bash
# Clone the repository
git clone https://github.com/onurceyhan/car-rental-website.git

# Navigate to project directory
cd car-rental-website

# Install dependencies
npm install

# Start development server
npm run dev
```

That's it! Open your browser and visit `http://localhost:5173` 🚀

## 📦 Installation

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn package manager

### Step-by-Step Guide

1. Clone the repository:
```bash
git clone https://github.com/onurceyhan/car-rental-website.git
cd car-rental-website
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser and visit `http://localhost:5173`

## 🚀 Build for Production

To create a production build:

```bash
npm run build
```

To preview the production build:

```bash
npm run preview
```

## 🌍 Deployment

This project is deployed on [Vercel](https://vercel.com) for seamless continuous deployment.

### Deploy Your Own

You can deploy your own instance with one click:

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/onurceyhan/car-rental-website)

Or manually using Vercel CLI:

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy to Vercel
vercel

# Deploy to production
vercel --prod
```

The build settings are automatically detected:
- **Build Command**: `vite build`
- **Output Directory**: `dist`
- **Install Command**: `npm install`

## 📁 Project Structure

```
car-rental-website/
├── public/
│   └── car-icon.svg
├── src/
│   ├── components/
│   │   ├── Header.vue
│   │   ├── Hero.vue
│   │   ├── CarCards.vue
│   │   └── Footer.vue
│   ├── App.vue
│   ├── main.js
│   └── style.css
├── index.html
├── vite.config.js
├── package.json
└── README.md
```

## 🎨 Design Features

- **Color Scheme**: Orange (#d2541c) primary with neutral grays
- **Typography**: Poppins font family for modern look
- **Layout**: Grid-based car cards with flexbox navigation
- **Animations**: Smooth hover effects and transitions
- **Images**: High-quality stock photos from Unsplash

## 📱 Responsive Breakpoints

- **Desktop**: 1400px+ (Full layout)
- **Tablet**: 768px - 1399px (Adjusted grid)
- **Mobile**: < 768px (Single column layout)

## ⚡ Performance

- **Vite**: Lightning-fast Hot Module Replacement (HMR)
- **Optimized Images**: Lazy loading and responsive images
- **Minimal Bundle**: Tree-shaking and code-splitting
- **Modern CSS**: CSS custom properties for efficient styling
- **Production Build**: Minified and optimized assets

## 🌐 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Opera (latest)

## 🌟 Key Components

### Header
- Sticky navigation bar
- Logo and navigation links
- Search and cart icons

### Hero Section
- Full-width hero image
- Prominent headline
- Search form with date picker and car type selector

### Car Cards
- Grid layout of available cars
- Pricing information
- Hover effects with image zoom
- "View Details" call-to-action

### Footer
- Newsletter subscription form
- Social media links
- Responsive layout

## 🔧 Customization

You can easily customize the website by:

1. **Colors**: Edit CSS variables in `src/style.css`
```css
:root {
  --primary-color: #d2541c;
  --secondary-color: #e87448;
  /* ... */
}
```

2. **Car Data**: Modify the cars array in `src/components/CarCards.vue`

3. **Images**: Replace Unsplash URLs with your own images

4. **Content**: Update text in component templates

## 🤝 Contributing

While this is a portfolio project, suggestions and feedback are welcome!

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 Learning Resources

Want to build something similar? Here are some helpful resources:

- [Vue 3 Documentation](https://vuejs.org/)
- [Vite Guide](https://vitejs.dev/guide/)
- [CSS Grid Layout](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Grid_Layout)
- [Responsive Web Design](https://web.dev/responsive-web-design-basics/)

## 📄 License

This project is open source and available under the [MIT License](LICENSE).


### Connect with me:

[![GitHub](https://img.shields.io/badge/GitHub-onurceyhan-181717?logo=github)](https://github.com/onurceyhan)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-onur--ceyhan-0077B5?logo=linkedin)](https://linkedin.com/in/onur-ceyhan)

### Portfolio Highlights:

- ✨ Modern UI/UX Design Implementation
- 🎯 Component-Based Architecture
- 📱 Fully Responsive Web Design
- ⚡ Performance Optimization
- 🔧 Modern Development Tools & Workflows

## 🙏 Acknowledgments

- UI/UX design created with AI assistance
- High-quality stock photography from [Unsplash](https://unsplash.com)
- Icons designed with SVG for optimal performance and scalability
- Hosted on [Vercel](https://vercel.com) for seamless deployment

## 🚀 Future Enhancements

This project has room for growth. Potential features include:

- [ ] Backend integration with Node.js/Express
- [ ] User authentication and authorization system
- [ ] Real-time booking functionality
- [ ] Payment gateway integration (Stripe/PayPal)
- [ ] Multi-language support (i18n)
- [ ] Dark mode toggle with theme persistence
- [ ] Advanced filtering and search options
- [ ] Customer reviews and ratings system
- [ ] Admin dashboard for car management
- [ ] Email notification system

## 📊 Project Stats

- **Development Time**: 1 day
- **Components**: 4 reusable Vue components
- **Lines of Code**: ~500 LOC
- **Performance Score**: Optimized for production
- **Mobile Friendly**: 100% responsive

---

<div align="center">

**Built with ❤️ using Vue 3 and Vite**

*This project demonstrates modern frontend development practices and clean code architecture.*

**[⬆ Back to Top](#-car-rental-website)**

</div>

