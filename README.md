# MS Enterprises - Luminous Solar Distributor Website

A modern, responsive website for MS Enterprises, an authorized Luminous Solar distributor in Rishikesh, Uttarakhand.

## Features

- 🏠 **Home Page** with hero section and key features
- 📖 **About Us** section highlighting the business
- 🛍️ **Products Section** showcasing solar panels, inverters, batteries, charge controllers, and packages
- 🔧 **Services Section** detailing consultation, installation, and support services
- 📞 **Contact Section** with contact form and business information
- 📱 **Fully Responsive** design that works on all devices
- ⚡ **Fast & Modern** with smooth animations and interactions

## File Structure

```
Ms_Enterprises/
├── index.html      # Main HTML file
├── styles.css      # CSS styling
├── script.js       # JavaScript for interactivity
└── README.md       # This file
```

## Getting Started

### Option 1: Open Directly
Simply open `index.html` in your web browser to view the website.

### Option 2: Local Development Server
For a better development experience, you can use a local server:

**Using Python:**
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

**Using Node.js (with http-server):**
```bash
npx http-server
```

Then open `http://localhost:8000` in your browser.

## Customization

### Updating Contact Information
Edit the contact section in `index.html`:
- Update phone numbers
- Update email address
- Update business address
- Modify business hours

### Changing Colors
Edit CSS variables in `styles.css` (at the top of the file):
```css
:root {
    --primary-color: #FF6B00;  /* Change this for brand color */
    --primary-dark: #E55A00;
    --secondary-color: #1A1A1A;
    /* ... other variables */
}
```

### Adding Products
Add new product cards in the products section of `index.html`, following the existing structure.

### Contact Form
The contact form currently shows an alert when submitted. To make it functional:
1. Set up a backend server (Node.js, PHP, Python, etc.)
2. Update the form submission handler in `script.js`
3. Add your backend endpoint URL

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Technologies Used

- HTML5
- CSS3 (with CSS Grid and Flexbox)
- Vanilla JavaScript
- Google Fonts (Inter)

## License

© 2025 MS Enterprises. All rights reserved.

## Deployment to Vercel

### Method 1: Using Vercel Dashboard (Easiest)

1. **Go to Vercel**: Visit [vercel.com](https://vercel.com) and sign up/login with GitHub, GitLab, or email.

2. **Create New Project**:
   - Click "Add New..." → "Project"
   - Or click "Import Project"

3. **Upload Files**:
   - Option A: Drag and drop your `Ms_Enterprises` folder
   - Option B: Connect to a Git repository (GitHub/GitLab/Bitbucket)

4. **Deploy**:
   - Vercel will automatically detect it's a static site
   - Click "Deploy"
   - Your site will be live in seconds!

### Method 2: Using Vercel CLI

1. **Install Vercel CLI**:
   ```bash
   npm install -g vercel
   ```

2. **Login to Vercel**:
   ```bash
   vercel login
   ```

3. **Deploy**:
   ```bash
   cd /Users/vedikasingh/Desktop/Ms_Enterprises
   vercel
   ```

4. **Follow the prompts**:
   - Link to existing project or create new
   - Confirm settings
   - Deploy!

5. **For Production Deployment**:
   ```bash
   vercel --prod
   ```

### Method 3: Using GitHub (Recommended for Updates)

1. **Create GitHub Repository**:
   - Go to [github.com](https://github.com)
   - Create a new repository
   - Upload your files

2. **Connect to Vercel**:
   - Go to Vercel Dashboard
   - Click "Import Project"
   - Select your GitHub repository
   - Vercel will auto-deploy on every push!

**Note**: The `vercel.json` file is already configured for static site deployment.

## Support

For any questions or customization needs, please contact MS Enterprises.

