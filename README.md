# Premium Data Visualization Analyst Portfolio

A high-end, production-ready React portfolio featuring premium UI design, smooth animations, and sophisticated styling.

## Features

- ⚡ **React 18** with functional components
- 🎨 **Tailwind CSS** for styling with custom design system
- 🎬 **Framer Motion** for smooth animations
- 📱 **Fully Responsive** - Mobile, tablet, and desktop optimized
- 🚀 **Vite** for blazingly fast development and builds
- 🎯 **Premium Design** - Monochrome with cyan/orange accents
- ♿ **Accessible** - Semantic HTML and keyboard navigation

## Tech Stack

- React 18
- Vite
- Tailwind CSS
- Framer Motion
- Modern ES modules

## Getting Started

### Install Dependencies

```bash
npm install
```

### Development Server

```bash
npm run dev
```

Opens at `http://localhost:5173`

### Build for Production

```bash
npm run build
```

Creates optimized production build in `dist/`

## Project Structure

```
src/
├── components/
│   ├── Navigation.jsx
│   ├── Hero.jsx
│   ├── FeaturedWork.jsx
│   ├── ProjectCard.jsx
│   ├── ProjectModal.jsx
│   ├── About.jsx
│   ├── Skills.jsx
│   ├── Process.jsx
│   ├── Contact.jsx
│   └── Footer.jsx
├── App.jsx
├── main.jsx
└── index.css
```

## Design System

### Colors

- **Dark Background**: #0B0B0C
- **Dark Card**: #121214
- **Dark Border**: #1A1A1D
- **Light Text**: #EDEDED
- **Cyan Accent**: #22D3EE (highlights, links, focus)
- **Orange Accent**: #F97316 (metrics, emphasis)
- **Slate**: #8B8B8F (secondary text)

### Typography

- **Font**: Inter (loaded from rsms.me)
- **Sizes**: Responsive using `clamp()`
- **Hierarchy**: Large headlines, clean body text

## Sections

1. **Hero** - Eye-catching introduction with CTA
2. **Featured Work** - Case study cards with modal details
3. **About** - Professional background and approach
4. **Skills** - Grouped technical expertise with progress indicators
5. **Process** - 5-step methodology visualization
6. **Contact** - Call-to-action with contact options
7. **Footer** - Navigation and copyright

## Customization

Edit the following files to customize:

- **Colors**: `tailwind.config.js`
- **Content**: Update text in component files
- **Projects**: Modify projects array in `FeaturedWork.jsx`
- **Images**: Replace image URLs with your own

## Deployment

Build and deploy to Vercel, Netlify, or any static host:

```bash
npm run build
```

Upload the `dist/` folder.

## License

Personal use only.
# DVA_portfolio
