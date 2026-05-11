# DuoNotes

A premium real-time collaborative notes application built with React, TypeScript, Firebase, and Tailwind CSS.

## Features

### Authentication
- Email/password authentication
- User profiles with avatars
- Password reset
- Email verification
- Session persistence

### Workspaces
- Create and manage multiple workspaces
- Invite collaborators by email
- Role-based permissions (Owner, Admin, Editor, Viewer)
- Member management

### Notes
- Rich text editor powered by TipTap
- Real-time collaboration
- Auto-save functionality
- Offline support with Firebase persistence
- Version history with restore capabilities
- Comments and @mentions
- Folders and tags organization
- Favorites and pinning
- Archive and trash

### Rich Text Features
- Headings (H1, H2, H3)
- Bold, Italic, Underline
- Bullet and numbered lists
- Task lists with checkboxes
- Code blocks
- Blockquotes
- Links
- Images

### Organization
- Nested folders
- Tags
- Search across all notes
- Filter by favorites, archived, or trashed
- Sort options

### Collaboration
- Real-time synchronization
- Comments with threading
- @mentions for team members
- Version history tracking

### PWA Support
- Installable as a progressive web app
- Offline functionality
- Service worker for caching

## Setup Instructions

### 1. Install Dependencies

```bash
pnpm install
```

### 2. Firebase Configuration

Create a Firebase project at [https://console.firebase.google.com](https://console.firebase.google.com)

1. Create a new project
2. Enable Authentication (Email/Password)
3. Create a Firestore database
4. Create a Storage bucket
5. Get your Firebase config

Update `/src/app/lib/firebase.ts` with your Firebase configuration:

```typescript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "your-app.firebaseapp.com",
  projectId: "your-project-id",
  storageBucket: "your-app.appspot.com",
  messagingSenderId: "123456789",
  appId: "your-app-id"
};
```

### 3. Firestore Security Rules

Add these security rules to your Firestore database:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Users
    match /users/{userId} {
      allow read: if request.auth != null;
      allow write: if request.auth.uid == userId;
    }
    
    // Workspaces
    match /workspaces/{workspaceId} {
      allow read: if request.auth != null &&
        request.auth.uid in resource.data.members;
      allow create: if request.auth != null;
      allow update, delete: if request.auth != null &&
        resource.data.ownerId == request.auth.uid;
    }
    
    // Notes
    match /notes/{noteId} {
      allow read, write: if request.auth != null;
    }
    
    // Comments
    match /comments/{commentId} {
      allow read: if request.auth != null;
      allow create: if request.auth != null;
      allow update, delete: if request.auth != null &&
        resource.data.userId == request.auth.uid;
    }
    
    // Folders
    match /folders/{folderId} {
      allow read, write: if request.auth != null;
    }
    
    // Versions
    match /versions/{versionId} {
      allow read: if request.auth != null;
      allow create: if request.auth != null;
    }
  }
}
```

### 4. Run Development Server

The Vite dev server is already running in the Figma Make environment. Your changes will be reflected in the preview automatically.

### 5. Deployment

To deploy to production:

```bash
pnpm build
```

Then deploy the `dist` folder to:
- Firebase Hosting
- Vercel
- Netlify
- GitHub Pages
- Any static hosting provider

## Firebase Hosting Deployment

```bash
# Install Firebase CLI
npm install -g firebase-tools

# Login
firebase login

# Initialize
firebase init hosting

# Build
pnpm build

# Deploy
firebase deploy
```

## Project Structure

```
src/
├── app/
│   ├── components/
│   │   ├── auth/           # Authentication components
│   │   ├── notes/          # Notes-related components
│   │   ├── ui/             # Reusable UI components
│   │   ├── Dashboard.tsx   # Main dashboard
│   │   ├── Sidebar.tsx     # Navigation sidebar
│   │   └── TopBar.tsx      # Top navigation bar
│   ├── contexts/
│   │   ├── AuthContext.tsx       # Authentication state
│   │   ├── WorkspaceContext.tsx  # Workspace management
│   │   └── NotesContext.tsx      # Notes state
│   ├── lib/
│   │   ├── firebase.ts     # Firebase configuration
│   │   └── utils.ts        # Utility functions
│   └── App.tsx             # Root component
├── styles/
│   ├── theme.css           # Theme variables
│   ├── editor.css          # TipTap editor styles
│   └── index.css           # Main styles
└── sw.ts                   # Service worker
```

## Tech Stack

- **Frontend**: React 18, TypeScript
- **Styling**: Tailwind CSS v4
- **Rich Text**: TipTap
- **Backend**: Firebase (Auth, Firestore, Storage)
- **Icons**: Lucide React
- **UI Components**: Radix UI
- **Animations**: Motion (Framer Motion)
- **Build Tool**: Vite

## Features TODO

- [ ] Biometric authentication (WebAuthn)
- [ ] Firebase Cloud Messaging for notifications
- [ ] Drawing canvas
- [ ] Voice recordings
- [ ] File attachments with Firebase Storage
- [ ] AI-powered note tools (OpenAI integration)
- [ ] Export notes (PDF, Markdown)
- [ ] Reminders and calendar integration
- [ ] Advanced permissions and sharing

## License

MIT
