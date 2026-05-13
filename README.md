# 🚀 Drag N Drop File Uploader

A modern, accessible, and feature-rich file upload component with drag-and-drop support, image previews, and comprehensive keyboard navigation.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Version](https://img.shields.io/badge/version-1.0.0-green.svg)
![Accessibility](https://img.shields.io/badge/WCAG-2.1%20AA-brightgreen.svg)

## ✨ Features

### 🎯 Core Upload Features
- **Drag & Drop Upload** - Intuitive drag-and-drop interface
- **Click to Browse** - Traditional file browser fallback
- **Multiple File Selection** - Upload multiple files at once (configurable)
- **File Type Validation** - Accept specific file formats
- **File Size Validation** - Set maximum file size limits
- **Maximum File Count** - Limit the number of files
- **Auto-Upload Mode** - Automatically upload files when added
- **Manual Upload Mode** - Review files before uploading
- **Individual Upload** - Upload files one at a time
- **Bulk Upload** - Upload all files simultaneously
- **Remove Files** - Delete individual files from the queue
- **Clear All** - Remove all files with confirmation dialog

### 🖼️ Visual Features
- **Image Thumbnail Previews** - Display actual image thumbnails
- **Configurable Thumbnail Sizes** - Small, medium, or large thumbnails
- **File Type Icons** - Visual indicators for different file types:
  - 🖼️ Images
  - 🎥 Videos
  - 🎵 Audio files
  - 📄 PDFs
  - 📦 Archives/ZIP
  - 📝 Word documents
  - 📊 Excel/Spreadsheets
  - 📄 Generic files
- **Progress Bars** - Real-time upload progress with percentage
- **File Size Display** - Formatted file sizes (Bytes, KB, MB, GB)
- **File Statistics** - Total file count and combined size
- **Visual Drag Feedback** - Border and background changes during drag
- **Hover Effects** - Interactive element highlighting
- **Status Indicators** - Pending, uploading, paused, and completed states
- **Smooth Animations** - Polished transitions throughout

### 🔍 Image Preview Modal
- **Full-Size Preview** - Click thumbnails to view full-size images
- **Modal Overlay** - Dark background overlay
- **Multiple Close Options**:
  - Close button
  - Click outside modal
  - ESC key
- **Filename Display** - Show image name in modal
- **Responsive Sizing** - Images scale to fit viewport (max 90vh)
- **Focus Management** - Auto-focus on close button for accessibility

### 🔄 Drag & Drop Reordering
- **Reorder Files** - Drag files to change their order
- **Visual Feedback** - Opacity changes during drag
- **Drag Handle** - Clear indicator (⋮⋮) for draggable items
- **Smart Insertion** - Intelligent positioning based on cursor
- **Reorder Callback** - Get notified when files are reordered
- **Configurable** - Can be enabled/disabled

### ⏯️ Upload Control
- **Pause Individual Uploads** - Pause specific file uploads
- **Resume Uploads** - Continue paused uploads
- **Pause All** - Pause all active uploads at once
- **Progress Tracking** - Monitor upload progress in real-time
- **Completion Detection** - Automatic status updates
- **Progress Callbacks** - Real-time progress updates

### ♿ Accessibility (WCAG 2.1 AA Compliant)
- **ARIA Labels** - All interactive elements properly labeled
- **ARIA Roles** - Semantic roles (button, dialog, listitem, progressbar, alert, status)
- **ARIA Live Regions** - Screen reader announcements for dynamic content
- **ARIA Modal** - Proper modal dialog implementation
- **ARIA Progress Bars** - Accessible progress indicators
- **Keyboard Navigation**:
  - Tab through all interactive elements
  - Enter/Space to activate dropzone
  - Enter/Space to open image preview
  - ESC to close modal
  - Ctrl+V / Cmd+V to paste files
- **Focus Indicators** - Visible focus rings
- **Focus Management** - Automatic focus handling in modals
- **Screen Reader Announcements** for:
  - Files added/removed
  - Upload progress
  - Upload completion
  - Errors
  - Pause/resume actions
  - File reordering
  - Modal open/close
- **Semantic HTML** - Proper HTML structure
- **Hidden Decorative Icons** - Icons hidden from screen readers
- **Descriptive Labels** - Clear button and element descriptions
- **Color Contrast** - WCAG AA compliant colors

### ⌨️ Keyboard Shortcuts
| Shortcut | Action |
|----------|--------|
| `Enter` / `Space` | Activate dropzone to browse files |
| `Enter` / `Space` | Open image preview (when focused on thumbnail) |
| `ESC` | Close image preview modal |
| `Tab` | Navigate through interactive elements |
| `Ctrl+V` / `Cmd+V` | Paste files from clipboard |

### 📋 Paste Support
- **Clipboard Integration** - Paste files directly from clipboard
- **Cross-Platform** - Works on Windows (Ctrl+V) and Mac (Cmd+V)
- **Global Listener** - Works anywhere on the page
- **Screen Reader Feedback** - Announces pasted files

### ⚠️ Error Handling
- **File Size Validation** - Alerts when files exceed size limit
- **File Type Validation** - Warns about unsupported file types
- **File Count Limit** - Prevents exceeding maximum file count
- **Toast Notifications** - Non-intrusive error messages
- **Console Logging** - Detailed error logs for debugging
- **Error Callbacks** - Programmatic error handling
- **Screen Reader Alerts** - Accessible error announcements

## 📦 Installation

### Option 1: Direct Download
Download the files and include them in your project:
```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>File Upload</title>
<script src="https://cdn.tailwindcss.com"></script>
</head>
<body>
<div id="dropzone"></div>
<script src="dragNdrop.js"></script>
</body>
</html>

### Option 2: CDN (Coming Soon)
html
<script src="https://cdn.example.com/dragndrop.min.js"></script>

## 🚀 Quick Start

### Basic Usage

javascript
// Initialize with default settings
const uploader = new DragNDrop('#dropzone');

### Advanced Configuration

javascript
const uploader = new DragNDrop('#dropzone', {
// Upload settings
maxFiles: 10,                    // Maximum number of files
maxFileSize: 5,                  // Maximum file size in MB
acceptedFiles: ['image/*', 'application/pdf'], // Accepted file types
autoUpload: false,               // Manual upload mode
uploadUrl: '/api/upload',        // Upload endpoint

// Display settings
multiple: true,                  // Allow multiple file selection
showFileSize: true,              // Show file sizes
showProgress: true,              // Show progress bars
allowReorder: true,              // Enable drag-to-reorder
thumbnailSize: 'medium',         // Thumbnail size: 'small', 'medium', 'large'

// Callbacks
onFileAdded: (file) => {
console.log('File added:', file.name);
},
onFileRemoved: (file) => {
console.log('File removed:', file.name);
},
onUploadComplete: (file) => {
console.log('Upload complete:', file.name);
},
onUploadProgress: (file, progress) => {
console.log(`${file.name}: ${progress}%`);
},
onError: (message) => {
console.error('Error:', message);
},
onReorder: (files) => {
console.log('Files reordered:', files.map(f => f.name));
}
});

## 📖 Configuration Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `maxFiles` | Number | `5` | Maximum number of files allowed |
| `maxFileSize` | Number | `5` | Maximum file size in MB |
| `acceptedFiles` | Array | `['*']` | Accepted MIME types or extensions |
| `autoUpload` | Boolean | `true` | Auto-upload files when added |
| `uploadUrl` | String | `'/upload'` | Server endpoint for uploads |
| `multiple` | Boolean | `true` | Allow multiple file selection |
| `showFileSize` | Boolean | `true` | Display file sizes |
| `showProgress` | Boolean | `true` | Display progress bars |
| `allowReorder` | Boolean | `true` | Enable drag-to-reorder |
| `thumbnailSize` | String | `'medium'` | Thumbnail size: 'small', 'medium', 'large' |

## 🎨 Accepted File Types

You can specify accepted file types using MIME types or file extensions:

javascript
// Accept only images
acceptedFiles: ['image/*']

// Accept specific image formats
acceptedFiles: ['image/jpeg', 'image/png', 'image/gif']

// Accept images and PDFs
acceptedFiles: ['image/*', 'application/pdf']

// Accept by extension
acceptedFiles: ['.jpg', '.png', '.pdf', '.docx']

// Accept everything
acceptedFiles: ['*']

## 🔧 Public Methods

### `addFiles(filesArray)`
Programmatically add files to the uploader.

javascript
const files = [file1, file2, file3];
uploader.addFiles(files);

### `removeFile(fileId)`
Remove a specific file by ID.

javascript
uploader.removeFile('file-123');

### `uploadFile(fileObj)`
Upload a specific file.

javascript
const fileObj = uploader.getFiles()[0];
uploader.uploadFile(fileObj);

### `uploadAll()`
Upload all pending files.

javascript
uploader.uploadAll();

### `pauseFile(fileId)`
Pause or resume a specific file upload.

javascript
uploader.pauseFile('file-123');

### `pauseAll()`
Pause or resume all uploads.

javascript
uploader.pauseAll();

### `clear()`
Remove all files (with confirmation dialog).

javascript
uploader.clear();

### `getFiles()`
Get an array of all files.

javascript
const files = uploader.getFiles();
console.log(files);

## 📝 Callbacks

### `onFileAdded(file)`
Called when a file is added to the uploader.

javascript
onFileAdded: (file) => {
console.log('Added:', file.name, file.size);
}

### `onFileRemoved(file)`
Called when a file is removed.

javascript
onFileRemoved: (file) => {
console.log('Removed:', file.name);
}

### `onUploadComplete(file)`
Called when a file upload completes successfully.

javascript
onUploadComplete: (file) => {
console.log('Completed:', file.name);
// Update your UI or database
}

### `onUploadProgress(file, progress)`
Called during file upload with progress percentage.

javascript
onUploadProgress: (file, progress) => {
console.log(`${file.name}: ${progress}%`);
}

### `onError(message)`
Called when an error occurs.

javascript
onError: (message) => {
console.error('Error:', message);
// Show custom error notification
}

### `onReorder(files)`
Called when files are reordered via drag and drop.

javascript
onReorder: (files) => {
console.log('New order:', files.map(f => f.name));
// Update your backend with new order
}

## 🎯 Usage Examples

### Example 1: Image Gallery Upload

javascript
const galleryUploader = new DragNDrop('#gallery-upload', {
maxFiles: 20,
maxFileSize: 10,
acceptedFiles: ['image/*'],
thumbnailSize: 'large',
autoUpload: false,
onFileAdded: (file) => {
console.log('Image added:', file.name);
},
onUploadComplete: (file) => {
// Add to gallery
addToGallery(file);
}
});

### Example 2: Document Upload

javascript
const docUploader = new DragNDrop('#doc-upload', {
maxFiles: 5,
maxFileSize: 20,
acceptedFiles: ['.pdf', '.docx', '.xlsx', '.pptx'],
showProgress: true,
autoUpload: true,
uploadUrl: '/api/documents/upload',
onUploadComplete: (file) => {
// Process document
processDocument(file);
}
});

### Example 3: Avatar Upload (Single File)

javascript
const avatarUploader = new DragNDrop('#avatar-upload', {
maxFiles: 1,
maxFileSize: 2,
acceptedFiles: ['image/jpeg', 'image/png'],
multiple: false,
thumbnailSize: 'large',
autoUpload: true,
onUploadComplete: (file) => {
// Update user avatar
updateAvatar(file);
}
});

### Example 4: Video Upload with Progress

javascript
const videoUploader = new DragNDrop('#video-upload', {
maxFiles: 3,
maxFileSize: 100,
acceptedFiles: ['video/*'],
autoUpload: false,
showProgress: true,
onUploadProgress: (file, progress) => {
// Update custom progress UI
updateProgressBar(file.id, progress);
},
onUploadComplete: (file) => {
// Process video
processVideo(file);
}
});

## 🎨 Customization

### Thumbnail Sizes

javascript
// Small thumbnails (64x64)
thumbnailSize: 'small'

// Medium thumbnails (96x96) - Default
thumbnailSize: 'medium'

// Large thumbnails (128x128)
thumbnailSize: 'large'

### Custom Styling

The component uses Tailwind CSS classes. You can customize the appearance by modifying the classes in `dragNdrop.js` or by adding custom CSS:

css
/* Custom dropzone styling */
.dropzone-container {
border-radius: 12px;
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

/* Custom button styling */
.upload-btn {
background: #4CAF50;
transition: all 0.3s ease;
}

.upload-btn:hover {
background: #45a049;
transform: translateY(-2px);
}

## 🌐 Browser Support

| Browser | Version |
|---------|---------|
| Chrome | ✅ Latest |
| Firefox | ✅ Latest |
| Safari | ✅ Latest |
| Edge | ✅ Latest |
| Opera | ✅ Latest |

**Required APIs:**
- FileReader API
- Drag and Drop API
- Clipboard API (for paste support)

## 🔒 Security Considerations

### Client-Side Validation
This component performs client-side validation for:
- File type checking
- File size limits
- File count limits

⚠️ **Important:** Always perform server-side validation as well. Client-side validation can be bypassed.

### Server-Side Implementation

javascript
// Example Node.js/Express server-side validation
app.post('/upload', upload.single('file'), (req, res) => {
const file = req.file;

// Validate file type
const allowedTypes = ['image/jpeg', 'image/png', 'application/pdf'];
if (!allowedTypes.includes(file.mimetype)) {
return res.status(400).json({ error: 'Invalid file type' });
}

// Validate file size (5MB)
if (file.size > 5 * 1024 * 1024) {
return res.status(400).json({ error: 'File too large' });
}

// Process file...
res.json({ success: true, fileId: file.id });
});

## 🐛 Troubleshooting

### Files not uploading?
- Check that `uploadUrl` is correctly configured
- Verify your server endpoint is accessible
- Check browser console for errors
- Ensure CORS is properly configured on your server

### Images not showing thumbnails?
- Verify the file is a valid image format
- Check browser console for FileReader errors
- Ensure the image file is not corrupted

### Drag and drop not working?
- Verify the dropzone element exists in the DOM
- Check that JavaScript is enabled
- Ensure no other scripts are interfering with drag events

### Accessibility issues?
- Test with a screen reader (NVDA, JAWS, VoiceOver)
- Verify keyboard navigation works
- Check ARIA attributes in browser DevTools

## 📄 License

MIT License

Copyright (c) 2025

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📧 Support

If you have any questions or need help, please:
- Open an issue on GitHub
- Check existing issues for solutions
- Read the documentation thoroughly

## 🙏 Acknowledgments

- Built with [Tailwind CSS](https://tailwindcss.com/)
- Icons: Unicode emoji characters for universal compatibility
- Accessibility guidelines: [WCAG 2.1](https://www.w3.org/WAI/WCAG21/quickref/)

## 📊 Project Stats

- **Lines of Code:** ~800+
- **File Size:** ~35KB (unminified)
- **Dependencies:** Tailwind CSS (CDN)
- **Accessibility:** WCAG 2.1 AA Compliant

---

Made with ❤️ by developers, for developers.

**Star ⭐ this repository if you find it helpful!**


This comprehensive README includes:
- Complete feature list with emojis for visual appeal
- Installation instructions
- Quick start guide
- Detailed configuration options
- All public methods with examples
- Callback documentation
- Real-world usage examples
- Customization guide
- Browser support information
- Security considerations
- Troubleshooting section
- License information
- Contributing guidelines
- Professional formatting with tables and code blocks
