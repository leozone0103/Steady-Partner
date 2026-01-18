# Design Document

## Overview

Steady Partner Mobile is a React Native application built with Expo that helps partners support their significant others through relationship management, cycle tracking, and AI-powered guidance. The app follows a modern mobile architecture using React Native Paper for UI, React Navigation for routing, React Query for server state, Zustand for local state, and Supabase as the backend platform.

The application is structured around four main user-facing sections accessible via bottom tab navigation: Home (daily actions), Chat (AI assistant), Reminders (calendar with cycle tracking), and Settings (preferences and partner info). Authentication and onboarding flows gate access to the main application.

## Architecture

### Technology Stack

**Frontend Framework:**
- React Native 0.74+ with TypeScript 5.3+
- Expo SDK 51+ for managed workflow and native features
- React Native Paper 5.12+ for Material Design components

**Navigation:**
- @react-navigation/native 6.1+ for routing
- @react-navigation/stack for screen transitions
- @react-navigation/bottom-tabs for main navigation

**State Management:**
- @tanstack/react-query 5.0+ for server state and caching
- zustand 4.5+ for local UI state
- React Context for authentication state

**Forms and Validation:**
- react-hook-form 7.51+ for form management
- zod 3.22+ for schema validation
- @hookform/resolvers 3.3+ for integration

**Backend:**
- Supabase for PostgreSQL database, authentication, and edge functions
- @supabase/supabase-js 2.43+ client library
- OpenAI GPT-4 via Supabase Edge Function for chat

**Native Features:**
- expo-secure-store for secure token storage
- expo-notifications for push notifications
- expo-calendar for calendar integration
- expo-haptics for haptic feedback
- @react-native-async-storage/async-storage for local storage

**Date Handling:**
- date-fns 3.6+ for date manipulation
- react-native-calendars 1.1305+ for calendar UI


### Application Architecture

The application follows a layered architecture:

```
┌─────────────────────────────────────────┐
│         Presentation Layer              │
│  (Screens, Components, Navigation)      │
└─────────────────────────────────────────┘
                  ↓
┌─────────────────────────────────────────┐
│          State Layer                    │
│  (React Query, Zustand, Context)        │
└─────────────────────────────────────────┘
                  ↓
┌─────────────────────────────────────────┐
│         Service Layer                   │
│  (API calls, Business Logic)            │
└─────────────────────────────────────────┘
                  ↓
┌─────────────────────────────────────────┐
│         Backend Layer                   │
│  (Supabase: DB, Auth, Edge Functions)   │
└─────────────────────────────────────────┘
```

**Data Flow:**
1. User interacts with UI component
2. Component calls hook (useAuth, useDateNotes, etc.)
3. Hook uses React Query to call service layer
4. Service layer makes Supabase API call
5. Response cached in React Query
6. Component re-renders with new data

### Navigation Structure

```
AppNavigator (Root)
├── AuthNavigator (unauthenticated)
│   ├── AuthScreen (login/signup)
│   └── OnboardingStack
│       ├── WelcomeScreen
│       ├── PartnerInfoScreen
│       ├── CycleAwarenessScreen
│       ├── NotificationsScreen
│       └── CompleteScreen
│
└── MainNavigator (authenticated)
    └── BottomTabNavigator
        ├── HomeScreen (Home tab)
        ├── ChatScreen (Chat tab)
        ├── RemindersScreen (Reminders tab)
        └── SettingsStack (Settings tab)
            ├── SettingsScreen
            └── PartnerInfoScreen
```

**Navigation Logic:**
- AppNavigator checks authentication state
- If not authenticated → AuthNavigator
- If authenticated but onboarding incomplete → OnboardingStack
- If authenticated and onboarding complete → MainNavigator


## Components and Interfaces

### Screen Components

#### AuthScreen
**Purpose:** Handle user authentication (login and signup)

**Props:** None (uses navigation)

**State:**
- email: string
- password: string
- isLoading: boolean
- error: string | null

**Methods:**
- handleSignIn(): Calls Supabase signInWithPassword
- handleSignUp(): Calls Supabase signUp
- Navigates to onboarding or home based on profile completion

#### HomeScreen
**Purpose:** Display daily actions, feedback system, and relationship tips

**Props:** None (uses navigation)

**State:**
- currentAction: string
- isComplete: boolean
- showFeedback: boolean
- feedbackMessage: string | null
- weeklyCount: number

**Hooks:**
- useActionFeedback() for loading weekly count
- usePartnerData() for personalization

