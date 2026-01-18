# Steady Partner Mobile - Technical Specification

## Overview

This document provides a complete technical specification for building the Steady Partner mobile application using React Native and Expo. This spec is designed to be executed by any AI agent with minimal ambiguity.

---

## 1. Technology Stack

### 1.1 Core Framework
- **React Native** 0.74+
- **Expo SDK** 51+
- **TypeScript** 5.3+
- **Node.js** 18+ (LTS)

### 1.2 UI & Styling
- **React Native Paper** 5.12+ (Material Design components)
- **React Native Safe Area Context** (for safe area handling)
- **Expo Vector Icons** (icon library)
- **StyleSheet API** (React Native styling)

### 1.3 Navigation
- **@react-navigation/native** 6.1+
- **@react-navigation/stack** (for screen transitions)
- **@react-navigation/bottom-tabs** (for main navigation)

### 1.4 State Management
- **@tanstack/react-query** 5.0+ (server state)
- **zustand** 4.5+ (local state)
- **React Context** (auth state)

### 1.5 Forms & Validation
- **react-hook-form** 7.51+
- **zod** 3.22+
- **@hookform/resolvers** 3.3+

### 1.6 Date & Calendar
- **date-fns** 3.6+
- **react-native-calendars** 1.1305+

### 1.7 Backend & Database
- **@supabase/supabase-js** 2.43+
- **Supabase** (PostgreSQL, Auth, Edge Functions)
- **OpenAI GPT-4** (via Supabase Edge Function)

### 1.8 Native Features
- **expo-notifications** (push notifications)
- **expo-calendar** (calendar integration)
- **expo-haptics** (haptic feedback)
- **expo-secure-store** (secure token storage)
- **@react-native-async-storage/async-storage** (local storage)

### 1.9 Development Tools
- **Expo Go** (development testing)
- **EAS CLI** (build and deployment)
- **Jest** (unit testing)
- **@testing-library/react-native** (component testing)

---

## 2. Project Structure

