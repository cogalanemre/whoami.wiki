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