**Methods:**
- loadRandomAction(): Selects random action from constants
- handleComplete(): Marks action as complete
- handleNewAction(): Loads new random action
- handleFeedback(rating): Saves feedback to database

#### ChatScreen
**Purpose:** AI-powered chat interface with streaming responses

**Props:** None (uses navigation)

**State:**
- messages: Array<{role: 'user' | 'assistant', content: string}>
- inputText: string
- isStreaming: boolean

**Methods:**
- handleSendMessage(): Calls chat service with message history
- streamResponse(): Processes SSE stream and updates UI incrementally
- handleError(): Displays error and allows retry

#### RemindersScreen
**Purpose:** Calendar with cycle tracking and date notes

**Props:** None (uses navigation)

**State:**
- selectedDate: string | null
- markedDates: object (calendar highlighting)
- showNoteDialog: boolean
- currentNote: string

**Hooks:**
- useDateNotes() for loading all notes
- usePartnerData() for cycle calculations

**Methods:**
- calculateCycleDays(): Returns period and PMS dates based on cycle data
- handleDatePress(date): Shows dialog for special dates or notes
- handleSaveNote(date, note): Upserts note to database
- handleDeleteNote(date): Removes note from database

#### SettingsScreen
**Purpose:** App settings and preferences management

**Props:** None (uses navigation)

**Hooks:**
- useAuth() for sign out
- usePartnerData() for displaying partner info

**Methods:**
- handleSignOut(): Clears session and navigates to auth
- navigateToPartnerInfo(): Opens partner info editing screen


### UI Components

#### DailyActionCard
**Purpose:** Display daily action with completion and feedback controls

**Props:**
```typescript
interface DailyActionCardProps {
  action: string;
  isComplete: boolean;
  onComplete: () => void;
  onNewAction: () => void;
  onFeedback: (rating: 'meh' | 'liked' | 'loved') => void;
  feedbackMessage?: string;
  showFeedback: boolean;
}
```