```
steady-partner-mobile/
├── app.json                    # Expo app configuration
├── eas.json                    # EAS build profiles
├── package.json                # Dependencies
├── tsconfig.json               # TypeScript config
├── babel.config.js             # Babel config
├── .env                        # Environment variables (gitignored)
├── .env.example                # Environment template
├── .gitignore
├── App.tsx                     # Root component
│
├── src/
│   ├── navigation/
│   │   ├── AppNavigator.tsx           # Root navigator with auth logic
│   │   ├── AuthNavigator.tsx          # Auth & onboarding stack
│   │   ├── MainNavigator.tsx          # Bottom tab navigator
│   │   └── types.ts                   # Navigation type definitions
│   │
│   ├── screens/
│   │   ├── auth/
│   │   │   └── AuthScreen.tsx         # Login/signup screen
│   │   ├── onboarding/
│   │   │   ├── WelcomeScreen.tsx
│   │   │   ├── PartnerInfoScreen.tsx
│   │   │   ├── CycleAwarenessScreen.tsx
│   │   │   ├── NotificationsScreen.tsx
│   │   │   └── CompleteScreen.tsx
│   │   ├── home/
│   │   │   └── HomeScreen.tsx         # Main dashboard
│   │   ├── chat/
│   │   │   └── ChatScreen.tsx         # AI chat interface
│   │   ├── reminders/
│   │   │   └── RemindersScreen.tsx    # Calendar & reminders
│   │   └── settings/
│   │       ├── SettingsScreen.tsx     # Settings menu
│   │       └── PartnerInfoScreen.tsx  # Edit partner info
│   │
│   ├── components/
│   │   ├── ui/
│   │   │   ├── Button.tsx             # Custom button wrapper
│   │   │   ├── Card.tsx               # Card component
│   │   │   ├── Input.tsx              # Input wrapper
│   │   │   └── LoadingSpinner.tsx     # Loading indicator
│   │   ├── layout/
│   │   │   ├── Screen.tsx             # Screen wrapper with safe area
│   │   │   └── KeyboardAvoidingView.tsx
│   │   └── features/
│   │       ├── DailyActionCard.tsx    # Daily action display
│   │       ├── FeedbackButtons.tsx    # Action feedback UI
│   │       ├── ChatMessage.tsx        # Chat message bubble
│   │       └── CalendarLegend.tsx     # Calendar legend
│   │
│   ├── hooks/
│   │   ├── useAuth.ts                 # Auth hook
│   │   ├── useSupabase.ts             # Supabase client hook
│   │   ├── useDateNotes.ts            # Date notes queries
│   │   ├── usePartnerData.ts          # Partner data queries
│   │   └── useActionFeedback.ts       # Action feedback queries
│   │
│   ├── services/
│   │   ├── supabase.ts                # Supabase client initialization
│   │   ├── dateNotes.service.ts       # Date notes CRUD operations
│   │   ├── partnerData.service.ts     # Partner data CRUD operations
│   │   ├── actionFeedback.service.ts  # Action feedback CRUD operations
│   │   └── chat.service.ts            # Chat API calls
│   │
│   ├── store/
│   │   └── authStore.ts               # Zustand auth store
│   │
│   ├── types/
│   │   ├── database.types.ts          # Supabase generated types
│   │   ├── navigation.types.ts        # Navigation param types
│   │   └── models.ts                  # App-specific types
│   │
│   ├── utils/
│   │   ├── date.ts                    # Date utility functions
│   │   ├── validation.ts              # Zod schemas
│   │   └── constants.ts               # App constants
│   │
│   ├── constants/
│   │   ├── dailyActions.ts            # Daily action strings
│   │   ├── relationshipTips.ts        # Relationship tip strings
│   │   └── feedbackMessages.ts        # Feedback message strings
│   │
│   └── theme/
│       └── theme.ts                   # React Native Paper theme
│
└── assets/
    ├── images/
    │   ├── icon.png                   # App icon
    │   ├── splash.png                 # Splash screen
    │   └── adaptive-icon.png          # Android adaptive icon
    └── fonts/                         # Custom fonts (if any)
```

---

## 3. Database Schema

### 3.1 Tables

#### date_notes
```sql
CREATE TABLE date_notes (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE NOT NULL,
  date DATE NOT NULL,
  note TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW() NOT NULL,
  updated_at TIMESTAMPTZ DEFAULT NOW() NOT NULL,
  UNIQUE(user_id, date)
);
```

#### partner_data
```sql
CREATE TABLE partner_data (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE NOT NULL UNIQUE,
  name TEXT,
  pronouns TEXT,
  anniversary DATE,
  birthday DATE,
  first_met DATE,
  preferences JSONB DEFAULT '{}'::jsonb,
  cycle JSONB DEFAULT '{"enabled": false, "last_start": null, "cycle_length": 28, "duration": 5}'::jsonb,
  notes JSONB DEFAULT '[]'::jsonb,
  created_at TIMESTAMPTZ DEFAULT NOW() NOT NULL,
  updated_at TIMESTAMPTZ DEFAULT NOW() NOT NULL
);
```

#### action_feedback
```sql
CREATE TABLE action_feedback (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE NOT NULL,
  action TEXT NOT NULL,
  date DATE NOT NULL,
  rating TEXT NOT NULL CHECK (rating IN ('meh', 'liked', 'loved')),
  message TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW() NOT NULL
);
```

### 3.2 Row Level Security (RLS)

All tables have RLS enabled with policies:
- Users can only SELECT/INSERT/UPDATE/DELETE their own data
- Policy: `auth.uid() = user_id`

### 3.3 Edge Functions

#### chat
- **Path:** `/functions/v1/chat`
- **Method:** POST
- **Body:** `{ messages: Array<{role: string, content: string}> }`
- **Response:** Server-Sent Events (SSE) stream from OpenAI
- **Authentication:** Bearer token (Supabase anon key)

