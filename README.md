# 📱 Document Scanner - Offline Document Scanner

A powerful, offline-first document scanning and management application built with React Native. Capture, organize, search, and share your documents without any server dependency.

---

## 🎯 Overview

**Document Scanning** is a mobile application (Android & iOS) that transforms your smartphone into a professional document scanner. It enables users to:

- Capture multi-page documents from their camera
- Generate PDF files and save images locally
- Organize documents with titles and searchable notes
- Search and filter documents instantly
- Edit document metadata anytime
- Share files through native sharing mechanisms
- Work completely offline without internet or backend service

### 🌟 Key Highlights

✅ **Fast Multi-Page Capture** - Scan multiple pages and combine into one document  
✅ **Flexible Output Formats** - Save as PDF + Images, Images Only, or PDF Only  
✅ **Smart Search & Filter** - Full-text search with instant results and date filtering  
✅ **Editable Records** - Modify titles and notes anytime from detail screen  
✅ **Built-in Viewers** - Native image and PDF viewers with sharing capability  
✅ **100% Offline** - Complete functionality without internet connection  
✅ **Multi-Language** - Support for 20+ languages including Arabic (RTL), English, Spanish, French, German, Chinese, Japanese, Korean, and more  
✅ **Local SQLite Database** - All data stored on device with automatic sync  
✅ **File Management** - Automatic file-database synchronization  
✅ **Privacy-First** - Uses Scoped Storage, only requires camera permission

### 📲 Download

