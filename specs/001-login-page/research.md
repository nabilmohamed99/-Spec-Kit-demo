# Phase 0: Research & Technical Decisions

## Decisions

### 1. HTTP Client
- **Decision**: `axios`
- **Rationale**: Specifically requested by the user. It is the designated API communication tool in the project constitution. It provides built-in support for request/response interceptors which is crucial for handling authentication tokens automatically.
- **Alternatives considered**: `fetch` API (native but lacks built-in interceptors without boilerplate).

### 2. Toast Notifications
- **Decision**: `sonner`
- **Rationale**: Specifically requested by the user. It is highly performant, accessible, and provides a modern look-and-feel that aligns well with TailwindCSS. It will be used to show clear error messages (e.g., failed login) and success states.
- **Alternatives considered**: `react-toastify` or `react-hot-toast` (not chosen per user request).

### 3. Form Management and Validation
- **Decision**: `react-hook-form` with `zod`
- **Rationale**: Standardized in the project constitution. React Hook Form minimizes re-renders, and Zod provides robust, type-safe schema validation that can run on blur and submit as required by the specification.

### 4. Session Persistence
- **Decision**: Token storage in `localStorage`
- **Rationale**: Standard approach for SPA (Single Page Applications) to persist sessions across page reloads without requiring complex backend cookie setup initially.
- **Alternatives considered**: `sessionStorage` (lost on tab close), HTTP-only cookies (more secure but requires backend alignment).

### 5. Testing
- **Decision**: Vitest and React Testing Library
- **Rationale**: De facto standard for React/Vite applications. Ensures we can test form interactions, validation feedback, and API calls independently.
