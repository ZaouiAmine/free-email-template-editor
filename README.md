# 📧 Free Email Template Editor

A powerful, feature-rich WYSIWYG email template editor built with vanilla HTML, CSS, and JavaScript. Create beautiful, responsive email templates with ease - no coding required!

![Email Template Editor](screenshot.png)

## ✨ Features

### 🎨 Rich Text Editing
- **WYSIWYG Editor**: What you see is what you get - edit visually, not code
- **Text Formatting**: Bold, italic, underline with keyboard shortcuts
- **Headings**: Support for H1-H6 headings and normal text conversion
- **Text Alignment**: Left, center, and right alignment options
- **Lists**: Bullet points and numbered lists
- **Links**: Easy link insertion with custom text
- **Images**: Insert images via URL or file upload with width control

### 🎨 Branding & Customization
- **Branding Settings**: 
  - Company name and logo
  - Customizable header and footer
  - Header title customization
  - Website URL integration
- **Color Settings**: Full color customization for:
  - Accent color
  - Background colors (wrapper & container)
  - Text colors (primary & secondary)
  - Border color
  - Link color
- **Spacing Controls**: Fine-tune padding for:
  - Header, content, and footer sections
  - Outer padding (top, bottom, left, right)
  - Container max-width

### 🌓 Dark Mode Support
- **Automatic Adaptation**: Email templates automatically adapt to the reader's system preference
- **Media Query Based**: Uses `prefers-color-scheme` for seamless dark/light mode switching

### 💾 Template Management
- **Save Templates**: Save your work with branding, spacing, and color settings
- **Load Templates**: Quick access to saved templates from browser storage
- **Delete Templates**: Remove templates you no longer need
- **Copy HTML**: One-click copy of generated HTML to clipboard
- **Download HTML**: Download complete email template as HTML file

### 🔧 Editor Features
- **Undo/Redo**: Full undo/redo support with keyboard shortcuts (Ctrl+Z / Ctrl+Y)
- **Live Preview**: Real-time preview of your email template
- **Responsive Preview**: Switch between desktop and mobile views
- **Quick Content Templates**: Pre-defined greetings, sign-offs, and signatures
- **Custom Variables**: Create reusable variables like `{{First Name}}`, `{{Company}}`, etc.
- **Drag Resize**: Resizable editor and preview panels

### ⌨️ Keyboard Shortcuts
- `Ctrl/Cmd + B` - Bold
- `Ctrl/Cmd + I` - Italic
- `Ctrl/Cmd + U` - Underline
- `Ctrl/Cmd + K` - Insert Link
- `Ctrl/Cmd + Z` - Undo
- `Ctrl/Cmd + Y` or `Ctrl/Cmd + Shift + Z` - Redo
- `Esc` - Close modals

## 🚀 Getting Started

### Installation

1. Clone the repository:
```bash
git clone https://github.com/ZaouiAmine/free-email-template-editor.git
cd free-email-template-editor
```

2. Open `editor.html` in your web browser:
   - Simply double-click the file, or
   - Serve it using a local server (recommended):
```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx http-server

# Then open http://localhost:8000/editor.html
```

### Usage

1. **Start Editing**: Click in the editor and start typing your email content
2. **Format Text**: Use the toolbar buttons or keyboard shortcuts to format text
3. **Add Branding**: Click "Branding" to add your logo, company name, and customize header/footer
4. **Adjust Colors**: Click "Colors" to customize the email's color scheme
5. **Set Spacing**: Click "Spacing" to fine-tune padding and layout
6. **Preview**: View your email in real-time in the preview panel
7. **Save/Download**: Save your template or download the HTML file

## 📖 How to Use

### Creating Content

1. **Text Formatting**:
   - Select text and use toolbar buttons or shortcuts
   - Use the heading dropdown to create headings
   - Convert headings back to normal text using "Normal Text" option

2. **Adding Links**:
   - Click "Link" button or press `Ctrl+K`
   - Enter link text and URL
   - Links will use your custom link color

3. **Inserting Images**:
   - Click "Image" button
   - Paste image URL or upload a file
   - Optionally set width and alt text
   - Images are automatically responsive

4. **Quick Content**:
   - Use the "Insert" dropdown for quick greetings, sign-offs, and signatures
   - Set these in the Branding modal under "Quick Content Templates"

5. **Custom Variables**:
   - Add variables in the Branding modal under "Custom Variables"
   - Insert them using the "Insert" dropdown
   - Variables appear as `{{VariableName}}` in the content

### Branding Your Email

1. Click "Branding" button
2. Fill in:
   - Company name
   - Header title (shown in preview toolbar)
   - Logo URL or upload logo
   - Footer text and website URL
   - Enable/disable header and footer
   - Quick content templates (greeting, sign-off, signature)
   - Custom variables

### Customizing Colors

1. Click "Colors" button
2. Adjust colors using color pickers or hex values:
   - **Accent Color**: Used for highlights and branding
   - **Background Colors**: Email wrapper and container backgrounds
   - **Text Colors**: Primary and secondary text colors
   - **Border Color**: Container borders
   - **Link Color**: Link text color

### Adjusting Spacing

1. Click "Spacing" button
2. Set padding for header, content, and footer sections
3. Adjust outer padding (top, bottom, left, right)
4. Set container max-width for email width control

### Saving & Loading Templates

1. **Save**: Click "Save" button, enter a template name, and save
2. **Load**: Click "Load" button, select a template from the list
3. **Delete**: In the load modal, select a template and click "Delete Selected"

## 🎨 Email Template Features

### Responsive Design
- Mobile-friendly layout
- Max-width container for optimal viewing
- Responsive images (max-width: 100%)

### Email Client Compatibility
- Table-based layout for maximum compatibility
- Inline CSS for proper rendering
- MSO conditionals for Outlook support
- Tested across major email clients

### Dark Mode
- Automatically adapts to user's system preference
- Uses `@media (prefers-color-scheme: dark)` media queries
- Maintains readability in both light and dark modes

## 📁 Project Structure

```
free-email-template-editor/
├── editor.html          # Main editor file (standalone)
├── README.md           # This file
└── screenshot.png      # Screenshot of the editor (add your screenshot here)
```

## 🛠️ Technologies Used

- **HTML5**: Semantic structure
- **CSS3**: Modern styling with flexbox
- **Vanilla JavaScript**: No dependencies required
- **LocalStorage API**: For template storage
- **FileReader API**: For image uploads
- **Clipboard API**: For copying HTML

## 📝 Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- All modern browsers with ES6+ support

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

Built with ❤️ for creating beautiful email templates without the complexity.

---

**Made with simplicity in mind** - No frameworks, no dependencies, just pure HTML, CSS, and JavaScript.