---

## 4. Application Architecture

### 4.1 Navigation Flow

```
AppNavigator (Root)
├── AuthNavigator (if not authenticated)
│   ├── AuthScreen
│   └── OnboardingStack
│       ├── WelcomeScreen
│       ├── PartnerInfoScreen
│       ├── CycleAwarenessScreen
│       ├── NotificationsScreen
│       └── CompleteScreen
│
└── MainNavigator (if authenticated)
    └── BottomTabNavigator
        ├── HomeScreen (tab: "Home")
        ├── ChatScreen (tab: "Chat")
        ├── RemindersScreen (tab: "Reminders")
        └── SettingsStack (tab: "Settings")
            ├── SettingsScreen
            └── PartnerInfoScreen
```

### 4.2 State Management Strategy

**Server State (React Query):**
- Date notes
- Partner data
- Action feedback
- Chat messages (ephemeral)

**Local State (Zustand):**
- Auth state (user, session)
- UI state (loading, errors)

**Component State (useState):**
- Form inputs
- UI interactions
- Temporary data

### 4.3 Data Flow

1. **User Action** → Component
2. **Component** → Service Layer (API call)
3. **Service Layer** → Supabase Client
4. **Supabase** → Database/Edge Function
5. **Response** → React Query Cache
6. **Cache** → Component Re-render

---

## 5. Screen Specifications

### 5.1 AuthScreen
**Purpose:** User login and signup

**UI Elements:**
- Email input field
- Password input field
- "Sign In" button
- "Sign Up" button
- Error message display

**Logic:**
- Use Supabase Auth `signInWithPassword()` and `signUp()`
- Store session in SecureStore
- Navigate to onboarding or home based on profile completion

### 5.2 HomeScreen
**Purpose:** Daily dashboard with actions and tips

**UI Elements:**
- Date display
- Daily action card with:
  - Action text
  - "Mark Complete" button
  - "New Action" button
  - Feedback buttons (Meh, Liked, Loved)
  - Feedback message display
- Relationship tip card
- Quick action buttons (Chat, Partner Info)
- Weekly progress counter

**Logic:**
- Load random daily action on mount
- Track action completion state
- Save feedback to `action_feedback` table
- Load weekly feedback count from date range query

### 5.3 ChatScreen
**Purpose:** AI-powered relationship chat

**UI Elements:**
- Message list (ScrollView)
- Message bubbles (user vs assistant)
- Text input field
- Send button
- Loading indicator during streaming

**Logic:**
- Maintain message array in state
- Call `/functions/v1/chat` endpoint
- Stream response using SSE
- Update assistant message incrementally
- Handle errors and rate limits

### 5.4 RemindersScreen
**Purpose:** Calendar with cycle tracking and notes

**UI Elements:**
- Calendar component (react-native-calendars)
- Legend showing:
  - Period days (highlighted)
  - PMS days (highlighted)
  - Important dates (highlighted)
  - Dates with notes (border)
- Upcoming events list
- Cycle reminders list
- Recent activity list

**Logic:**
- Calculate period and PMS days from partner data
- Load date notes from database
- Handle date click to show:
  - Special date info dialog (period/PMS/important)
  - Note dialog (view/edit/delete)
- CRUD operations for date notes

### 5.5 SettingsScreen
**Purpose:** App settings and partner management

**UI Elements:**
- Partner info section (navigate to PartnerInfoScreen)
- Cycle tracking toggle
- Notification preferences
- Account section (sign out)

**Logic:**
- Load partner data
- Update preferences
- Handle sign out

---

## 6. Component Specifications

### 6.1 DailyActionCard
**Props:**
- `action: string`
- `isComplete: boolean`
- `onComplete: () => void`
- `onNewAction: () => void`
- `onFeedback: (rating: 'meh' | 'liked' | 'loved') => void`
- `feedbackMessage?: string`
- `showFeedback: boolean`

