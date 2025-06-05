# Installation Guide

## Prerequisites

- Node.js (v18 or higher)
- npm (v9 or higher)
- Git

## Step-by-Step Installation

1. Clone the repository:
```bash
git clone https://github.com/cogalanemre/whoami.git
cd whoami
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser.

## Common Issues

### Node Version Issues
If you encounter any issues related to Node.js version, make sure you're using Node.js v18 or higher.

### Dependency Installation Issues
If you face any issues while installing dependencies, try:
```bash
npm cache clean --force
npm install
```
```

**Configuration.md:**
```markdown
# Configuration Guide

## Overview

WhoAmI uses two main configuration files:
- `src/config/config.json`: General site settings
- `src/config/resume.json`: Resume/CV information

## config.json

This file contains general site settings:

```json
{
  "site": {
    "title": "Your Name",
    "description": "Your site description",
    "url": "https://your-domain.com"
  },
  "social": {
    "github": "your-github-username",
    "linkedin": "your-linkedin-url",
    "twitter": "your-twitter-handle"
  }
}
```

## resume.json

This file contains your professional information:

```json
{
  "basics": {
    "name": "Your Name",
    "label": "Your Title",
    "email": "your@email.com"
  },
  "work": [
    {
      "company": "Company Name",
      "position": "Position",
      "startDate": "YYYY-MM",
      "endDate": "YYYY-MM"
    }
  ]
}
```

## Language Configuration

The project supports multiple languages. Language files are located in `src/locales/`.
```

**Deployment.md:**
```markdown
# Deployment Guide

## Deploying to Vercel

1. Install Vercel CLI:
```bash
npm i -g vercel
```

2. Login to Vercel:
```bash
vercel login
```

3. Deploy:
```bash
vercel
```

## Environment Variables

The following environment variables can be set in your Vercel project settings:

- `NEXT_PUBLIC_SITE_URL`: Your site's URL
- `NEXT_PUBLIC_GA_ID`: Google Analytics ID (optional)

## Custom Domain

1. Add your domain in Vercel project settings
2. Configure DNS settings as per Vercel's instructions
3. Wait for DNS propagation (can take up to 48 hours)
```

**Contributing.md:**
```markdown
# Contributing Guide

## How to Contribute

1. Fork the repository
2. Create your feature branch:
```bash
git checkout -b feature/amazing-feature
```

3. Commit your changes:
```bash
git commit -m 'feat: Add some amazing feature'
```

4. Push to the branch:
```bash
git push origin feature/amazing-feature
```

5. Open a Pull Request

## Code Style

- Follow the existing code style
- Use TypeScript for all new code
- Write meaningful commit messages
- Add tests for new features

## Pull Request Process

1. Update the README.md with details of changes if needed
2. Update the documentation if needed
3. The PR will be merged once you have the sign-off of at least one other developer
```

Bu wiki sayfalarını oluşturmak için:

1. GitHub projenizin ana sayfasına gidin
2. "Wiki" sekmesine tıklayın
3. "Create the first page" butonuna tıklayın
4. Her bir sayfa için yukarıdaki içerikleri kopyalayıp yapıştırın
5. Sayfaları kaydedin

Wiki sayfalarını oluşturduktan sonra, README.md dosyasına wiki linkini ekleyebiliriz. İsterseniz README.md'yi güncelleyebilirim.