**Styling:**
- Card with elevation shadow
- Primary color accent (#00C9A7)
- Rounded corners (12px)
- Padding: 16px

#### ChatMessage
**Purpose:** Display individual chat message bubble

**Props:**
```typescript
interface ChatMessageProps {
  role: 'user' | 'assistant';
  content: string;
  isLoading?: boolean;
}
```

**Styling:**
- User: right-aligned, primary background
- Assistant: left-aligned, secondary background
- Max width: 80%
- Rounded corners, padding: 12px

#### Screen (Layout Component)
**Purpose:** Consistent screen wrapper with safe area handling

**Props:**
```typescript
interface ScreenProps {
  children: ReactNode;
  withScrollView?: boolean;
  withKeyboardAvoid?: boolean;
}
```

**Features:**
- SafeAreaView wrapper
- Optional ScrollView
- Optional KeyboardAvoidingView
- Consistent padding

#### FeedbackButtons
**Purpose:** Three-button feedback interface (Meh, Liked, Loved)

**Props:**
```typescript
interface FeedbackButtonsProps {
  onFeedback: (rating: 'meh' | 'liked' | 'loved') => void;
  disabled?: boolean;
}
```

#### CalendarLegend
**Purpose:** Explain calendar color coding

**Props:** None

**Display:**
- Period days indicator
- PMS days indicator
- Important dates indicator
- Notes indicator


## Data Models

### Database Schema

#### date_notes Table
```typescript
interface DateNote {
  id: string;              // UUID
  user_id: string;         // UUID, references auth.users
  date: string;            // DATE (YYYY-MM-DD)
  note: string;            // TEXT
  created_at: string;      // TIMESTAMPTZ
  updated_at: string;      // TIMESTAMPTZ
}
```

**Constraints:**
- Primary key: id
- Unique: (user_id, date)
- Foreign key: user_id → auth.users(id) ON DELETE CASCADE
- RLS: user_id = auth.uid()

#### partner_data Table
```typescript
interface PartnerData {
  id: string;              // UUID
  user_id: string;         // UUID, references auth.users, UNIQUE
  name: string | null;
  pronouns: string | null;
  anniversary: string | null;  // DATE
  birthday: string | null;     // DATE
  first_met: string | null;    // DATE
  preferences: object;         // JSONB
  cycle: CycleData;            // JSONB
  notes: string[];             // JSONB array
  created_at: string;          // TIMESTAMPTZ
  updated_at: string;          // TIMESTAMPTZ
}

interface CycleData {
  enabled: boolean;
  last_start: string | null;   // DATE
  cycle_length: number;         // default 28
  duration: number;             // default 5
}
```

**Constraints:**
- Primary key: id
- Unique: user_id
- Foreign key: user_id → auth.users(id) ON DELETE CASCADE
- RLS: user_id = auth.uid()

#### action_feedback Table
```typescript
interface ActionFeedback {
  id: string;              // UUID
  user_id: string;         // UUID, references auth.users
  action: string;          // TEXT
  date: string;            // DATE
  rating: 'meh' | 'liked' | 'loved';  // TEXT with CHECK constraint
  message: string | null;  // TEXT
  created_at: string;      // TIMESTAMPTZ
}
```

**Constraints:**
- Primary key: id
- Foreign key: user_id → auth.users(id) ON DELETE CASCADE
- Check: rating IN ('meh', 'liked', 'loved')
- RLS: user_id = auth.uid()

### Client-Side Types

#### Message (Chat)
```typescript
interface Message {
  role: 'user' | 'assistant';
  content: string;
}
```

#### Navigation Types
```typescript
type RootStackParamList = {
  Auth: undefined;
  Onboarding: undefined;
  Main: undefined;
};

type OnboardingStackParamList = {
  Welcome: undefined;
  PartnerInfo: undefined;
  CycleAwareness: undefined;
  Notifications: undefined;
  Complete: undefined;
};

type MainTabParamList = {
  Home: undefined;
  Chat: undefined;
  Reminders: undefined;
  Settings: undefined;
};

type SettingsStackParamList = {
  SettingsMain: undefined;
  PartnerInfo: undefined;
};
```


### Service Layer Interfaces

#### dateNotes.service.ts
```typescript
export const dateNotesService = {
  /**
   * Fetch all date notes for a user
   */
  getAll(userId: string): Promise<DateNote[]>,
  
  /**
   * Fetch a specific date note
   */
  getByDate(userId: string, date: string): Promise<DateNote | null>,
  
  /**
   * Create or update a date note
   */
  upsert(userId: string, date: string, note: string): Promise<DateNote>,
  
  /**
   * Delete a date note
   */
  delete(userId: string, date: string): Promise<void>
}
```

#### partnerData.service.ts
```typescript
export const partnerDataService = {
  /**
   * Fetch partner data for a user
   */
  get(userId: string): Promise<PartnerData | null>,
  
  /**
   * Create or update partner data
   */
  upsert(userId: string, data: Partial<PartnerData>): Promise<PartnerData>,
  
  /**
   * Delete partner data
   */
  delete(userId: string): Promise<void>
}
```

#### actionFeedback.service.ts
```typescript
export const actionFeedbackService = {
  /**
   * Fetch all action feedback for a user
   */
  getAll(userId: string): Promise<ActionFeedback[]>,
  
  /**
   * Create new action feedback
   */
  create(
    userId: string,
    action: string,
    date: string,
    rating: 'meh' | 'liked' | 'loved',
    message?: string
  ): Promise<ActionFeedback>,
  
  /**
   * Fetch feedback within a date range
   */
  getByDateRange(
    userId: string,
    startDate: string,
    endDate: string
  ): Promise<ActionFeedback[]>
}
```

#### chat.service.ts
```typescript
export const chatService = {
  /**
   * Send message to chat endpoint and return SSE stream
   */
  sendMessage(messages: Message[]): Promise<ReadableStream>
}
```

**Chat Service Implementation Details:**
- Calls Supabase Edge Function at `/functions/v1/chat`
- Sends POST request with messages array
- Returns ReadableStream for Server-Sent Events
- Parses `data:` prefixed lines
- Handles `[DONE]` signal to end stream
- Includes retry logic for failures


### Custom Hooks

#### useAuth
```typescript
interface UseAuthReturn {
  user: User | null;
  session: Session | null;
  isLoading: boolean;
  signIn: (email: string, password: string) => Promise<void>;
  signUp: (email: string, password: string) => Promise<void>;
  signOut: () => Promise<void>;
}

export function useAuth(): UseAuthReturn
```

**Implementation:**
- Uses Zustand store for auth state
- Wraps Supabase auth methods
- Stores session in expo-secure-store
- Handles auto-refresh of expired sessions

#### useDateNotes
```typescript
interface UseDateNotesReturn {
  notes: DateNote[];
  isLoading: boolean;
  error: Error | null;
  upsertNote: (date: string, note: string) => Promise<void>;
  deleteNote: (date: string) => Promise<void>;
}

export function useDateNotes(): UseDateNotesReturn
```

**Implementation:**
- Uses React Query for caching
- Query key: ['dateNotes', userId]
- Mutations invalidate query on success

#### usePartnerData
```typescript
interface UsePartnerDataReturn {
  data: PartnerData | null;
  isLoading: boolean;
  error: Error | null;
  updatePartnerData: (data: Partial<PartnerData>) => Promise<void>;
}

export function usePartnerData(): UsePartnerDataReturn
```

**Implementation:**
- Uses React Query for caching
- Query key: ['partnerData', userId]
- Mutations invalidate query on success

#### useActionFeedback
```typescript
interface UseActionFeedbackReturn {
  feedback: ActionFeedback[];
  weeklyCount: number;
  isLoading: boolean;
  error: Error | null;
  submitFeedback: (
    action: string,
    rating: 'meh' | 'liked' | 'loved',
    message?: string
  ) => Promise<void>;
}

export function useActionFeedback(): UseActionFeedbackReturn
```

**Implementation:**
- Uses React Query for caching
- Query key: ['actionFeedback', userId]
- Calculates weeklyCount from current week's feedback
- Mutations invalidate query on success


## State Management Strategy

### Server State (React Query)

**Configuration:**
```typescript
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 1000 * 60 * 5, // 5 minutes
      cacheTime: 1000 * 60 * 30, // 30 minutes
      retry: 2,
      refetchOnWindowFocus: false,
    },
  },
});
```

**Managed Data:**
- Date notes (query key: ['dateNotes', userId])
- Partner data (query key: ['partnerData', userId])
- Action feedback (query key: ['actionFeedback', userId])

**Benefits:**
- Automatic caching and background refetching
- Optimistic updates for mutations
- Offline support via cache
- Automatic retry on failure

### Local State (Zustand)

**Auth Store:**
```typescript
interface AuthState {
  user: User | null;
  session: Session | null;
  isLoading: boolean;
  setUser: (user: User | null) => void;
  setSession: (session: Session | null) => void;
  setLoading: (loading: boolean) => void;
}

export const useAuthStore = create<AuthState>((set) => ({
  user: null,
  session: null,
  isLoading: true,
  setUser: (user) => set({ user }),
  setSession: (session) => set({ session }),
  setLoading: (isLoading) => set({ isLoading }),
}));
```

**Managed Data:**
- Authentication state
- UI loading states
- Temporary UI state

### Component State (useState)

**Managed Data:**
- Form inputs
- Modal visibility
- Temporary UI interactions
- Chat messages (ephemeral, not persisted)


## Styling and Theming

### Theme Configuration

```typescript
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
    h1: { fontSize: 32, fontWeight: 'bold' as const },
    h2: { fontSize: 24, fontWeight: 'bold' as const },
    h3: { fontSize: 20, fontWeight: '600' as const },
    body: { fontSize: 16, fontWeight: 'normal' as const },
    caption: { fontSize: 14, fontWeight: 'normal' as const },
    small: { fontSize: 12, fontWeight: 'normal' as const },
  },
};
```

### Common Style Patterns

**Card Style:**
```typescript
{
  backgroundColor: theme.colors.surface,
  borderRadius: theme.borderRadius.lg,
  padding: theme.spacing.md,
  shadowColor: '#000',
  shadowOffset: { width: 0, height: 2 },
  shadowOpacity: 0.1,
  shadowRadius: 4,
  elevation: 3, // Android shadow
}
```

**Button Style:**
```typescript
{
  backgroundColor: theme.colors.primary,
  borderRadius: theme.borderRadius.md,
  paddingVertical: theme.spacing.sm,
  paddingHorizontal: theme.spacing.md,
}
```

**Input Style:**
```typescript
{
  borderWidth: 1,
  borderColor: theme.colors.border,
  borderRadius: theme.borderRadius.md,
  padding: theme.spacing.sm,
  fontSize: theme.typography.body.fontSize,
}
```

### React Native Paper Integration

The app uses React Native Paper's theming system:

```typescript
import { MD3LightTheme, configureFonts } from 'react-native-paper';

const paperTheme = {
  ...MD3LightTheme,
  colors: {
    ...MD3LightTheme.colors,
    primary: theme.colors.primary,
    error: theme.colors.error,
    background: theme.colors.background,
    surface: theme.colors.surface,
  },
};
```


## Key Implementation Details

### Authentication Flow

**Session Management:**
1. User authenticates via Supabase Auth
2. Session token stored in expo-secure-store
3. Token included in all Supabase requests
4. Auto-refresh handled by Supabase client
5. On logout, token cleared from secure store

**Profile Completion Check:**
```typescript
async function checkProfileComplete(userId: string): Promise<boolean> {
  const partnerData = await partnerDataService.get(userId);
  return partnerData !== null && partnerData.name !== null;
}
```

**Navigation Logic:**
```typescript
// In AppNavigator
const { user, session, isLoading } = useAuth();
const { data: partnerData } = usePartnerData();

if (isLoading) return <LoadingScreen />;
if (!user || !session) return <AuthNavigator />;
if (!partnerData || !partnerData.name) return <OnboardingNavigator />;
return <MainNavigator />;
```

### Chat Streaming Implementation

**SSE Stream Processing:**
```typescript
async function streamChatResponse(messages: Message[]): Promise<string> {
  const stream = await chatService.sendMessage(messages);
  const reader = stream.getReader();
  const decoder = new TextDecoder();
  let fullResponse = '';

  while (true) {
    const { done, value } = await reader.read();
    if (done) break;

    const chunk = decoder.decode(value);
    const lines = chunk.split('\n');

    for (const line of lines) {
      if (line.startsWith('data: ')) {
        const data = line.slice(6);
        if (data === '[DONE]') return fullResponse;
        
        try {
          const parsed = JSON.parse(data);
          const content = parsed.choices[0]?.delta?.content || '';
          fullResponse += content;
          // Update UI incrementally here
        } catch (e) {
          console.error('Parse error:', e);
        }
      }
    }
  }

  return fullResponse;
}
```

### Cycle Tracking Calculations

**Period and PMS Date Calculation:**
```typescript
function calculateCycleDays(cycleData: CycleData): {
  periodDays: string[];
  pmsDays: string[];
} {
  if (!cycleData.enabled || !cycleData.last_start) {
    return { periodDays: [], pmsDays: [] };
  }

  const lastStart = new Date(cycleData.last_start);
  const cycleLength = cycleData.cycle_length || 28;
  const duration = cycleData.duration || 5;
  const pmsOffset = 7; // Days before period

  const periodDays: string[] = [];
  const pmsDays: string[] = [];

  // Calculate for next 3 cycles
  for (let cycle = 0; cycle < 3; cycle++) {
    const cycleStart = addDays(lastStart, cycle * cycleLength);
    
    // Period days
    for (let day = 0; day < duration; day++) {
      periodDays.push(format(addDays(cycleStart, day), 'yyyy-MM-dd'));
    }
    
    // PMS days (7 days before period)
    for (let day = pmsOffset; day > 0; day--) {
      pmsDays.push(format(subDays(cycleStart, day), 'yyyy-MM-dd'));
    }
  }

  return { periodDays, pmsDays };
}
```

### Calendar Marking

**Marked Dates Object:**
```typescript
function buildMarkedDates(
  periodDays: string[],
  pmsDays: string[],
  importantDates: string[],
  noteDates: string[]
): MarkedDates {
  const marked: MarkedDates = {};

  periodDays.forEach(date => {
    marked[date] = { 
      marked: true, 
      dotColor: theme.colors.error,
      selected: true,
      selectedColor: theme.colors.error 
    };
  });

  pmsDays.forEach(date => {
    marked[date] = { 
      marked: true, 
      dotColor: theme.colors.warning,
      selected: true,
      selectedColor: theme.colors.warning 
    };
  });

  importantDates.forEach(date => {
    marked[date] = { 
      marked: true, 
      dotColor: theme.colors.special 
    };
  });

  noteDates.forEach(date => {
    if (marked[date]) {
      marked[date].marked = true;
    } else {
      marked[date] = { marked: true };
    }
  });

  return marked;
}
```


## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Property 1: Authentication Success with Valid Credentials
*For any* valid email and password combination, authenticating with Supabase should succeed and return a valid session.
**Validates: Requirements 1.1**

### Property 2: Session Token Storage After Authentication
*For any* successful authentication, the session token should be stored in expo-secure-store.
**Validates: Requirements 1.2**

### Property 3: Account Creation on Signup
*For any* new valid email and password combination, signing up should create a new user account in Supabase.
**Validates: Requirements 1.3**

### Property 4: Error Messages on Authentication Failure
*For any* invalid credentials, authentication should fail and display a descriptive error message.
**Validates: Requirements 1.4**

### Property 5: Session Clearing on Logout
*For any* authenticated user, logging out should clear the session token from secure store and navigate to the auth screen.
**Validates: Requirements 1.6**

### Property 6: Daily Action Selection Validity
*For any* request for a daily action, the returned action should be from the predefined action list.
**Validates: Requirements 3.1, 3.3**

### Property 7: Action Completion State Update
*For any* action marked as complete, the UI state should reflect completion status.
**Validates: Requirements 3.2**

### Property 8: Action Feedback Persistence
*For any* feedback submission with rating and optional message, the data should be saved to the action_feedback table with correct user_id, action, date, and rating.
**Validates: Requirements 3.4**

### Property 9: Feedback Message Display
*For any* feedback rating (meh, liked, loved), the system should display an appropriate contextual message.
**Validates: Requirements 3.5**

### Property 10: Weekly Action Count Accuracy
*For any* set of action feedback entries in the current week, the displayed count should equal the number of entries.
**Validates: Requirements 3.6**

### Property 11: Chat Message Format
*For any* message sent to the chat service, the request should include the conversation history in the correct format.
**Validates: Requirements 4.1**

### Property 12: Chat Error Handling
*For any* failed chat request, the system should display an error message and provide a retry option.
**Validates: Requirements 4.5**

### Property 13: Chat Message Formatting
*For any* message in the conversation, it should be displayed with proper formatting based on role (user vs assistant).
**Validates: Requirements 4.6**

### Property 14: Period Day Calculation
*For any* valid cycle data (enabled, last_start, cycle_length, duration), the calculated period days should be correct based on the cycle parameters.
**Validates: Requirements 5.2**

### Property 15: PMS Day Calculation
*For any* valid cycle data, the calculated PMS days should be 5-7 days before each calculated period start date.
**Validates: Requirements 5.3**

### Property 16: Important Date Highlighting
*For any* partner data with anniversary, birthday, or first_met dates, those dates should be marked for highlighting on the calendar.
**Validates: Requirements 5.4**

### Property 17: Note Indicator Display
*For any* date with an associated note, the calendar should display a visual indicator for that date.
**Validates: Requirements 5.5**

### Property 18: Date Note Persistence
*For any* note created or edited for a date, it should be saved to the date_notes table with the correct user_id and date.
**Validates: Requirements 5.7**

### Property 19: Date Note Deletion
*For any* note deleted by a user, it should be removed from the date_notes table.
**Validates: Requirements 5.8**

### Property 20: Partner Data Loading
*For any* authenticated user with partner data, navigating to partner info should load and display the current data.
**Validates: Requirements 6.1**

### Property 21: Partner Data Validation
*For any* partner information update with invalid data, the validation should reject the input.
**Validates: Requirements 6.2**

### Property 22: Partner Data Update Persistence
*For any* valid partner information update, the changes should be saved to the partner_data table.
**Validates: Requirements 6.3**

### Property 23: Cycle Tracking Toggle Persistence
*For any* cycle tracking enable/disable action, the change should be persisted in partner_data.
**Validates: Requirements 6.4**

### Property 24: Cycle Tracking Required Fields
*For any* attempt to enable cycle tracking, the system should require cycle start date, cycle length, and duration.
**Validates: Requirements 6.5**

### Property 25: RLS Data Isolation
*For any* database query, the returned data should only include records where user_id matches the authenticated user's ID.
**Validates: Requirements 9.2**

### Property 26: Secure Token Storage
*For any* authentication token, it should be stored in expo-secure-store, not in regular async storage.
**Validates: Requirements 9.4**

### Property 27: Input Validation Before API Calls
*For any* user input submitted to the backend, it should be validated against the appropriate Zod schema before the API call is made.
**Validates: Requirements 9.6**

### Property 28: Offline Cache Display
*For any* cached data in React Query, when the device is offline, the cached data should be displayed to the user.
**Validates: Requirements 10.1**

### Property 29: Offline Write Error Handling
*For any* write operation attempted while offline, the system should display an error message indicating no connectivity.
**Validates: Requirements 10.2**

### Property 30: Network Error Messages
*For any* network error, the system should display a user-friendly error message (not raw error codes).
**Validates: Requirements 10.4**

### Property 31: Form Validation Error Display
*For any* form submission with invalid data, field-specific error messages should be displayed.
**Validates: Requirements 12.1**

### Property 32: Email Format Validation
*For any* email input, the validation should reject improperly formatted email addresses.
**Validates: Requirements 12.2**

### Property 33: Date Format Validation
*For any* date input (anniversary, birthday, first_met, cycle dates), the validation should reject invalid date formats.
**Validates: Requirements 12.3, 12.4**


## Error Handling

### Authentication Errors

**Scenarios:**
- Invalid credentials
- Network timeout
- Supabase service unavailable
- Email already exists (signup)

**Handling:**
- Display user-friendly error messages
- Provide retry option
- Log errors for debugging
- Don't expose sensitive error details

**Example:**
```typescript
try {
  await supabase.auth.signInWithPassword({ email, password });
} catch (error) {
  if (error.message.includes('Invalid login credentials')) {
    setError('Email or password is incorrect');
  } else if (error.message.includes('network')) {
    setError('Network error. Please check your connection and try again.');
  } else {
    setError('An error occurred. Please try again.');
  }
}
```

### API Errors

**Scenarios:**
- Network failure
- Server error (5xx)
- Unauthorized (401)
- Not found (404)
- Validation error (400)

**Handling:**
- React Query automatic retry (2 attempts)
- Display error state in UI
- Provide manual retry option
- Log errors for monitoring

**Example:**
```typescript
const { data, error, refetch } = useQuery({
  queryKey: ['dateNotes', userId],
  queryFn: () => dateNotesService.getAll(userId),
  retry: 2,
  onError: (error) => {
    console.error('Failed to load date notes:', error);
  },
});

if (error) {
  return (
    <ErrorView 
      message="Failed to load notes" 
      onRetry={refetch}
    />
  );
}
```

### Form Validation Errors

**Scenarios:**
- Invalid email format
- Invalid date format
- Missing required fields
- Invalid cycle data

**Handling:**
- Display field-specific errors
- Prevent form submission
- Clear errors on input change
- Use Zod for validation

**Example:**
```typescript
const schema = z.object({
  email: z.string().email('Invalid email format'),
  name: z.string().min(1, 'Name is required'),
  birthday: z.string().regex(/^\d{4}-\d{2}-\d{2}$/, 'Invalid date format'),
});

const { handleSubmit, formState: { errors } } = useForm({
  resolver: zodResolver(schema),
});
```

### Offline Errors

**Scenarios:**
- No network connection
- Intermittent connectivity
- Slow network

**Handling:**
- Display cached data when available
- Show offline indicator
- Queue mutations (future enhancement)
- Provide clear error messages for write operations

**Example:**
```typescript
const mutation = useMutation({
  mutationFn: (data) => partnerDataService.upsert(userId, data),
  onError: (error) => {
    if (!navigator.onLine) {
      showToast('No internet connection. Please try again when online.');
    } else {
      showToast('Failed to save changes. Please try again.');
    }
  },
});
```


## Testing Strategy

### Dual Testing Approach

The application will use both unit tests and property-based tests to ensure comprehensive coverage:

**Unit Tests:**
- Verify specific examples and edge cases
- Test component rendering and interactions
- Test service layer functions with known inputs
- Test utility functions with specific values
- Test error conditions and boundary cases

**Property-Based Tests:**
- Verify universal properties across all inputs
- Test with randomly generated data
- Ensure correctness properties hold for all valid inputs
- Catch edge cases that might be missed in unit tests
- Run minimum 100 iterations per property test

Both testing approaches are complementary and necessary for comprehensive coverage. Unit tests catch concrete bugs with specific examples, while property tests verify general correctness across the input space.

### Property-Based Testing Configuration

**Library:** fast-check (JavaScript/TypeScript property-based testing library)

**Configuration:**
```typescript
import fc from 'fast-check';

// Example property test
describe('Feature: steady-partner-mobile, Property 6: Daily Action Selection Validity', () => {
  it('should always return an action from the predefined list', () => {
    fc.assert(
      fc.property(fc.integer(), (seed) => {
        const action = selectDailyAction(seed);
        return DAILY_ACTIONS.includes(action);
      }),
      { numRuns: 100 }
    );
  });
});
```

**Test Organization:**
- Each correctness property implemented as a single property-based test
- Tests tagged with feature name and property number
- Minimum 100 iterations per test
- Tests located alongside source files with `.test.ts` suffix

### Unit Testing Strategy

**Test Coverage:**
- Service layer functions (dateNotes, partnerData, actionFeedback, chat)
- Utility functions (date calculations, validation)
- Custom hooks (useAuth, useDateNotes, usePartnerData, useActionFeedback)
- Component logic and interactions

**Testing Library:** Jest + @testing-library/react-native

**Example Unit Test:**
```typescript
describe('dateNotesService', () => {
  it('should fetch all date notes for user', async () => {
    const userId = 'test-user-id';
    const notes = await dateNotesService.getAll(userId);
    expect(notes).toBeInstanceOf(Array);
  });

  it('should upsert a note', async () => {
    const userId = 'test-user-id';
    const date = '2024-01-15';
    const note = 'Test note';
    const result = await dateNotesService.upsert(userId, date, note);
    expect(result.note).toBe(note);
    expect(result.date).toBe(date);
  });
});
```

### Component Testing

**Test Coverage:**
- Component rendering with various props
- User interactions (button clicks, form submissions)
- State changes and side effects
- Error states and loading states

**Example Component Test:**
```typescript
describe('DailyActionCard', () => {
  it('should call onComplete when button pressed', () => {
    const onComplete = jest.fn();
    const { getByText } = render(
      <DailyActionCard 
        action="Test action" 
        isComplete={false} 
        onComplete={onComplete}
        onNewAction={jest.fn()}
        onFeedback={jest.fn()}
        showFeedback={false}
      />
    );
    fireEvent.press(getByText('Mark Complete'));
    expect(onComplete).toHaveBeenCalled();
  });

  it('should display feedback message when provided', () => {
    const { getByText } = render(
      <DailyActionCard 
        action="Test action"
        isComplete={true}
        onComplete={jest.fn()}
        onNewAction={jest.fn()}
        onFeedback={jest.fn()}
        showFeedback={true}
        feedbackMessage="Great job!"
      />
    );
    expect(getByText('Great job!')).toBeTruthy();
  });
});
```

### Integration Testing

**Manual Testing Checklist:**
- Authentication flow (login, signup, logout)
- Onboarding flow (all steps)
- Daily action completion and feedback
- Chat streaming and error handling
- Calendar date selection and note CRUD
- Settings updates
- Offline behavior
- Push notifications (when implemented)
- iOS and Android platform differences

### Test Data Generation

**For Property Tests:**
```typescript
// Generators for common data types
const emailGen = fc.emailAddress();
const dateGen = fc.date().map(d => format(d, 'yyyy-MM-dd'));
const userIdGen = fc.uuid();
const ratingGen = fc.constantFrom('meh', 'liked', 'loved');

// Cycle data generator
const cycleDataGen = fc.record({
  enabled: fc.boolean(),
  last_start: fc.option(dateGen),
  cycle_length: fc.integer({ min: 21, max: 35 }),
  duration: fc.integer({ min: 3, max: 7 }),
});
```

### Mocking Strategy

**Supabase Client:**
- Mock Supabase client for unit tests
- Use test database for integration tests
- Mock auth state in component tests

**React Query:**
- Use QueryClientProvider with test client
- Clear cache between tests
- Mock mutations for component tests

**Navigation:**
- Mock navigation prop in screen tests
- Test navigation calls without actual navigation

**Example Mock:**
```typescript
jest.mock('../services/supabase', () => ({
  supabase: {
    from: jest.fn(() => ({
      select: jest.fn(() => Promise.resolve({ data: [], error: null })),
      insert: jest.fn(() => Promise.resolve({ data: {}, error: null })),
      update: jest.fn(() => Promise.resolve({ data: {}, error: null })),
      delete: jest.fn(() => Promise.resolve({ error: null })),
    })),
  },
}));
```


## Project Structure

```
steady-partner-mobile/
├── app.json                    # Expo app configuration
├── eas.json                    # EAS build profiles
├── package.json                # Dependencies
├── tsconfig.json               # TypeScript config
├── babel.config.js             # Babel config
├── jest.config.js              # Jest configuration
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

## Environment Configuration

### Environment Variables

**.env file:**
```
EXPO_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
```

**.env.example file:**
```
EXPO_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=your-anon-key-here
```

### Expo Configuration (app.json)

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

### EAS Build Configuration (eas.json)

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

## Performance Considerations

### Optimization Strategies

**Component Optimization:**
- Use React.memo for expensive components
- Implement useMemo for expensive calculations
- Use useCallback for event handlers passed to children
- Avoid inline function definitions in render

**List Optimization:**
- Use FlatList for long lists (not ScrollView)
- Implement getItemLayout for fixed-height items
- Use keyExtractor for stable keys
- Implement windowSize for virtualization

**Image Optimization:**
- Use expo-image for optimized image loading
- Implement proper image caching
- Use appropriate image sizes
- Lazy load images when possible

**Navigation Optimization:**
- Lazy load screens with React Navigation
- Use native stack navigator for better performance
- Implement proper screen unmounting

**State Management Optimization:**
- Use React Query's staleTime to reduce refetches
- Implement proper cache invalidation
- Use optimistic updates for better UX
- Avoid unnecessary re-renders

### Performance Targets

- App launch: < 3 seconds
- Screen transitions: 60fps
- API response handling: < 500ms
- Chat streaming: Real-time updates
- Calendar rendering: < 1 second

