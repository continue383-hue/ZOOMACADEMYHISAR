# ZOOM ACADEMY Website

A modern, responsive website for ZOOM ACADEMY coaching institute in Hisar, Haryana.

## Tech Stack
- React.js
- Tailwind CSS
- Shadcn/UI Components

## Local Development

```bash
# Install dependencies
yarn install

# Start development server
yarn start

# Build for production
yarn build
```

## Deployment

### Option 1: Vercel (Recommended - Easiest)

1. Go to [vercel.com](https://vercel.com) and sign up/login
2. Click "Add New Project"
3. Import your GitHub repository
4. Configure:
   - **Framework Preset**: Create React App
   - **Build Command**: `yarn build`
   - **Output Directory**: `build`
5. Click "Deploy"

### Option 2: Render

1. Go to [render.com](https://render.com) and sign up/login
2. Click "New +" → "Static Site"
3. Connect your GitHub repository
4. Configure:
   - **Name**: zoom-academy
   - **Build Command**: `yarn install && yarn build`
   - **Publish Directory**: `build`
5. Click "Create Static Site"

### Option 3: Netlify

1. Go to [netlify.com](https://netlify.com) and sign up/login
2. Click "Add new site" → "Import an existing project"
3. Connect your GitHub repository
4. Configure:
   - **Build Command**: `yarn build`
   - **Publish Directory**: `build`
5. Click "Deploy site"

## Environment Variables

No environment variables are required for the frontend deployment.

## Features
- Responsive design (mobile, tablet, desktop)
- Triple Dhamaka success showcase
- Student results section
- Course information
- Contact form with WhatsApp integration
- Floating call button
- YouTube video embeds
- Google Maps integration

## Contact
- Phone: 99911-29789, 86070-29789
- Address: Gali No. 2, Rishi Nagar, Near Bus Stand, Hisar – 125001
