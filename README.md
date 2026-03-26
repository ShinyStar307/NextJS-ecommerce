# Next.js Ecommerce Application

A modern, full-featured ecommerce application built with Next.js, TypeScript, and Redux.

## 🚀 Features

- **Product Catalog**: Browse and search through products with filtering and sorting
- **Product Details**: Detailed product pages with image galleries, descriptions, and reviews
- **Shopping Cart**: Add, remove, and manage cart items with persistent storage
- **User Authentication**: Login and registration functionality
- **Checkout Process**: Complete checkout flow with order summary
- **Responsive Design**: Mobile-first design with SCSS styling
- **State Management**: Redux Toolkit for predictable state management
- **TypeScript**: Full type safety throughout the application

## 🛠️ Technology Stack

- **Framework**: Next.js 15
- **Language**: TypeScript
- **State Management**: Redux Toolkit + Redux Persist
- **Styling**: SCSS/SASS
- **UI Components**: React with custom components
- **Forms**: React Hook Form
- **Carousels**: Swiper
- **Rating**: React Rater
- **HTTP Client**: SWR
- **Linting**: ESLint
- **Code Formatting**: Prettier

## 📁 Project Structure

```
src/
├── components/          # Reusable UI components
│   ├── header/         # Site header with navigation
│   ├── footer/         # Site footer
│   ├── product-item/   # Product card component
│   ├── shopping-cart/  # Cart sidebar/modal
│   ├── products-content/ # Products listing
│   └── ...
├── pages/              # Next.js pages and API routes
│   ├── index.tsx       # Homepage
│   ├── products.tsx    # Products listing page
│   ├── product/[pid].tsx # Product detail page
│   ├── cart.tsx        # Shopping cart page
│   ├── login.tsx       # Login page
│   ├── register.tsx    # Registration page
│   ├── api/            # API routes
│   └── ...
├── store/              # Redux store configuration
│   ├── index.ts        # Store setup
│   └── reducers/       # Redux reducers
├── types/              # TypeScript type definitions
├── utils/              # Utility functions and services
│   ├── services.ts     # API service functions
│   ├── data/           # Mock data
│   └── ...
├── layouts/            # Page layouts
└── assets/             # Static assets (CSS, icons)
```

## 🚀 Getting Started

### Prerequisites

- Node.js 18+
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone https://github.com/your-username/next-ecommerce.git
cd next-ecommerce
```

2. Install dependencies:
```bash
npm install
```

3. Run the development server:
```bash
npm run dev
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser.

## 📜 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run format` - Lint and format code

## 🏗️ Architecture

### State Management

The application uses Redux Toolkit for state management with the following slices:

- **Cart Reducer**: Manages shopping cart state (add/remove items, quantities)
- **User Reducer**: Handles user authentication state

State is persisted using Redux Persist to maintain cart contents across sessions.

### Components Structure

- **Layout Components**: Header, Footer, Main layout wrapper
- **Page Components**: Specific to each route (Home, Products, Cart, etc.)
- **Feature Components**: Product listings, cart items, forms, etc.
- **UI Components**: Reusable elements like buttons, inputs, etc.

### API Integration

The application includes API routes for:

- User authentication (login/register)
- Product data fetching
- Individual product details

Uses SWR for client-side data fetching with caching and revalidation.

## 🎨 Styling

- **SCSS Architecture**: Organized with partials for variables, mixins, and component styles
- **Responsive Design**: Mobile-first approach with breakpoints
- **Custom Fonts**: Icon fonts and typography setup
- **Component-based CSS**: Scoped styles for each component

## 🔧 Configuration

- **Next.js Config**: Custom webpack config for SCSS, image domains
- **TypeScript**: Strict type checking enabled
- **ESLint**: Code quality and consistency rules

## 📦 Dependencies

### Core Dependencies
- `next`: React framework
- `react` & `react-dom`: React library
- `@reduxjs/toolkit`: State management
- `redux-persist`: State persistence
- `sass`: CSS preprocessor

### UI Libraries
- `swiper`: Touch sliders/carousels
- `react-hook-form`: Form handling
- `react-select`: Select components
- `rc-slider`: Range sliders

### Utilities
- `lodash`: Utility functions
- `swr`: Data fetching
- `use-onclickoutside`: Click outside detection

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run tests and linting
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Built with Next.js and modern React patterns
- Inspired by modern ecommerce platforms
- Uses open-source libraries and tools