[![Get it on Google Play](https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png)](https://play.google.com/store/apps/details?id=com.xcodes.website.document.scanning)

---

## 📱 Application Screenshots

<p align="center">
  <img src="Screenshots/en/en-1.png" alt="Speed Screen" width="130" />
  <img src="Screenshots/en/en-2.png" alt="History Screen" width="130" />
  <img src="Screenshots/en/en-3.png" alt="Session Details Screen" width="130" />
  <img src="Screenshots/en/en-4.png" alt="Settings Screen" width="130" />
  <img src="Screenshots/en/en-5.jpeg" alt="Splash Screen" width="130" />
  <img src="Screenshots/en/en-6.jpeg" alt="Splash Screen" width="130" />
</p>

---

## 🏗️ Project Structure

### Root Level

### 📂 Core Source Code Structure (`src/`)

```
src/
├── components/                  # Reusable UI components
│   ├── AdBanner.jsx             # banner component
│   ├── DocumentList.js          # Main document list container
│   ├── DocumentListContent.js   # Document list rendering logic
│   ├── ScannerCTA.js            # Call-to-action button for scanning
│   ├── camera/                  # Camera module components
│   ├── common/                  # Shared UI components (buttons, modals, etc.)
│   └── records/                 # Record-specific components
│
├── screens/                     # App screens (pages)
│   ├── RecordsScreen.js         # Main records listing screen
│   ├── RecordDetailScreen.js    # Single document detail & edit
│   ├── CameraScreen.js          # Document scanning interface
│   ├── LanguageScreen.js        # Language selection screen
│   └── SplashScreen.js          # App startup splash animation
│
├── services/                    # Business logic & external integrations
│   ├── DatabaseService.js       # SQLite operations (CRUD)
│   ├── FileService.js           # File system operations
│   ├── PDFService.js            # PDF generation from images
│   ├── PermissionService.js     # Camera permissions management
│   └── ShareService.js          # Native share functionality
│
├── hooks/                       # Custom React hooks
│   ├── useAppContext.js         # Access app global state
│   ├── useAppInitialization.js  # App startup logic
│   ├── useCameraCapture.js      # Document camera functionality
│   ├── useCameraSetup.js        # Camera initialization
│   ├── useDeviceLanguage.js     # Detect device language
│   ├── useDocumentItem.js       # Single document operations
│   ├── useDocumentSave.js       # Save document logic
│   ├── useDocumentSavePDF.js    # PDF generation hook
│   ├── useDocumentValidation.js # Input validation
│   ├── useExitConfirmation.js   # Exit app confirmation
│   ├── useHandleScanPress.js    # Scan button handler
│   ├── useImageViewer.js        # Image viewing state
│   ├── useLanguageSwitch.js     # Language switching
│   ├── usePDFViewer.js          # PDF viewing state
│   ├── useAndroidBackHandler.js # Android back button handling
│   └── ... (additional hooks)
│
├── context/                     # React Context API
│   └── AppContext.js            # Global app state (documents, settings, language)
│
├── i18n/                        # Internationalization (i18next - 20+ languages)
│   ├── ar.json                  # Arabic (RTL)
│   ├── en.json                  # English
│   ├── es.json                  # Spanish
│   ├── fr.json                  # French
│   ├── de.json                  # German
│   ├── zh.json                  # Chinese
│   ├── ja.json                  # Japanese
│   ├── ko.json                  # Korean
│   ├── pt.json                  # Portuguese
│   ├── ru.json                  # Russian
│   ├── ... (10+ additional languages)
│   └── i18nConfig.js            # i18next configuration
│
├── config/                      # Application configuration
│   ├── theme.js                 # Color palette, spacing, typography
│   ├── languages.js             # Supported languages definition
│   └── splashAnimationConfig.js # Splash screen animation settings
│
├── navigation/                  # React Navigation setup
│   ├── RootNavigator.js         # Main navigation structure
│   ├── RecordsNavigator.js      # Records stack navigation
│   └── navigationConfig.js      # Navigation styling & options
│
└── utils/                       # Helper functions & utilities
    ├── dateFormatter.js         # Date formatting utilities
    ├── fileHelper.js            # File path helpers
    ├── validators.js            # Input validation functions
    └── constants.js             # App-wide constants
```

---

## 🛠️ Technology Stack

### Core Framework

- **React Native CLI** v0.84.0
- **React Navigation** - Advanced routing & screen management

### State Management & Data

- **React Context API** - Global app state
- **SQLite** (react-native-sqlite-storage) - Local database
- **AsyncStorage** - Key-value storage for preferences

### File & Media Operations

- **react-native-fs** - File system access
- **react-native-document-scanner-plugin** - Document capture from camera
- **react-native-html-to-pdf** - PDF generation from images
- **react-native-pdf** - PDF viewing
- **react-native-image-viewer** - Image viewing & gallery
- **react-native-share** - Native share dialog

### Internationalization (i18n)

- **i18next** + **react-i18next** - Translation framework supporting 20+ languages
- **react-native-localize** - Detect device language automatically
- Full RTL support for Arabic and other RTL languages

### UI & Icons

- **React Native's built-in components** - Buttons, FlatList, etc.
- **react-native-vector-icons** - Material Design icons
- **Material Design principles** - Clean, minimal UI

### Development & Build

- **Babel** - JavaScript transpilation
- **Metro** - React Native packager
- **Jest** - Unit testing framework
- **ESLint** - Code linting

---

## 🎯 Key Features Deep Dive

### 1. Document Scanning

Users can:

- Capture multi-page documents from camera
- Preview captured pages before saving
- Delete unwanted pages
- Automatically crop and enhance documents

### 2. Document Saving

Three save options:

- **PDF + Images**: Both formats for flexibility
- **Images Only**: Multiple JPG files
- **PDF Only**: Single consolidated PDF

All files are stored locally with unique timestamps.

### 3. Editable Records

Users can update:

- **Document Title**: Name the document
- **Document Notes**: Add searchable notes
- Changes are saved to SQLite and synced immediately

### 4. Search & Filter

- **Full-Text Search**: Search titles and notes in real-time
- **Date Filter**: Filter documents by date range
- **Instant Results**: No network calls required

### 5. File Viewers

- **Image Viewer**: Swipe navigation, zoom, share
- **PDF Viewer**: Page navigation, full-screen mode, share
- Both support native sharing to WhatsApp, Email, Drive, etc.

### 6. Permissions Management

- Inline camera permission request on Records screen
- Visual status indicators (green = granted, red = required)
- One-click access to system settings if permanently denied
- Uses Scoped Storage (no storage permissions required)

### 7. Offline-First Architecture

- No internet required for any operation
- All data stored locally on device
- Perfect for offline use cases (scanning in field, etc.)

### 8. Multi-Language Support

- **20+ Languages**: Arabic, English, Spanish, French, German, Chinese, Japanese, Korean, Portuguese, Russian, Italian, Turkish, Dutch, Swedish, Polish, Hindi, Vietnamese, Thai, Indonesian, Filipino, and more
- **RTL Support**: Proper text alignment for Arabic and other RTL languages
- **Language Switcher**: Easy selection on Records screen
- **Auto-Detection**: Detect preferred language on first launch

---

## 📊 Data Storage

### SQLite Database Schema

**`documents` table:**

```sql
CREATE TABLE documents (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  title TEXT NOT NULL,
  ocr_text TEXT,                -- User-added searchable notes
  file_type TEXT,               -- 'image', 'pdf', 'mixed'
  file_paths TEXT,              -- JSON array of file paths
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

**`settings` table:**

```sql
CREATE TABLE settings (
  key TEXT PRIMARY KEY,
  value TEXT                    -- Stores language, app preferences
);
```

### File Storage Structure

```
/data/data/com.xcodes.website.document.scanning/files/  (Scoped Storage - No permissions required)
├── images/          -- Captured JPG images
├── Documents/       -- Generated PDF files
├── temp/            -- Temporary files during processing
└── document_scanning.db     -- SQLite database
```

---

## 🔐 Security & Permissions

### Android Permissions

- `CAMERA` - Document capture (required)
- Uses **Scoped Storage** for file operations (no storage permissions required)
- All files stored in app-specific directories (DocumentDirectoryPath)
- Compliant with Android 13+ privacy guidelines

### iOS Permissions

- `NSCameraUsageDescription` - Camera access
- `NSPhotoLibraryUsageDescription` - Photo library access

### Data Protection

- All data stored locally on device in app-specific directories
- Uses Scoped Storage (Android 10+) - enhanced privacy
- No data transmission to servers
- User has complete control over documents
- Delete operation removes files completely from device

---

## 🚀 Getting Started

### Prerequisites

- Node.js >= 16
- npm or yarn
- Android Studio (for Android development)
- Xcode (for iOS development)
- React Native CLI
