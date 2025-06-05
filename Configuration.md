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