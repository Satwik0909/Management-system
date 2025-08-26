# File Management System (Frontend)

A complete React frontend application for file management with role-based access control, built with modern technologies and best practices.

## 🚀 Features

### 1️⃣ Authentication
- User registration and login
- JWT token management with automatic refresh
- Secure token storage
- Protected routes

### 2️⃣ File Management
- List all files with pagination
- Search and filter files by name
- View detailed file information
- Create, update, and delete files
- Upload file content and metadata
- View creation and modification timestamps

### 3️⃣ Role-Based Access Control
- **Owner**: Full access (read, write, delete)
- **Editor**: Read and write access
- **Viewer**: Read-only access
- Dynamic UI based on user permissions
- Permission management interface

### 4️⃣ Error Handling
- Comprehensive API error handling
- Network failure recovery
- User-friendly error messages
- Retry mechanisms

### 5️⃣ UI/UX Features
- Responsive design for all devices
- Loading states and skeleton loaders
- Smooth animations with Framer Motion
- Modern, clean interface with Shadcn/UI
- Dark/light theme support
- Accessible components

## 🛠️ Tech Stack

- **Frontend Framework**: React 18 + TypeScript
- **Build Tool**: Vite
- **Routing**: React Router DOM v6
- **State Management**: React Context API
- **Data Fetching**: React Query (TanStack Query)
- **HTTP Client**: Axios
- **UI Components**: Shadcn/UI + Radix UI
- **Styling**: Tailwind CSS
- **Animations**: Framer Motion
- **Form Handling**: React Hook Form + Zod validation
- **Date Utilities**: date-fns

## 📁 Project Structure

```
src/
├── api/
│   └── api.ts                 # API client and endpoints
├── components/
│   ├── ui/                    # Shadcn/UI components
│   ├── FileCard.tsx           # File grid card component
│   ├── FileTable.tsx          # File table component
│   ├── RoleBadge.tsx          # User role badge
│   ├── Layout.tsx             # Main app layout
│   └── ProtectedRoute.tsx     # Route protection wrapper
├── context/
│   └── AuthContext.tsx        # Authentication context
├── hooks/
│   ├── useAuth.ts             # Authentication hook
│   ├── useFiles.ts            # File operations hooks
│   └── usePermissions.ts      # Permission checking hook
├── pages/
│   ├── auth/
│   │   ├── LoginPage.tsx      # Login page
│   │   └── RegisterPage.tsx   # Registration page
│   └── files/
│       ├── FileListPage.tsx   # File listing page
│       ├── FileDetailsPage.tsx # File details view
│       └── FileFormPage.tsx   # Create/edit file form
└── App.tsx                    # Main app component
```

## 🚦 Getting Started

### Prerequisites

- Node.js 18+ 
- pnpm (recommended) or npm

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd file-management-frontend
   ```

2. **Install dependencies**
   ```bash
   pnpm install
   ```

3. **Configure API endpoint**
   
   Update the API base URL in `src/api/api.ts`:
   ```typescript
   const API_BASE_URL = 'https://your-api-server.com'; // Replace with your API URL
   ```

4. **Start development server**
   ```bash
   pnpm run dev
   ```

5. **Open in browser**
   ```
   http://localhost:5173
   ```

### Build for Production

```bash
pnpm run build
```

### Run Linting

```bash
pnpm run lint
```

## 🔐 API Integration

This frontend is designed to work with the File Management API that provides:

### Authentication Endpoints
- `POST /auth/register` - User registration
- `POST /auth/login` - User login
- `POST /auth/refresh` - Token refresh
- `POST /auth/logout` - User logout
- `GET /auth/me` - Get current user

### File Management Endpoints
- `GET /files` - List files with pagination/search
- `GET /files/:id` - Get file details
- `POST /files` - Create new file
- `PUT /files/:id` - Update file
- `DELETE /files/:id` - Delete file

### Permission Management Endpoints
- `GET /files/:id/permissions` - Get file permissions
- `POST /files/:id/permissions` - Add user permission
- `DELETE /files/:id/permissions/:userId` - Remove permission

## 🎯 Usage Guide

### Authentication
1. Register a new account or login with existing credentials
2. The app automatically manages JWT tokens and refreshes them when needed
3. Protected routes redirect to login if not authenticated

### File Management
1. **View Files**: Browse all accessible files in grid or table view
2. **Search**: Use the search bar to find files by name
3. **Create**: Click "New File" to create a new file
4. **Edit**: Click edit button (available based on permissions)
5. **View Details**: Click on any file to see detailed information
6. **Delete**: Delete files you own

### Permission Management
1. File owners can manage access for their files
2. Add editors or viewers by email
3. Remove access as needed
4. UI adapts based on your role for each file

## 🔧 Configuration

### Environment Variables

Create a `.env` file in the root directory:

```env
VITE_API_BASE_URL=https://your-api-server.com
VITE_APP_NAME=File Management System
```

### Customization

- **Theming**: Modify `tailwind.config.ts` for custom colors/styling
- **API Client**: Update `src/api/api.ts` for different API structure
- **Components**: Extend or customize components in `src/components/`

## 🧪 Testing

The application includes comprehensive error handling and loading states. Test scenarios include:

- Network connectivity issues
- API server errors
- Invalid authentication tokens
- Permission-based access control
- Form validation

## 📱 Mobile Support

The application is fully responsive and provides an excellent experience on:
- Desktop computers
- Tablets
- Mobile phones
- Different screen orientations
