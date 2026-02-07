# UK Arms Exports Data Visualization

An interactive, mobile-responsive data visualization exploring UK arms export statistics from 2020-2024.

## Features

- 📊 **Interactive Charts**: Regional distribution, sector breakdown, and temporal trends
- 📱 **Mobile Optimized**: Fully responsive design that works beautifully on all devices
- 🎨 **Modern Design**: Clean, dark-themed interface with smooth animations
- 🔍 **Context & Analysis**: Key insights and humanitarian concerns highlighted
- ⚡ **Fast Loading**: Pure HTML/CSS/JS with Chart.js - no build step required

## Data Sources

- UK House of Commons Library Research Briefings
- Stockholm International Peace Research Institute (SIPRI) Arms Transfer Database
- Action on Armed Violence (AOAV) Reports
- Export Control Joint Unit (ECJU) Statistics

## Deploy to Netlify

### Option 1: Drag & Drop
1. Go to [Netlify Drop](https://app.netlify.com/drop)
2. Drag the entire project folder into the upload area
3. Your site will be live instantly with a random URL
4. Optionally customize the site name in Netlify settings

### Option 2: Git-Based Deployment
1. Create a new repository on GitHub
2. Push this code to your repository:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: UK arms exports visualization"
   git remote add origin YOUR_REPO_URL
   git push -u origin main
   ```
3. Log in to [Netlify](https://app.netlify.com)
4. Click "Add new site" → "Import an existing project"
5. Select GitHub and authorize Netlify
6. Choose your repository
7. Click "Deploy site" (no build settings needed - it's static HTML!)

### Option 3: Netlify CLI
```bash
npm install -g netlify-cli
netlify login
netlify deploy --prod
```

## Local Development

Simply open `index.html` in your browser. No build process required!

## File Structure

```
.
├── index.html       # Main visualization page
├── netlify.toml     # Netlify configuration
└── README.md        # This file
```

## Key Statistics Featured

- **Global Ranking**: 7th largest arms exporter (2020-2024)
- **Global Market Share**: 3.6% of total volume
- **2023 Orders**: £14.5 billion in defence orders
- **Destinations**: 84 countries received UK arms (2021-2024)
- **Top Sector**: Aerospace (56% of total exports)
- **Top Region**: Europe (34% of exports)

## Humanitarian Context

The visualization includes important context about:
- Countries using UK-supplied weapons in conflicts
- Arms Trade Treaty obligations
- Human rights concerns in recipient countries
- Civilian casualty data from conflict zones

## Technologies Used

- **Chart.js 4.4.0**: Interactive charts and graphs
- **Vanilla JavaScript**: No frameworks, fast and lightweight
- **CSS Grid & Flexbox**: Responsive layout system
- **Modern CSS**: Custom properties, gradients, animations

## Browser Support

- Chrome/Edge: Latest 2 versions
- Firefox: Latest 2 versions
- Safari: Latest 2 versions
- Mobile Safari/Chrome: iOS 12+, Android 5+

## License

Data sourced from public government and research institutions. Visualization code is provided for educational and informational purposes.

## Updates

Last updated: February 2026

For the most current data, consult:
- [UK Parliament Research Briefings](https://commonslibrary.parliament.uk/research-briefings/cbp-8310/)
- [SIPRI Arms Transfer Database](https://www.sipri.org/databases/armstransfers)

---

Built with concern for transparency and accountability in international arms trade.