**Styling:**
- Card with elevation/shadow
- Primary color accent
- Rounded corners
- Padding: 16px

### 6.2 ChatMessage
**Props:**
- `role: 'user' | 'assistant'`
- `content: string`
- `isLoading?: boolean`

**Styling:**
- User messages: right-aligned, primary color background
- Assistant messages: left-aligned, secondary color background
- Max width: 80%
- Rounded corners
- Padding: 12px

### 6.3 Screen (Layout Component)
**Props:**
- `children: ReactNode`
- `withScrollView?: boolean`
- `withKeyboardAvoid?: boolean`

**Features:**
- SafeAreaView wrapper
- Optional ScrollView
- Optional KeyboardAvoidingView
- Consistent padding

---

## 7. Service Layer Specifications

### 7.1 dateNotes.service.ts

```typescript
export const dateNotesService = {
  getAll(userId: string): Promise<DateNote[]>
  getByDate(userId: string, date: string): Promise<DateNote | null>
  upsert(userId: string, date: string, note: string): Promise<DateNote>
  delete(userId: string, date: string): Promise<void>
}
```

### 7.2 partnerData.service.ts

```typescript
export const partnerDataService = {
  get(userId: string): Promise<PartnerData | null>
  upsert(userId: string, data: Partial<PartnerData>): Promise<PartnerData>
  delete(userId: string): Promise<void>
}
```

### 7.3 actionFeedback.service.ts

```typescript
export const actionFeedbackService = {
  getAll(userId: string): Promise<ActionFeedback[]>
  create(userId: string, action: string, date: string, rating: Rating, message?: string): Promise<ActionFeedback>
  getByDateRange(userId: string, startDate: string, endDate: string): Promise<ActionFeedback[]>
}
```

### 7.4 chat.service.ts

```typescript
export const chatService = {
  sendMessage(messages: Message[]): Promise<ReadableStream>
}
```

---

## 8. Styling Guidelines

### 8.1 Theme Configuration

```typescript
// theme.ts
export const theme = {
  colors: {
    primary: '#00C9A7',      // Teal/mint green
    secondary: '#F5F5F5',    // Light gray
    background: '#FFFFFF',   // White
    surface: '#FFFFFF',      // White
    error: '#EF4444',        // Red
    text: '#1F2937',         // Dark gray
    textSecondary: '#6B7280', // Medium gray
    border: '#E5E7EB',       // Light gray
    warning: '#F59E0B',      // Orange (for PMS)
    special: '#EC4899',      // Pink (for important dates)
  },
  spacing: {
    xs: 4,
    sm: 8,
    md: 16,
    lg: 24,
    xl: 32,
  },
  borderRadius: {
    sm: 8,
    md: 12,
    lg: 16,
    xl: 24,
  },
  typography: {
    h1: { fontSize: 32, fontWeight: 'bold' },
    h2: { fontSize: 24, fontWeight: 'bold' },
    h3: { fontSize: 20, fontWeight: '600' },
    body: { fontSize: 16, fontWeight: 'normal' },
    caption: { fontSize: 14, fontWeight: 'normal' },
    small: { fontSize: 12, fontWeight: 'normal' },
  },
};
```

### 8.2 Common Patterns

**Card:**
```typescript
{
  backgroundColor: theme.colors.surface,
  borderRadius: theme.borderRadius.lg,
  padding: theme.spacing.md,
  shadowColor: '#000',
  shadowOffset: { width: 0, height: 2 },
  shadowOpacity: 0.1,
  shadowRadius: 4,
  elevation: 3,
}
```

**Button:**
```typescript
{
  backgroundColor: theme.colors.primary,
  borderRadius: theme.borderRadius.md,
  paddingVertical: theme.spacing.sm,
  paddingHorizontal: theme.spacing.md,
}
```

---

## 9. Environment Configuration

### 9.1 Environment Variables

Create `.env` file:
```
EXPO_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
```

### 9.2 app.json Configuration

