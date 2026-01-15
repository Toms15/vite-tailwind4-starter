# Vite + Tailwind CSS 4 Starter

A minimal, modern starter template for building static websites with Vite and Tailwind CSS 4.

## ✨ Features

- ⚡️ **Vite** - Lightning-fast development server and optimized builds
- 🎨 **Tailwind CSS 4** - Latest version with native CSS configuration via `@theme`
- 📦 **Zero Config** - Ready to use out of the box
- 🚀 **Production Ready** - Optimized build with asset hashing
- 🔥 **Hot Module Replacement** - Instant feedback during development

## 📋 Prerequisites

- Node.js 18+ 
- npm or yarn

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Toms15/vite-tailwind4-starter.git
cd vite-tailwind4-starter
```

### 2. Install dependencies

```bash
npm install
```

### 3. Start development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## 📦 Build for Production

```bash
npm run build
```

This will generate optimized files in the `dist` folder.

### Preview production build

```bash
npm run preview
```

## 📁 Project Structure

```
vite-tailwind4-starter/
├── public/          # Static assets (copied to dist)
├── src/
│   ├── main.js      # JavaScript entry point
│   └── style.css    # Tailwind CSS and custom styles
├── index.html       # HTML entry point
├── vite.config.js   # Vite configuration
└── package.json
```

## 🎨 Customizing Tailwind

With Tailwind CSS 4, you customize your design system directly in CSS using the `@theme` directive:

```css
@import "tailwindcss";

@theme {
  --color-primary: #3b82f6;
  --color-secondary: #8b5cf6;
}
```

No JavaScript configuration file needed!

## 📝 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build locally

## 🔧 Configuration

### Base Path

If your site will be deployed to a subdirectory, update `vite.config.js`:

```javascript
export default defineConfig({
  plugins: [tailwindcss()],
  base: '/your-subdirectory/', // or './' for relative paths
})
```

## 🌐 Deployment

### Static Hosting (Netlify, Vercel, GitHub Pages)

1. Build the project: `npm run build`
2. Deploy the `dist` folder

### GitHub Pages

Add to `vite.config.js`:

```javascript
base: '/vite-tailwind4-starter/', // your repo name
```

Then follow GitHub Pages deployment instructions.

## 📚 Resources

- [Vite Documentation](https://vitejs.dev/)
- [Tailwind CSS 4 Beta](https://tailwindcss.com/docs/installation/using-vite)

## 📄 License

MIT

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

---

Made with ❤️ by [Toms15](https://github.com/Toms15)
