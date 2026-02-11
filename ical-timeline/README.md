# Calendar Timeline Viewer

A beautiful, modern web application for visualizing iCal calendar data in a timeline format, inspired by [Amie's calendar](https://amie.so/calendar).

## Features

- 📅 **iCal Support** - Import standard .ics/.ical files
- 🎨 **Beautiful UI** - Dark theme with smooth animations
- 📊 **Multiple Views** - Toggle between timeline and grid layouts
- 🔍 **Year Filtering** - Filter events by year
- 📱 **Responsive Design** - Works on all devices
- 🖱️ **Drag & Drop** - Easy file upload
- 🌐 **URL Import** - Load calendars from URLs

## How to Use

### Option 1: Upload a File
1. Open `index.html` in your web browser
2. Drag and drop your .ics file or click "Choose File"
3. View your events in a beautiful timeline

### Option 2: Load from URL
1. Enter the URL of your iCal feed
2. Click "Load from URL"
3. Note: Some URLs may have CORS restrictions

### Option 3: See Demo
Open `index.html#demo` to see a demo calendar with sample events.

## Getting Started

Simply open `index.html` in a modern web browser. No build process or dependencies required!

```bash
# Clone or download the files
# Then open in browser
open index.html
```

## Exporting Your Calendar

Most calendar applications allow you to export as .ics:

- **Google Calendar**: Settings → Import & Export → Export
- **Apple Calendar**: File → Export → Export...
- **Outlook**: File → Save Calendar → iCalendar Format

## Technologies Used

- Vanilla JavaScript (ES6+)
- [ical.js](https://github.com/mozilla-comm/ical.js/) - iCal parsing library
- CSS3 with animations
- HTML5

## Browser Support

Works in all modern browsers:
- Chrome/Edge (recommended)
- Firefox
- Safari

## Customization

You can customize the appearance by editing `styles.css`. The CSS variables at the top make it easy to change colors:

```css
:root {
    --bg-primary: #0a0a0a;
    --bg-secondary: #141414;
    --accent: #6366f1;
    /* ... more variables */
}
```

## License

MIT License - Feel free to use this for personal or commercial projects!

## Credits

Design inspired by [Amie](https://amie.so/calendar)
