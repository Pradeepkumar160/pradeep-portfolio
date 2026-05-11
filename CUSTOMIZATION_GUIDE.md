# Space Portfolio - Customization Guide

## 🎯 Complete Customization Instructions

This guide will help you personalize every aspect of your space portfolio to make it truly yours.

---

## 1️⃣ Basic Information

### Update Site Title and Description

**File**: `config/index.ts`

```typescript
import type { Metadata } from "next";

export const siteConfig: Metadata = {
  title: "Your Name | Space Portfolio",  // Change this
  description: "Your professional tagline or description here",  // Change this
  keywords: [
    "your", "keywords", "here",  // Update with your skills/keywords
  ] as Array<string>,
  authors: {
    name: "Your Name",  // Change this
    url: "https://github.com/yourprofile",  // Change this
  },
} as const;
```

---

## 2️⃣ Hero Section

### Update Main Heading and Subtitle

**File**: `components/sub/hero-content.tsx`

Look for the main heading text and update it:

```typescript
// Change from:
<h1 className="text-white text-6xl font-bold">
  Providing <span className="text-blue-500">the best</span> project experience.
</h1>

// To your own text:
<h1 className="text-white text-6xl font-bold">
  Building <span className="text-blue-500">amazing</span> digital experiences.
</h1>
```

Update the description:

```typescript
// Change from:
<p className="text-gray-400 text-lg">
  I'm a Full Stack Software Engineer with experience in Website, Mobile, and Software development.
</p>

// To your description:
<p className="text-gray-400 text-lg">
  Your professional description goes here. Highlight your expertise and what you offer.
</p>
```

---

## 3️⃣ Navigation Bar

### Update Navigation Links

**File**: `components/main/navbar.tsx`

Find the navigation links section and update:

```typescript
const navItems = [
  { label: "About me", href: "#about" },
  { label: "Skills", href: "#skills" },
  { label: "Projects", href: "#projects" },
  { label: "Contact", href: "#contact" },
  // Add or remove items as needed
];
```

### Update Logo/Brand Name

In the same file, look for the brand/logo section and update it with your name or brand.

---

## 4️⃣ Skills Section

### Add Your Skills

**File**: `constants/index.ts`

Find the skills data and update:

```typescript
export const SKILLS_DATA = [
  {
    category: "Frontend",
    skills: [
      "React",
      "Next.js",
      "TypeScript",
      "Tailwind CSS",
      "Framer Motion",
      // Add your frontend skills
    ],
  },
  {
    category: "Backend",
    skills: [
      "Node.js",
      "Express",
      "MongoDB",
      "PostgreSQL",
      // Add your backend skills
    ],
  },
  {
    category: "Tools & Platforms",
    skills: [
      "Git",
      "Docker",
      "AWS",
      "Vercel",
      // Add your tools
    ],
  },
  // Add more categories as needed
];
```

---

## 5️⃣ Projects Section

### Add Your Projects

**File**: `constants/index.ts`

Find the projects data and update:

```typescript
export const PROJECTS_DATA = [
  {
    id: 1,
    name: "Project Name",
    description: "Brief description of what your project does",
    image: "/images/project1.png",  // Add your project image
    source_code_link: "https://github.com/yourprofile/project1",
    live_link: "https://project1.com",  // Optional
    technologies: ["React", "Node.js", "MongoDB"],
  },
  {
    id: 2,
    name: "Another Project",
    description: "Another project description",
    image: "/images/project2.png",
    source_code_link: "https://github.com/yourprofile/project2",
    technologies: ["Next.js", "Tailwind", "PostgreSQL"],
  },
  // Add more projects
];
```

### Add Project Images

1. Create an `images` folder in the `public` directory if it doesn't exist
2. Add your project images there
3. Reference them in the projects data above

---

## 6️⃣ Social Links

### Update Social Media Links

**File**: `components/main/footer.tsx`

Find the social links section and update:

```typescript
const socialLinks = [
  {
    icon: <FaGithub />,
    link: "https://github.com/yourprofile",
    label: "GitHub",
  },
  {
    icon: <FaLinkedin />,
    link: "https://linkedin.com/in/yourprofile",
    label: "LinkedIn",
  },
  {
    icon: <FaTwitter />,
    link: "https://twitter.com/yourprofile",
    label: "Twitter",
  },
  {
    icon: <FaEnvelope />,
    link: "mailto:your.email@example.com",
    label: "Email",
  },
  // Add or remove social links
];
```

---

## 7️⃣ Color Scheme

### Customize Colors

**File**: `tailwind.config.ts`

```typescript
export default {
  theme: {
    extend: {
      colors: {
        // Update these colors
        primary: "#0066ff",      // Primary accent color
        secondary: "#00d4ff",    // Secondary accent color
        dark: "#030014",         // Dark background
        light: "#ffffff",        // Light text
      },
      backgroundColor: {
        // Update background colors
        dark: "#030014",
        card: "#0f0f2e",
      },
    },
  },
};
```

