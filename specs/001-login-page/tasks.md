# Tasks: Login Page

**Input**: Design documents from `specs/001-login-page/`
**Prerequisites**: plan.md, spec.md, data-model.md, contracts/api.md, quickstart.md

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure

- [ ] T001 Install `react-hook-form`, `zod`, `@hookform/resolvers`, `axios`, `sonner` via npm/yarn
- [ ] T002 [P] Create feature directory structure in `src/features/auth/` and `src/shared/`

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [ ] T003 Create `apiClient` Axios instance in `src/shared/lib/apiClient.ts`
- [ ] T004 [P] Create generic UI components (`Input.tsx`, `Button.tsx`) in `src/shared/components/`
- [ ] T005 Setup Sonner `<Toaster />` in the root app component `src/App.tsx` (or `main.tsx`)

**Checkpoint**: Foundation ready - user story implementation can now begin.

---

## Phase 3: User Story 1 - Authenticate with Credentials (Priority: P1) 🎯 MVP

**Goal**: Ensure the user can enter credentials and trigger authentication.

**Independent Test**: Enter valid credentials and observe successful authentication flow.

### Implementation for User Story 1

- [ ] T006 [P] [US1] Define `LoginCredentials`, `User`, `AuthResponse` types in `src/features/auth/types/auth.ts`
- [ ] T007 [US1] Implement authentication service `login` method in `src/features/auth/services/authService.ts`
- [ ] T008 [US1] Implement `useAuth` hook to wrap the auth service in `src/features/auth/hooks/useAuth.ts`
- [ ] T009 [US1] Create the base `LoginForm` component structure in `src/features/auth/components/LoginForm.tsx`
- [ ] T010 [US1] Integrate `useAuth` into `src/features/auth/components/LoginForm.tsx` to handle submission

**Checkpoint**: At this point, User Story 1 should be functional for successful logins.

---

## Phase 4: User Story 2 - Receive Validation Feedback (Priority: P1)

**Goal**: Ensure the user sees clear validation messages when inputs are invalid.

**Independent Test**: Blur the fields or submit with invalid inputs and verify error messages appear.

### Implementation for User Story 2

- [ ] T011 [P] [US2] Create Zod schema for login in `src/features/auth/schemas/loginSchema.ts`
- [ ] T012 [US2] Integrate `react-hook-form` and the Zod schema into `src/features/auth/components/LoginForm.tsx`
- [ ] T013 [US2] Update `src/shared/components/Input.tsx` to accept and display validation error messages

**Checkpoint**: Form validation is now active and providing feedback to the user.

---

## Phase 5: User Story 3 - Receive Error Feedback on Failure (Priority: P1)

**Goal**: Ensure the user is notified if authentication fails.

**Independent Test**: Submit invalid credentials and verify that an error toast appears and the loading state works.

### Implementation for User Story 3

- [ ] T014 [P] [US3] Update `src/features/auth/services/authService.ts` to handle and format API errors
- [ ] T015 [US3] Update `src/features/auth/hooks/useAuth.ts` to trigger a Sonner error toast on failure
- [ ] T016 [US3] Update `src/features/auth/components/LoginForm.tsx` to display loading state on the submit button during request

**Checkpoint**: The application handles and communicates authentication errors correctly.

---

## Phase 6: User Story 4 - Session Persistence (Priority: P2)

**Goal**: Ensure the user session persists across page reloads.

**Independent Test**: Authenticate successfully, reload the page, and verify the user is still logged in.

### Implementation for User Story 4

- [ ] T017 [US4] Update `src/features/auth/services/authService.ts` to store the token in `localStorage` on success
- [ ] T018 [US4] Add a request interceptor in `src/shared/lib/apiClient.ts` to automatically attach the stored token
- [ ] T019 [US4] Update `src/features/auth/hooks/useAuth.ts` to check `localStorage` for a token on mount

**Checkpoint**: User sessions are now persistent.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Improvements that affect multiple user stories

- [ ] T020 [P] Implement responsive layout improvements (mobile vs desktop) in `src/features/auth/components/LoginForm.tsx`
- [ ] T021 [P] Add password visibility toggle (show/hide) in `src/features/auth/components/LoginForm.tsx`
- [ ] T022 [P] Add "Forgot password" placeholder link in `src/features/auth/components/LoginForm.tsx`

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately
- **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS all user stories
- **User Stories (Phase 3+)**: All depend on Foundational phase completion
  - User stories can then proceed in parallel or sequentially.
- **Polish (Final Phase)**: Depends on all desired user stories being complete

### Parallel Opportunities

- All Setup tasks marked [P] can run in parallel
- All Foundational tasks marked [P] can run in parallel (within Phase 2)
- Models/types within a story marked [P] can run in parallel (e.g., T006, T011, T014)

---

## Parallel Example: User Story 2

```bash
# Launch validation setup in parallel:
Task: "Create Zod schema for login in src/features/auth/schemas/loginSchema.ts"
Task: "Update src/shared/components/Input.tsx to accept and display validation error messages"
```

---

## Implementation Strategy

### Incremental Delivery

1. Complete Setup + Foundational → Foundation ready
2. Add User Story 1 → Test independently → Deploy/Demo (MVP!)
3. Add User Story 2 → Test independently → Deploy/Demo
4. Add User Story 3 → Test independently → Deploy/Demo
5. Add User Story 4 → Test independently → Deploy/Demo
6. Each story adds value without breaking previous stories
