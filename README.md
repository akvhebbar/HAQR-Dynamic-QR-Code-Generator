# HAQR - Dynamic QR Code Generator

A powerful, feature-rich web application for generating, customizing, and tracking dynamic QR codes with comprehensive analytics. Built with modern React technologies and Firebase backend.

🌐 **Live Demo**: [https://haqrweb.vercel.app/](https://haqrweb.vercel.app/)

---

## 📋 Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Key Components](#key-components)
- [Authentication](#authentication)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [License](#license)

---

## ✨ Features

### Core QR Code Generation
- **Dynamic QR Code Generation** - Generate QR codes for various data types (URLs, Text, WiFi, SMS, Email, Calendar, Geolocation, etc.)
- **Advanced Customization** - Customize colors, patterns, shapes, and add logos to QR codes
- **Multiple QR Types Support**:
  - URL/Website links
  - Plain text
  - WiFi credentials
  - Phone numbers (SMS)
  - Email addresses with subject and body
  - Calendar events
  - Geographic locations (Latitude/Longitude)
  - Custom data

### Styling Options
- **QR Code Shapes** - Square, Circle, Triangle, Hexagon, and more shape options
- **Pattern Designs** - Multiple decorative pattern options
- **Style Presets** - Pre-built style themes (Neon Glow, Classic, Modern, etc.)
- **Logo Support** - Upload and embed custom logos in QR codes
- **Color Customization** - Full control over QR code and background colors

### Analytics & Tracking
- **Real-time Analytics Dashboard** - Track QR code scans and interactions
- **Scan Tracking** - Monitor detailed information about each scan
- **Geographic Data** - Analyze scan locations and patterns
- **Performance Metrics** - View engagement statistics and insights

### User Management
- **User Authentication** - Secure login and signup with Firebase
- **User Dashboard** - Personal dashboard to manage QR codes
- **Premium Plans** - Tiered pricing plans with different features
- **Freemium Model** - Free tier with essential features

### Premium Features
- **Advanced Analytics** - Enhanced tracking and reporting
- **Extended Storage** - More QR code storage capacity
- **Priority Support** - Dedicated customer support
- **Custom Branding** - White-label options

---

## 🛠 Tech Stack

### Frontend
- **React 18.3.1** - Latest React library for UI development
- **React Router DOM 6.28.2** - Client-side routing and navigation
- **Tailwind CSS 3.4.17** - Utility-first CSS framework for styling
- **Framer Motion 12.0.5** - Animation and motion library
- **Recharts 2.13.3** - Chart library for analytics visualization
- **Lucide React 0.456.0** - Icon library
- **Heroicons React 2.1.5** - Additional icon components

### QR Code Libraries
- **QR Code Styling 1.9.1** - Advanced QR code customization
- **QRCode React 4.1.0** - React component for QR generation
- **React QR Code 2.0.15** - Alternative QR code component
- **QRCode SVG 1.1.0** - SVG-based QR code generation

### Backend & Authentication
- **Firebase 11.2.0** - Backend-as-a-Service platform
- **React Firebase Hooks 5.1.1** - Custom hooks for Firebase integration

### Build & Development Tools
- **React Scripts 5.0.1** - Create React App build tools
- **PostCSS 8.5.1** - CSS transformation tool
- **Autoprefixer 10.4.20** - CSS vendor prefixing
- **Styled Components 6.1.14** - CSS-in-JS library

### Utilities
- **Axios 1.7.7** - HTTP client for API calls
- **AJV 8.17.1** - JSON schema validator
- **Web Vitals 2.1.4** - Performance monitoring

---

## 📁 Project Structure

```
HAQR-Dynamic-QR-Code-Generator/
├── public/                          # Static public files
│   ├── index.html                  # Main HTML file
│   ├── manifest.json               # PWA manifest
│   ├── robots.txt                  # SEO robots file
│   ├── sms.js                      # SMS integration script
│   └── stickers/                   # Sticker assets
├── src/
│   ├── components/                 # Reusable React components
│   │   ├── QRCodeGenerator.js      # Main QR code generator component
│   │   ├── Analytics.js             # Analytics dashboard component
│   │   ├── LoginPage.js             # User login component
│   │   ├── Signup.js                # User registration component
│   │   ├── Layout.js                # Main layout wrapper
│   │   ├── Navbar.js                # Navigation bar
│   │   ├── PurschasePlans.js        # Pricing/Premium plans page
│   │   ├── landing.js               # Landing page component
│   │   ├── pattern.js               # Pattern selection component
│   │   ├── firebase.js              # Firebase configuration
│   │   ├── QRCode.js                # QR code display component
│   │   └── QRCodeGenerator.css      # Component specific styles
│   ├── pages/                       # Page-level components
│   │   ├── Home.js                  # Home page
│   │   ├── QrCode.js                # QR code generation page
│   │   ├── Dashboard.js             # User dashboard
│   │   ├── AnalyticsPage.js         # Analytics page
│   │   ├── BufferLoader.js          # Loading component
│   │   └── firebase.js              # Firebase utilities
│   ├── App.js                       # Main application component with routing
│   ├── App.css                      # Global app styles
│   ├── index.js                     # React DOM entry point
│   ├── index.css                    # Global styles
│   └── reportWebVitals.js           # Performance monitoring
├── inc/                             # Include/utility files
├── Qrcode.js                        # Additional QR code utility
├── key.json                         # Firebase configuration (keep secure)
├── package.json                     # Project dependencies and scripts
├── tailwind.config.js               # Tailwind CSS configuration
├── postcss.config.js                # PostCSS configuration
└── README.md                        # This file
```

---

## 🚀 Installation

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn package manager
- Firebase account (for backend services)

### Setup Steps

1. **Clone the Repository**
   ```bash
   git clone https://github.com/yourusername/HAQR-Dynamic-QR-Code-Generator.git
   cd HAQR-Dynamic-QR-Code-Generator
   ```

2. **Install Dependencies**
   ```bash
   npm install
   ```

3. **Configure Firebase**
   - Create a Firebase project at [https://console.firebase.google.com](https://console.firebase.google.com)
   - Copy your Firebase configuration
   - Create or update `src/components/firebase.js` with your credentials
   - Update `key.json` with your Firebase service account key (keep this private!)

4. **Environment Setup**
   Create a `.env.local` file in the root directory (if needed):
   ```
   REACT_APP_FIREBASE_API_KEY=your_api_key
   REACT_APP_FIREBASE_AUTH_DOMAIN=your_auth_domain
   REACT_APP_FIREBASE_PROJECT_ID=your_project_id
   ```

5. **Start Development Server**
   ```bash
   npm start
   ```
   The application will open at [http://localhost:3000](http://localhost:3000)

---

## 📖 Usage

### Creating a QR Code

1. **Navigate to QR Code Generator**
   - Click on "Generate QR Code" from the main menu or home page

2. **Select QR Type**
   - Choose from URL, Text, WiFi, SMS, Email, Calendar, or Geolocation

3. **Enter Data**
   - Fill in the required information for your selected QR type

4. **Customize Appearance**
   - Select QR shape (Square, Circle, Triangle, Hexagon, etc.)
   - Choose a style preset
   - Apply custom colors
   - Upload and position a logo (optional)
   - Select decorative patterns

5. **Download QR Code**
   - Preview your QR code
   - Download as PNG, SVG, or other formats
   - Print or share digitally

### Tracking Analytics

1. **Access Analytics Dashboard**
   - Log in to your account
   - Navigate to Analytics or Dashboard

2. **View Metrics**
   - Monitor total scans and unique scans
   - Track geographic data of scan locations
   - View scan trends and patterns
   - Analyze engagement metrics

### Managing Premium Plans

1. **View Pricing Plans**
   - Navigate to Pricing from the main menu
   - Choose a plan that fits your needs

2. **Upgrade Account**
   - Select "Upgrade" or "Get Started"
   - Complete the payment process
   - Unlock premium features

---

## 🔑 Key Components

### QRCodeGenerator Component
The main component for generating QR codes. Handles:
- Input type selection
- Data collection
- QR code customization
- Style and pattern management
- Logo upload and positioning
- Canvas rendering and export

### Analytics Component
Displays user analytics and engagement metrics:
- Scan statistics and trends
- Geographic distribution of scans
- Device and browser information
- Time-based analysis

### Authentication Components
- **LoginPage.js** - User login interface with Firebase authentication
- **Signup.js** - User registration and account creation
- **firebase.js** - Firebase configuration and auth utilities

### Layout & Navigation
- **Layout.js** - Main application wrapper with persistent layout
- **Navbar.js** - Navigation bar with user menu and routing

---

## 🔐 Authentication

The application uses **Firebase Authentication** for secure user management:

- **Email/Password Authentication** - Secure sign-up and login
- **User Profiles** - Store user preferences and settings
- **Protected Routes** - Authenticated-only features
- **Session Management** - Automatic logout and session handling

---

## 🌍 Deployment

### Deployed Version
The application is currently deployed on **Vercel**:
- **Live URL**: [https://haqrweb.vercel.app/](https://haqrweb.vercel.app/)
- **Status**: Active and running

### Deploying to Vercel

1. **Connect Your Repository**
   - Push your code to GitHub
   - Connect your GitHub repository to Vercel

2. **Configure Build Settings**
   ```
   Build Command: npm run build
   Output Directory: build
   ```

3. **Deploy**
   - Vercel automatically deploys on every push to main branch

### Environment Variables on Vercel
- Add Firebase credentials in Vercel project settings
- Set environment variables for production

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Code Style
- Follow React best practices
- Use meaningful variable and component names
- Add comments for complex logic
- Keep components modular and reusable

---

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 🙋 Support & Feedback

For questions, bug reports, or feature requests:
- Open an issue on GitHub
- Contact through the application's support page
- Check the documentation for more details

---

## 🔄 Recent Updates

- ✅ Firebase authentication integration
- ✅ Advanced QR code customization options
- ✅ Real-time analytics dashboard
- ✅ Premium pricing plans
- ✅ User dashboard implementation
- ✅ Vercel deployment

---

**Built with ❤️ by the HAQR Team**

*Transform your QR codes. Track your impact. Scale your business.*
