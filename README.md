# Academic Website Template - Customization Guide

This website template is designed in the same clean, professional style as the reference academic website. It's ready to customize for your PhD supervisor.

## Files Included

- `index.html` - Homepage with research overview
- `people.html` - Team members and lab group
- Template ready for additional pages (research.html, publications.html, teaching.html, etc.)

## How to Customize

### 1. Update Basic Information

**In both index.html and people.html:**

Replace these placeholder texts:
- `Research Group Name` → Your supervisor's actual research group name
- `RG` (in logo) → Initials of the research group
- `Professor Name` → Your supervisor's name
- `2025` → Current year

### 2. Customize the Logo

The logo currently shows initials "RG". To change:
- Find `<a href="./index.html" class="logo">RG</a>`
- Replace "RG" with your desired initials
- Optional: Replace with an actual image logo by changing to: `<img src="./images/logo.png" alt="Research Group">`

### 3. Update Homepage Content (index.html)

Replace these sections:
- `Your Research Lab Title` → Actual lab/research group title
- `Brief tagline describing your research focus` → A one-line description
- The two paragraphs under content-section with your supervisor's actual research description
  - Include keywords in **bold** tags for emphasis
  - Describe main research areas, methodologies, and goals

### 4. Update People Page (people.html)

For the Principal Investigator section:
- Add professor photo: Place image in an `images` folder and update the photo div
- Update education details
- List research interests
- Write a brief bio
- Add correct email and links (Google Scholar, ResearchGate, personal website, CV)

For Students sections:
- Duplicate the `person-card` div for each student
- Fill in their information
- Add photos as needed

### 5. Color Scheme Customization

The current color scheme uses blue tones (#1a5490). To change:

Find these color values and replace throughout both files:
- `#1a5490` - Primary dark blue
- `#2d7ab8` - Secondary lighter blue

Replace with your preferred colors.

### 6. Creating Additional Pages

To create more pages (research.html, publications.html, etc.):

1. Copy the structure from `people.html`
2. Update the navigation active class to the appropriate page
3. Change the page title
4. Replace the content section with relevant information

Example for Publications page:
- Create publication.html
- Mark "Publications" link as active in nav
- List publications by year with proper formatting

### 7. Adding Images

Create an `images` folder in the same directory and add:
- Group logo (if replacing the text logo)
- Professor photo
- Student photos
- Any research images or graphics

Reference images in HTML as: `<img src="./images/filename.jpg" alt="Description">`

### 8. Navigation Links

Current navigation includes:
- People
- Research Areas
- Publications
- Teaching
- Open Positions
- Lab News
- Contact

Create corresponding HTML files for each, or remove links you don't need.

### 9. Footer Customization

Update the footer copyright text:
`© Professor Name - 2025` → Your supervisor's name and current year

## Technical Notes

- **Fonts Used:** 
  - Crimson Pro (serif, for headings)
  - Work Sans (sans-serif, for body text)
  - Both loaded from Google Fonts

- **Responsive Design:** Works on mobile, tablet, and desktop

- **Browser Compatibility:** Works on all modern browsers

- **No Dependencies:** Pure HTML/CSS, no JavaScript frameworks required

## Deployment

Once customized, you can deploy this website by:
1. Uploading all files to your university's web server (often at a URL like: university.edu/~username/)
2. Or using free hosting services like GitHub Pages, Netlify, or Vercel

## Support

For questions or issues:
- Ensure all file paths are relative (./filename.html)
- Check that image paths are correct
- Test on different browsers and devices

## Example File Structure

```
website/
├── index.html
├── people.html
├── research.html
├── publications.html
├── teaching.html
├── positions.html
├── news.html
├── contact.html
└── images/
    ├── logo.png
    ├── professor.jpg
    ├── student1.jpg
    └── ...
```

Good luck creating your supervisor's website!