```json
{
  "expo": {
    "name": "Steady Partner",
    "slug": "steady-partner",
    "version": "1.0.0",
    "orientation": "portrait",
    "icon": "./assets/images/icon.png",
    "userInterfaceStyle": "light",
    "splash": {
      "image": "./assets/images/splash.png",
      "resizeMode": "contain",
      "backgroundColor": "#ffffff"
    },
    "ios": {
      "supportsTablet": true,
      "bundleIdentifier": "com.steadypartner.app"
    },
    "android": {
      "adaptiveIcon": {
        "foregroundImage": "./assets/images/adaptive-icon.png",
        "backgroundColor": "#ffffff"
      },
      "package": "com.steadypartner.app"
    },
    "plugins": [
      "expo-secure-store",
      "expo-notifications",
      "expo-calendar"
    ]
  }
}
```

### 9.3 eas.json Configuration

```json
{
  "cli": {
    "version": ">= 5.9.0"
  },
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal"
    },
    "preview": {
      "distribution": "internal"
    },
    "production": {}
  },
  "submit": {
    "production": {}
  }
}
```

---

## 10. Testing Strategy

### 10.1 Unit Tests

**Test Coverage:**
- Service layer functions
- Utility functions
- Custom hooks
- Component logic

**Example:**
```typescript
// dateNotes.service.test.ts
describe('dateNotesService', () => {
  it('should fetch all date notes for user', async () => {
    const notes = await dateNotesService.getAll('user-id');
    expect(notes).toBeInstanceOf(Array);
  });
});
```

### 10.2 Component Tests

**Test Coverage:**
- Component rendering
- User interactions
- Prop handling
- State changes

**Example:**
```typescript
// DailyActionCard.test.tsx
describe('DailyActionCard', () => {
  it('should call onComplete when button pressed', () => {
    const onComplete = jest.fn();
    const { getByText } = render(
      <DailyActionCard action="Test" isComplete={false} onComplete={onComplete} />
    );
    fireEvent.press(getByText('Mark Complete'));
    expect(onComplete).toHaveBeenCalled();
  });
});
```

### 10.3 Manual Testing Checklist

- [ ] Authentication flow (login, signup, logout)
- [ ] Onboarding flow (all steps)
- [ ] Daily action completion and feedback
- [ ] Chat streaming and error handling
- [ ] Calendar date selection and note CRUD
- [ ] Settings updates
- [ ] Offline behavior
- [ ] Push notifications
- [ ] iOS and Android platform differences

---

## 11. Deployment Process

### 11.1 Prerequisites

- Expo account
- Apple Developer account ($99/year) for iOS
- Google Play Developer account ($25 one-time) for Android
- EAS CLI installed: `npm install -g eas-cli`

### 11.2 Initial Setup

```bash
# Login to Expo
eas login

# Configure project
eas build:configure
```

### 11.3 Development Builds

```bash
# iOS development build
eas build --platform ios --profile development

# Android development build
eas build --platform android --profile development
```

### 11.4 Production Builds

```bash
# iOS production build
eas build --platform ios --profile production

# Android production build
eas build --platform android --profile production
```

### 11.5 App Store Submission

```bash
# Submit to App Store
eas submit --platform ios

# Submit to Google Play
eas submit --platform android
```

### 11.6 OTA Updates

```bash
# Publish update to production
eas update --branch production --message "Bug fixes and improvements"
```

**OTA Update Rules:**
- Only JavaScript/asset changes
- No native code changes
- Users get updates automatically
- Great for quick bug fixes

---

## 12. Implementation Order

### Phase 1: Project Setup (Week 1)
1. Initialize Expo project
2. Install dependencies
3. Configure TypeScript
4. Set up folder structure
5. Configure Supabase client
6. Set up navigation structure
7. Create theme configuration

### Phase 2: Authentication (Week 1-2)
1. Create AuthScreen UI
2. Implement Supabase Auth integration
3. Create auth hook
4. Set up protected routes
5. Implement session persistence

