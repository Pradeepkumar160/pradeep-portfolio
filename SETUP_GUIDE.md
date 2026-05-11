# Space Portfolio - Complete Setup Guide

## 📋 Overview

This is a modern, professional space-themed portfolio website built with **Next.js 14**, **React 19**, **TypeScript**, **Tailwind CSS**, and **Three.js**. It features stunning animations, interactive 3D elements, and a fully responsive design.

## 🚀 Quick Start

### Prerequisites
- **Node.js** (v18 or higher)
- **npm** or **yarn** package manager
- **Git** (optional, for version control)

### Installation Steps

1. **Extract the project files**
   ```bash
   unzip space-portfolio-complete.zip
   cd space-portfolio-complete
   ```

2. **Install dependencies**
   ```bash
   npm install --legacy-peer-deps
   # OR
   yarn install --legacy-peer-deps
   ```

3. **Start the development server**
   ```bash
   npm run dev
   # OR
   yarn dev
   ```

4. **Open in browser**
   - Navigate to `http://localhost:3000`
   - The site will automatically reload as you make changes

### Build for Production

```bash
npm run build
npm start
# OR
yarn build
yarn start
```

## 📁 Project Structure

```
space-portfolio-complete/
├── app/                          # Next.js app directory
│   ├── layout.tsx               # Root layout with metadata
│   ├── page.tsx                 # Home page
│   ├── globals.css              # Global styles
│   ├── favicon.ico              # Browser tab icon
│   └── apple-icon.png           # iOS app icon
├── components/
│   ├── main/                    # Main page sections
│   │   ├── navbar.tsx           # Navigation bar
│   │   ├── hero.tsx             # Hero section
│   │   ├── star-background.tsx  # 3D star animation (Three.js)
│   │   ├── skills.tsx           # Skills showcase
│   │   ├── projects.tsx         # Projects portfolio
│   │   ├── encryption.tsx       # Encryption/contact section
│   │   └── footer.tsx           # Footer
│   └── sub/                     # Sub-components
│       ├── hero-content.tsx     # Hero content
│       ├── project-card.tsx     # Project card component
│       └── skill-data-provider.tsx  # Skills data
├── config/
│   └── index.ts                 # Site configuration (title, description, etc.)
├── constants/
│   └── index.ts                 # Global constants and data
├── lib/
│   ├── motion.ts                # Framer Motion animation utilities
│   └── utils.ts                 # Helper functions
├── public/                      # Static assets (images, icons, etc.)
├── package.json                 # Project dependencies
├── tsconfig.json                # TypeScript configuration
├── tailwind.config.ts           # Tailwind CSS configuration
├── next.config.js               # Next.js configuration
└── eslint.config.mjs            # ESLint configuration
```

## 🎨 Customization Guide

### 1. **Update Personal Information**

Edit `config/index.ts`:
```typescript
export const siteConfig: Metadata = {
  title: "Your Name | Space Portfolio",
  description: "Your professional description",
  authors: {
    name: "Your Name",
    url: "https://github.com/yourprofile",
  },
};
```

### 2. **Modify Hero Section**

Edit `components/main/hero.tsx` and `components/sub/hero-content.tsx`:
- Change the main heading and subtitle
- Update the call-to-action button text
- Modify the hero image/icon

### 3. **Add Your Skills**

Edit `constants/index.ts` to add your skills:
```typescript
export const SKILLS_DATA = [
  {
    category: "Frontend",
    skills: ["React", "Next.js", "TypeScript", "Tailwind CSS"],
    icon: <YourIcon />,
  },
  // Add more skills...
];
```

### 4. **Showcase Your Projects**

Edit `constants/index.ts` to add your projects:
```typescript
export const PROJECTS_DATA = [
  {
    id: 1,
    name: "Project Name",
    description: "Project description",
    image: "/path/to/image.png",
    source_code_link: "https://github.com/...",
  },
  // Add more projects...
];
```

### 5. **Update Social Links**

Edit `components/main/footer.tsx` to add your social media links:
```typescript
const socialLinks = [
  { icon: <GitHubIcon />, link: "https://github.com/yourprofile" },
  { icon: <LinkedInIcon />, link: "https://linkedin.com/in/yourprofile" },
  // Add more links...
];
```

