# Space Portfolio - Quick Reference Guide

## ⚡ Quick Commands

### Development
```bash
npm run dev          # Start development server (http://localhost:3000)
npm run build        # Build for production
npm start            # Start production server
npm run lint         # Run ESLint
```

### Maintenance
```bash
npm install          # Install dependencies
npm update           # Update dependencies
npm audit            # Check for vulnerabilities
npm audit fix        # Fix vulnerabilities
```

### Troubleshooting
```bash
rm -rf node_modules  # Remove node_modules
rm -rf .next         # Clear Next.js cache
npm install          # Fresh install
npm run build        # Rebuild
```

---

## 📁 File Locations

| File | Purpose | Location |
|------|---------|----------|
| Site Config | Title, description, metadata | `config/index.ts` |
| Hero Section | Main heading and intro | `components/sub/hero-content.tsx` |
| Navigation | Menu items and links | `components/main/navbar.tsx` |
| Skills | Your skills list | `constants/index.ts` |
| Projects | Portfolio projects | `constants/index.ts` |
| Footer | Social links | `components/main/footer.tsx` |
| Colors | Color scheme | `tailwind.config.ts` |
| Animations | Motion settings | `lib/motion.ts` |
| Global Styles | CSS | `app/globals.css` |
| Favicon | Browser icon | `app/favicon.ico` |

---

## 🎨 Quick Customization

### Change Site Title
**File**: `config/index.ts`
```typescript
title: "Your Name | Space Portfolio"
```

### Change Hero Heading
**File**: `components/sub/hero-content.tsx`
```typescript
<h1>Your Heading Here</h1>
```

### Add Skills
**File**: `constants/index.ts`
```typescript
skills: ["React", "Next.js", "TypeScript"]
```

### Add Project
**File**: `constants/index.ts`
```typescript
{
  id: 1,
  name: "Project Name",
  description: "Description",
  image: "/images/project.png",
  source_code_link: "https://github.com/...",
}
```

### Update Social Links
**File**: `components/main/footer.tsx`
```typescript
{ icon: <FaGithub />, link: "https://github.com/yourprofile" }
```

### Change Primary Color
**File**: `tailwind.config.ts`
```typescript
colors: {
  primary: "#0066ff"
}
```

---

## 🚀 Deployment Quick Links

| Platform | Time | Difficulty | Link |
|----------|------|-----------|------|
| Vercel | 2-5 min | ⭐ Easy | https://vercel.com/new |
| Netlify | 5-10 min | ⭐ Easy | https://app.netlify.com |
| GitHub Pages | 10-15 min | ⭐⭐ Medium | https://pages.github.com |
| AWS Amplify | 10-15 min | ⭐⭐ Medium | https://aws.amazon.com/amplify |
| Railway | 5-10 min | ⭐ Easy | https://railway.app |
| Render | 5-10 min | ⭐ Easy | https://render.com |

---

## 📱 Component Structure

```
App
├── Navbar (Navigation)
├── Hero Section
│   ├── Hero Content
│   └── Star Background (3D)
├── Skills Section
│   ├── Skill Categories
│   └── Skill Items
├── Projects Section
│   ├── Project Cards
│   └── Project Links
├── Encryption/Contact Section
├── Footer
│   └── Social Links
```

---

## 🔧 Environment Setup

### Node.js Version
```bash
node --version  # Should be v18 or higher
```

### Install Dependencies
```bash
npm install --legacy-peer-deps
```

### Check Installation
```bash
npm list react next typescript
```

---

## 🎯 Common Tasks

### Add New Navigation Item
1. Edit `components/main/navbar.tsx`
2. Add item to `navItems` array
3. Create corresponding section in `app/page.tsx`

### Add New Skill Category
1. Edit `constants/index.ts`
2. Add new object to `SKILLS_DATA` array
3. Update `components/main/skills.tsx` if needed

### Add New Project
1. Add project image to `public/images/`
2. Edit `constants/index.ts`
3. Add project object to `PROJECTS_DATA` array

### Change Theme Color
1. Edit `tailwind.config.ts`
2. Update color values
3. Update `app/globals.css` if needed
4. Rebuild: `npm run build`

### Add Custom Font
1. Edit `app/layout.tsx`
2. Import font from `next/font/google`
3. Apply to body or specific elements

### Add Animation
1. Edit `lib/motion.ts`
2. Define animation object
3. Use in component with `motion.div`

---

## 🐛 Common Issues & Solutions

| Issue | Solution |
|-------|----------|
| Port 3000 in use | `lsof -ti:3000 \| xargs kill -9` |
| Dependencies error | `npm install --legacy-peer-deps` |
| Build fails | `rm -rf .next && npm run build` |
| TypeScript errors | Check file imports and types |
| Styling not applied | Clear cache: `npm run build` |
| Images not showing | Check path in `public/` folder |
| 3D background slow | Reduce star count in `star-background.tsx` |

---

## 📚 File Reference

### Key Files to Edit

1. **config/index.ts** - Site metadata
2. **constants/index.ts** - Skills and projects data
3. **components/sub/hero-content.tsx** - Hero section text
4. **components/main/navbar.tsx** - Navigation
5. **components/main/footer.tsx** - Social links
6. **tailwind.config.ts** - Colors and styling
7. **app/globals.css** - Global styles

### Don't Edit (Usually)

- `app/layout.tsx` - Root layout
- `app/page.tsx` - Main page structure
- `components/main/*.tsx` - Component structure
- `lib/motion.ts` - Animation utilities
- `package.json` - Dependencies

---

## 🔗 Important Links

| Resource | Link |
|----------|------|
| Next.js Docs | https://nextjs.org/docs |
| React Docs | https://react.dev |
| Tailwind CSS | https://tailwindcss.com |
| Three.js | https://threejs.org |
| Framer Motion | https://www.framer.com/motion |
| TypeScript | https://www.typescriptlang.org |
| Original Repository | https://github.com/sanidhyy/space-portfolio |

---

## ✅ Pre-Deployment Checklist

- [ ] All personal information updated
- [ ] All skills added
- [ ] All projects added with images
- [ ] Social links updated
- [ ] Colors customized
- [ ] Favicon updated
- [ ] Mobile responsive tested
- [ ] All links working
- [ ] Build successful: `npm run build`
- [ ] No console errors
- [ ] SEO meta tags updated

---

## 📞 Support Resources

- **Documentation**: Check `SETUP_GUIDE.md`, `CUSTOMIZATION_GUIDE.md`, `DEPLOYMENT_GUIDE.md`
- **Original Repository**: https://github.com/sanidhyy/space-portfolio
- **Stack Overflow**: Search for your specific issue
- **GitHub Issues**: Check existing issues in the repo

---

## 💡 Pro Tips

1. **Always test locally** before deploying
2. **Use version control** (Git) for changes
3. **Keep backups** of important files
4. **Optimize images** before adding to portfolio
5. **Test on mobile** devices regularly
6. **Monitor performance** after deployment
7. **Update content** regularly to keep fresh

---

**Need more help? Check the full guides or visit the original repository!** 🚀
