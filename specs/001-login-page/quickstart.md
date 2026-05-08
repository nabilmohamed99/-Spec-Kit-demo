# Quickstart: Login Page Feature

This quickstart guides you on how to set up, run, and test the Login Page feature.

## Setup Instructions

1. **Install Dependencies**
   Ensure all dependencies are installed, including the newly specified ones:
   ```bash
   npm install
   npm install react-hook-form zod @hookform/resolvers/zod axios sonner
   ```

2. **Environment Configuration**
   If an API URL is required, configure it in your `.env` file:
   ```env
   VITE_API_BASE_URL=http://localhost:3000/api
   ```

3. **Run the Development Server**
   ```bash
   npm run dev
   ```

## Integration

To integrate the login page into the app routing:

1. Import the `LoginForm` component or `LoginPage` view into your router configuration.
2. Ensure the `<Toaster />` from `sonner` is placed at the root of your application (e.g., in `App.tsx` or `main.tsx`) so that toast notifications can render correctly.

Example:
```tsx
import { Toaster } from 'sonner';
import { LoginPage } from './features/auth/pages/LoginPage';

function App() {
  return (
    <>
      <Toaster position="top-right" richColors />
      <Router>
        <Route path="/login" element={<LoginPage />} />
      </Router>
    </>
  );
}
```