### Phase 3: Core Screens (Week 2-3)
1. HomeScreen with daily actions
2. Action feedback system
3. Weekly progress tracking
4. ChatScreen with streaming
5. Basic navigation between screens

### Phase 4: Calendar & Reminders (Week 3-4)
1. RemindersScreen with calendar
2. Date notes CRUD
3. Cycle tracking calculations
4. Important dates display
5. Calendar legend

### Phase 5: Onboarding & Settings (Week 4-5)
1. Onboarding flow screens
2. Partner data collection
3. SettingsScreen
4. Partner info editing
5. Preferences management

### Phase 6: Polish & Testing (Week 5-6)
1. UI polish and animations
2. Error handling
3. Loading states
4. Unit tests
5. Manual testing on devices
6. Performance optimization

### Phase 7: Deployment (Week 6)
1. App store assets (icons, screenshots)
2. Production builds
3. App store listings
4. Submit for review
5. Monitor and respond to feedback

---

## 13. Key Implementation Notes

### 13.1 Authentication Flow
- Use `expo-secure-store` for storing auth tokens
- Implement auto-refresh for expired sessions
- Handle auth state changes in AppNavigator
- Redirect to onboarding if profile incomplete

### 13.2 Chat Streaming
- Use `fetch` with `ReadableStream` for SSE
- Parse `data:` prefixed lines
- Handle `[DONE]` signal
- Implement retry logic for failures
- Show loading indicator during streaming

### 13.3 Calendar Integration
- Use `react-native-calendars` for UI
- Calculate cycle phases from partner data
- Use `modifiers` and `modifiersStyles` for highlighting
- Implement date click handlers for dialogs
- Store notes with ISO date format (YYYY-MM-DD)

### 13.4 Offline Support
- Use React Query's cache for offline reads
- Queue mutations when offline (future enhancement)
- Show offline indicator in UI
- Handle network errors gracefully

### 13.5 Performance Optimization
- Use `React.memo` for expensive components
- Implement `FlatList` for long lists
- Lazy load screens with React Navigation
- Optimize images with `expo-image`
- Use `useMemo` and `useCallback` appropriately

---

## 14. Success Criteria

### 14.1 Functional Requirements
- [ ] Users can sign up and log in
- [ ] Users can complete onboarding
- [ ] Daily actions display and can be marked complete
- [ ] Feedback system works and saves to database
- [ ] AI chat streams responses correctly
- [ ] Calendar displays with proper highlighting
- [ ] Date notes can be created, edited, and deleted
- [ ] Settings can be updated
- [ ] App works on both iOS and Android

### 14.2 Non-Functional Requirements
- [ ] App loads in < 3 seconds
- [ ] Smooth 60fps animations
- [ ] No crashes during normal use
- [ ] Accessible to screen readers
- [ ] Works offline for cached data
- [ ] Secure token storage
- [ ] Proper error handling throughout

### 14.3 User Experience
- [ ] Intuitive navigation
- [ ] Clear feedback for all actions
- [ ] Consistent design language
- [ ] Helpful error messages
- [ ] Smooth transitions between screens
- [ ] Native feel on both platforms

---

## 15. Maintenance & Updates

### 15.1 Regular Updates
- Bug fixes via OTA updates
- Feature additions via app store updates
- Database migrations via Supabase
- Monitor crash reports and analytics

### 15.2 Monitoring
- Set up error tracking (Sentry)
- Monitor API usage (Supabase dashboard)
- Track user engagement metrics
- Monitor app store reviews

### 15.3 Future Enhancements
- Push notifications for reminders
- Widget support (iOS/Android)
- Apple Watch companion app
- Shared calendar with partner
- Advanced analytics and insights
- Premium features

---

## Conclusion

This specification provides a complete blueprint for building the Steady Partner mobile application. Follow the implementation order, adhere to the architectural patterns, and reference this document for any ambiguities during development.
