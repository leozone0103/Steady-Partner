# Steady Partner - Mobile App

A React Native mobile application for relationship coaching and partner support, helping users improve their relationships through daily actions, AI guidance, cycle awareness, and smart reminders.

## Tech Stack

### Frontend
- **React Native** with **Expo** (SDK 51+)
- **TypeScript** for type safety
- **React Navigation** for routing (Stack + Bottom Tabs)
- **React Native Paper** for UI components (Material Design)
- **React Query (TanStack Query)** for server state management
- **Zustand** for local state management
- **React Hook Form + Zod** for form handling and validation
- **date-fns** for date manipulation
- **React Native Calendars** for calendar UI
- **Expo Vector Icons** for icons

### Backend
- **Supabase** (PostgreSQL + Auth + Edge Functions)
- **OpenAI GPT-4** via Supabase Edge Functions
- **Supabase Storage** for any file uploads (future)

### Native Features
- **expo-notifications** - Push notifications
- **expo-calendar** - Calendar integration
- **expo-haptics** - Haptic feedback
- **expo-secure-store** - Secure token storage
- **@react-native-async-storage/async-storage** - Local data persistence

### Development & Deployment
- **Expo Go** for development testing
- **EAS Build** for production builds
- **EAS Submit** for app store deployment
- **EAS Update** for OTA updates
- **Jest + React Native Testing Library** for testing

## Project Structure

```
steady-partner-mobile/
├── app.json                    # Expo configuration
├── eas.json                    # EAS build configuration
├── package.json
├── tsconfig.json
├── .env                        # Environment variables
├── App.tsx                     # Entry point
├── src/
│   ├── navigation/             # Navigation configuration
│   │   ├── AppNavigator.tsx    # Root navigator
│   │   ├── AuthNavigator.tsx   # Auth flow navigator
│   │   └── MainNavigator.tsx   # Main app navigator (bottom tabs)
│   ├── screens/                # Screen components
│   │   ├── auth/
│   │   │   └── AuthScreen.tsx
│   │   ├── onboarding/
│   │   │   ├── WelcomeScreen.tsx
│   │   │   ├── PartnerInfoScreen.tsx
│   │   │   ├── CycleAwarenessScreen.tsx
│   │   │   ├── NotificationsScreen.tsx
│   │   │   └── CompleteScreen.tsx
│   │   ├── home/
│   │   │   └── HomeScreen.tsx
│   │   ├── chat/
│   │   │   └── ChatScreen.tsx
│   │   ├── reminders/
│   │   │   └── RemindersScreen.tsx
│   │   └── settings/
│   │       ├── SettingsScreen.tsx
│   │       └── PartnerInfoScreen.tsx
│   ├── components/             # Reusable components
│   │   ├── ui/                 # Base UI components
│   │   ├── layout/             # Layout components
│   │   └── features/           # Feature-specific components
│   ├── hooks/                  # Custom React hooks
│   │   ├── useAuth.ts
│   │   └── useSupabase.ts
│   ├── services/               # API service layer
│   │   ├── supabase.ts         # Supabase client
│   │   ├── dateNotes.ts        # Date notes CRUD
│   │   ├── partnerData.ts      # Partner data CRUD
│   │   └── actionFeedback.ts   # Action feedback CRUD
│   ├── store/                  # Zustand stores
│   │   └── authStore.ts
│   ├── types/                  # TypeScript types
│   │   ├── database.types.ts   # Supabase generated types
│   │   └── navigation.types.ts # Navigation types
│   ├── utils/                  # Utility functions
│   │   └── date.ts
│   ├── constants/              # App constants
│   │   ├── dailyActions.ts
│   │   ├── relationshipTips.ts
│   │   └── feedbackMessages.ts
│   └── theme/                  # Theme configuration
│       └── theme.ts            # React Native Paper theme
└── assets/                     # Static assets
    ├── images/
    ├── fonts/
    └── adaptive-icon.png
```

## Database Schema

Uses the same Supabase schema as the web version:

### Tables
1. **date_notes** - Calendar notes for specific dates
2. **partner_data** - Partner information and preferences
3. **action_feedback** - Daily action completion feedback

### Edge Functions
1. **chat** - OpenAI GPT-4 streaming chat endpoint

## Core Features

1. **Authentication** - Email/password via Supabase Auth
2. **Onboarding** - Multi-step partner setup flow
3. **Home Dashboard** - Daily actions, tips, progress tracking
4. **AI Chat** - Streaming chat with relationship advisor
5. **Calendar & Reminders** - Period tracking, important dates, custom notes
6. **Settings** - Partner info management, app preferences

## Environment Variables

Create `.env` file:
```
EXPO_PUBLIC_SUPABASE_URL=your_supabase_url
EXPO_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

## Development Setup

```bash
# Install dependencies
npm install

# Start development server
npx expo start

# Run on iOS simulator (Mac only)
npx expo start --ios

# Run on Android emulator
npx expo start --android

# Run on physical device
# Scan QR code with Expo Go app
```

## Testing

```bash
# Run unit tests
npm test

# Run tests in watch mode
npm test -- --watch
```

## Building & Deployment

### Development Build
```bash
# Configure EAS
eas build:configure

# Build for iOS
eas build --platform ios --profile development

# Build for Android
eas build --platform android --profile development
```

### Production Build
```bash
# Build for iOS
eas build --platform ios --profile production

# Build for Android
eas build --platform android --profile production
```

### Submit to Stores
```bash
# Submit to App Store
eas submit --platform ios

# Submit to Google Play
eas submit --platform android
```

### OTA Updates
```bash
# Publish update to production
eas update --branch production --message "Bug fixes and improvements"
```

## Design Principles

- **Native Feel** - Use platform-specific patterns (iOS/Android)
- **Calm & Supportive** - Non-judgmental, encouraging tone
- **Minimal & Clean** - Focus on essential features
- **Consistent** - Predictable interactions and feedback
- **Accessible** - Support screen readers and accessibility features

## Key Differences from Web Version

1. **Navigation** - Bottom tabs instead of bottom nav bar
2. **Styling** - React Native StyleSheet instead of Tailwind CSS
3. **Components** - React Native Paper instead of shadcn/ui
4. **Storage** - AsyncStorage + SecureStore instead of localStorage
5. **Notifications** - Native push notifications
6. **Calendar** - Native calendar integration option

## License

Private - All rights reserved