### 6. **Customize Colors**

Edit `tailwind.config.ts` to change the color scheme:
```typescript
export default {
  theme: {
    extend: {
      colors: {
        primary: "#your-color",
        secondary: "#your-color",
      },
    },
  },
};
```

### 7. **Update Navigation Menu**

Edit `components/main/navbar.tsx` to modify navigation links and branding.

## 🛠️ Tech Stack Details

| Technology | Version | Purpose |
|-----------|---------|---------|
| **Next.js** | 16.2.5 | React framework for production |
| **React** | 19.2.6 | UI library |
| **TypeScript** | ^6 | Type safety |
| **Tailwind CSS** | ^3.3.0 | Utility-first CSS framework |
| **Three.js** | ^0.184.0 | 3D graphics library |
| **Framer Motion** | ^12.38.0 | Animation library |
| **React Icons** | ^5.6.0 | Icon library |
| **React Three Fiber** | ^9.6.1 | React renderer for Three.js |
| **React Three Drei** | ^10.7.7 | Useful helpers for React Three Fiber |

## 📦 Key Dependencies

### Production Dependencies
- `@heroicons/react` - Beautiful hand-crafted SVG icons
- `@react-three/drei` - Useful helpers for React Three Fiber
- `@react-three/fiber` - React renderer for Three.js
- `clsx` - Utility for constructing className strings
- `framer-motion` - Production-ready animation library
- `react-icons` - Popular icon library
- `react-intersection-observer` - Intersection Observer API wrapper
- `tailwind-merge` - Merge Tailwind CSS classes

### Development Dependencies
- TypeScript types for Node.js and React
- ESLint for code quality
- PostCSS for CSS processing
- Tailwind CSS for styling

## 🚀 Deployment Options

### Deploy on Vercel (Recommended)
```bash
npm i -g vercel
vercel
```

### Deploy on Netlify
1. Connect your GitHub repository to Netlify
2. Set build command: `npm run build`
3. Set publish directory: `.next`

### Deploy on GitHub Pages
1. Update `next.config.js` for static export
2. Run `npm run build`
3. Push the `out` directory to your GitHub Pages branch

### Deploy on Traditional Hosting
```bash
npm run build
npm start
```

## 🔧 Available Scripts

```bash
# Development server
npm run dev

# Production build
npm run build

# Start production server
npm start

# Run ESLint
npm run lint
```

## 📱 Responsive Design

The portfolio is fully responsive and works perfectly on:
- 📱 Mobile devices (320px and up)
- 📱 Tablets (768px and up)
- 💻 Desktops (1024px and up)
- 🖥️ Large screens (1440px and up)

## 🎯 Performance Optimization

- **Image Optimization**: Uses Next.js Image component
- **Code Splitting**: Automatic with Next.js
- **CSS Optimization**: Tailwind CSS purging unused styles
- **Font Optimization**: Google Fonts with next/font
- **3D Optimization**: Three.js with efficient rendering

## 🐛 Troubleshooting

### Port Already in Use
```bash
# Kill process on port 3000
lsof -ti:3000 | xargs kill -9
# Then restart
npm run dev
```

### Dependencies Issues
```bash
# Clear cache and reinstall
rm -rf node_modules package-lock.json
npm install --legacy-peer-deps
```

### Build Errors
```bash
# Clean build
rm -rf .next
npm run build
```

## 📚 Learning Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [React Documentation](https://react.dev)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [Three.js Documentation](https://threejs.org/docs)
- [Framer Motion Documentation](https://www.framer.com/motion)

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 💡 Tips & Best Practices

1. **Keep components modular** - Make reusable components
2. **Use TypeScript** - Leverage type safety
3. **Optimize images** - Use Next.js Image component
4. **Test responsiveness** - Check on multiple devices
5. **Monitor performance** - Use Lighthouse and Web Vitals
6. **Version control** - Use Git for tracking changes
7. **Environment variables** - Use `.env.local` for sensitive data

## 🆘 Getting Help

- Check the GitHub Issues section
- Review the documentation files
- Consult the original repository
- Search Stack Overflow for similar issues

---

**Happy coding! 🚀**

For more information, visit the original repository:
https://github.com/sanidhyy/space-portfolio