### Update Global Styles

**File**: `app/globals.css`

You can add custom CSS here for additional styling:

```css
:root {
  --primary-color: #0066ff;
  --secondary-color: #00d4ff;
  --dark-bg: #030014;
}

/* Add your custom styles */
body {
  background-color: var(--dark-bg);
  color: #ffffff;
}
```

---

## 8️⃣ Favicon and Icons

### Update Favicon

Replace `app/favicon.ico` with your own favicon file.

### Update Apple Icon

Replace `app/apple-icon.png` with your own icon (recommended size: 180x180px).

### Update Other Icons

Replace icons in the `public` directory with your own branding assets.

---

## 9️⃣ Animations

### Customize Framer Motion Animations

**File**: `lib/motion.ts`

Adjust animation settings:

```typescript
export const fadeInUp = {
  initial: { opacity: 0, y: 20 },
  animate: { opacity: 1, y: 0 },
  transition: { duration: 0.5 },
};

export const slideInLeft = {
  initial: { opacity: 0, x: -50 },
  animate: { opacity: 1, x: 0 },
  transition: { duration: 0.6 },
};

// Add or modify animations as needed
```

### Customize Three.js Background

**File**: `components/main/star-background.tsx`

Adjust the star animation parameters:

```typescript
// Star count, speed, size, etc.
const starCount = 1000;  // Increase for more stars
const speed = 0.001;     // Adjust animation speed
```

---

## 🔟 Contact Section

### Update Contact Information

**File**: `components/main/encryption.tsx`

Update the contact form and information:

```typescript
// Update contact email
const contactEmail = "your.email@example.com";

// Update contact message
const contactMessage = "Feel free to reach out to me for any inquiries!";
```

---

## 1️⃣1️⃣ SEO Optimization

### Update Meta Tags

**File**: `app/layout.tsx`

```typescript
export const metadata: Metadata = {
  title: "Your Name | Space Portfolio",
  description: "Your professional description for search engines",
  keywords: ["your", "keywords", "here"],
  openGraph: {
    title: "Your Name | Space Portfolio",
    description: "Your professional description",
    url: "https://yourportfolio.com",
    siteName: "Your Portfolio",
    images: [
      {
        url: "https://yourportfolio.com/og-image.png",
        width: 1200,
        height: 630,
      },
    ],
  },
};
```

---

## 1️⃣2️⃣ Deployment Configuration

### Update Deployment Settings

**File**: `next.config.js`

```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  // Add your deployment configuration
  basePath: "",  // Leave empty for root domain
  trailingSlash: false,
};

module.exports = nextConfig;
```

---

## 1️⃣3️⃣ Environment Variables

### Create `.env.local` File

In the root directory, create `.env.local`:

```bash
# Add any API keys or sensitive data
NEXT_PUBLIC_SITE_URL=https://yourportfolio.com
NEXT_PUBLIC_ANALYTICS_ID=your-analytics-id
```

---

## 🎨 Advanced Customization

### Add New Sections

1. Create a new component in `components/main/`
2. Add it to `app/page.tsx`
3. Style it with Tailwind CSS
4. Add animations with Framer Motion

### Modify Responsive Breakpoints

Edit `tailwind.config.ts`:

```typescript
theme: {
  screens: {
    'sm': '640px',
    'md': '768px',
    'lg': '1024px',
    'xl': '1280px',
    '2xl': '1536px',
  },
}
```

### Add Custom Fonts

**File**: `app/layout.tsx`

```typescript
import { Poppins, JetBrains_Mono } from "next/font/google";

const poppins = Poppins({ subsets: ["latin"], weight: ["400", "600", "700"] });
const jetbrains = JetBrains_Mono({ subsets: ["latin"] });
```

---

## ✅ Customization Checklist

- [ ] Update site title and description
- [ ] Change hero section heading and subtitle
- [ ] Add your skills
- [ ] Add your projects with images
- [ ] Update social media links
- [ ] Customize color scheme
- [ ] Update favicon and icons
- [ ] Modify animations (optional)
- [ ] Update contact information
- [ ] Optimize SEO meta tags
- [ ] Test on mobile devices
- [ ] Deploy to your hosting platform

---

## 💡 Pro Tips

1. **Keep It Simple**: Don't overcomplicate the design
2. **Use High-Quality Images**: Project images should be professional
3. **Update Regularly**: Keep your portfolio current
4. **Test Everything**: Check all links and forms
5. **Mobile First**: Always test on mobile devices
6. **Performance**: Optimize images and lazy load components
7. **Accessibility**: Ensure good color contrast and keyboard navigation

---

## 🆘 Need Help?

- Check the `SETUP_GUIDE.md` for installation help
- Review the original repository: https://github.com/sanidhyy/space-portfolio
- Consult Next.js documentation: https://nextjs.org/docs
- Check Tailwind CSS docs: https://tailwindcss.com/docs

---

**Happy customizing! 🚀**
