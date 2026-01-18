# Implementation Plan: Steady Partner Mobile

## Overview

This implementation plan breaks down the Steady Partner mobile app development into 7 phases, following the design document and requirements. Each task is designed to be executed incrementally, with testing integrated throughout. The plan follows the architecture specified in the design document using React Native, Expo, Supabase, React Query, and Zustand.

## Tasks

- [ ] 1. Phase 1: Project Setup and Foundation
  - Initialize Expo project with TypeScript
  - Install all dependencies from design document
  - Configure project structure with all folders
  - Set up Supabase client and environment configuration
  - Create theme configuration
  - Set up navigation structure skeleton
  - Configure testing framework (Jest + fast-check)
  - _Requirements: 11.1, 11.2_

- [x] 1.1 Initialize Expo project with TypeScript
  - Run `npx create-expo-app@latest steady-partner-mobile --template expo-template-blank-typescript`
  - Verify TypeScript configuration in tsconfig.json
  - Create .env and .env.example files
  - _Requirements: 11.1_

- [x] 1.2 Install core dependencies
  - Install React Native Paper: `npx expo install react-native-paper react-native-safe-area-context`
  - Install navigation: `npm install @react-navigation/native @react-navigation/stack @react-navigation/bottom-tabs`
  - Install Expo dependencies: `npx expo install react-native-screens react-native-safe-area-context`
  - Install state management: `npm install @tanstack/react-query zustand`
  - Install forms: `npm install react-hook-form zod @hookform/resolvers`
  - Install date libraries: `npm install date-fns react-native-calendars`
  - Install Supabase: `npm install @supabase/supabase-js`
  - Install native features: `npx expo install expo-secure-store expo-notifications expo-calendar expo-haptics @react-native-async-storage/async-storage`
  - _Requirements: 11.1_

- [x] 1.3 Install development dependencies
  - Install testing libraries: `npm install --save-dev jest @testing-library/react-native @testing-library/jest-native fast-check`
  - Install TypeScript types: `npm install --save-dev @types/jest`
  - Configure Jest in jest.config.js
  - _Requirements: 11.1_

- [x] 1.4 Create project folder structure
  - Create src/ directory with all subdirectories from design
  - Create navigation/, screens/, components/, hooks/, services/, store/, types/, utils/, constants/, theme/ folders
  - Create placeholder index files for each directory
  - _Requirements: 11.1_


- [ ] 1.5 Configure Supabase client
  - Create src/services/supabase.ts with Supabase client initialization
  - Use environment variables for URL and anon key
  - Export configured client
  - _Requirements: 9.5_

- [ ] 1.6 Create theme configuration
  - Create src/theme/theme.ts with color palette, spacing, border radius, and typography
  - Use exact colors from design: primary #00C9A7, error #EF4444, warning #F59E0B, special #EC4899
  - Configure React Native Paper theme integration
  - _Requirements: 11.1, 11.2_

- [ ] 1.7 Set up navigation structure skeleton
  - Create src/navigation/types.ts with all navigation type definitions
  - Create src/navigation/AppNavigator.tsx (root navigator)
  - Create src/navigation/AuthNavigator.tsx (auth stack)
  - Create src/navigation/MainNavigator.tsx (bottom tabs)
  - Implement basic navigation logic without screens
  - _Requirements: 8.1, 8.2, 8.3_

- [ ] 1.8 Configure app.json and eas.json
  - Update app.json with app name, bundle identifiers, and plugins
  - Create eas.json with build profiles (development, preview, production)
  - _Requirements: 11.1_

- [ ] 1.9 Create TypeScript type definitions
  - Create src/types/database.types.ts with DateNote, PartnerData, ActionFeedback interfaces
  - Create src/types/models.ts with Message and other app-specific types
  - Create src/types/navigation.types.ts with navigation param lists
  - _Requirements: 11.1_

- [ ] 1.10 Set up React Query provider
  - Create QueryClient configuration in App.tsx
  - Wrap app with QueryClientProvider
  - Configure default options (staleTime, cacheTime, retry)
  - _Requirements: 11.1_

- [ ] 2. Phase 2: Authentication and Session Management
  - Implement Supabase Auth integration
  - Create auth store with Zustand
  - Build AuthScreen UI
  - Implement secure token storage
  - Set up protected routes
  - Handle session persistence and refresh
  - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.6, 9.4_

- [ ] 2.1 Create auth store with Zustand
  - Create src/store/authStore.ts with user, session, and loading state
  - Implement setUser, setSession, setLoading actions
  - _Requirements: 1.1_

- [ ] 2.2 Create useAuth hook
  - Create src/hooks/useAuth.ts
  - Implement signIn, signUp, signOut methods wrapping Supabase Auth
  - Integrate with auth store
  - Handle session storage in expo-secure-store
  - _Requirements: 1.1, 1.2, 1.3, 1.6, 9.4_

- [ ]* 2.3 Write property test for authentication
  - **Property 1: Authentication Success with Valid Credentials**
  - **Property 3: Account Creation on Signup**
  - **Validates: Requirements 1.1, 1.3**

- [ ]* 2.4 Write property test for session management
  - **Property 2: Session Token Storage After Authentication**
  - **Property 5: Session Clearing on Logout**
  - **Validates: Requirements 1.2, 1.6**

- [ ] 2.5 Create AuthScreen UI
  - Create src/screens/auth/AuthScreen.tsx
  - Implement email and password input fields using React Native Paper
  - Add Sign In and Sign Up buttons
  - Implement form validation with react-hook-form and Zod
  - Display error messages
  - _Requirements: 1.1, 1.4, 12.1, 12.2_

- [ ]* 2.6 Write property test for auth error handling
  - **Property 4: Error Messages on Authentication Failure**
  - **Validates: Requirements 1.4**

- [ ] 2.7 Implement auth navigation logic in AppNavigator
  - Check auth state in AppNavigator
  - Navigate to AuthNavigator if not authenticated
  - Navigate to MainNavigator if authenticated and profile complete
  - Navigate to OnboardingNavigator if authenticated but profile incomplete
  - _Requirements: 8.1, 8.2_

- [ ]* 2.8 Write unit tests for AuthScreen
  - Test form validation
  - Test button interactions
  - Test error display

- [ ] 2.9 Checkpoint - Ensure authentication works
  - Test login flow manually
  - Test signup flow manually
  - Verify session persistence
  - Ensure all tests pass, ask the user if questions arise.


- [ ] 3. Phase 3: Core Screens and Daily Actions
  - Implement HomeScreen with daily actions
  - Create action feedback system
  - Implement weekly progress tracking
  - Build ChatScreen with streaming
  - Create reusable UI components
  - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5, 3.6, 4.1, 4.4, 4.5, 4.6_

- [ ] 3.1 Create daily actions constants
  - Create src/constants/dailyActions.ts with array of action strings
  - Create src/constants/relationshipTips.ts with tips array
  - Create src/constants/feedbackMessages.ts with messages for each rating
  - _Requirements: 3.1_

- [ ] 3.2 Create action feedback service
  - Create src/services/actionFeedback.service.ts
  - Implement getAll, create, getByDateRange methods
  - Use Supabase client for database operations
  - _Requirements: 3.4, 3.6_

- [ ] 3.3 Create useActionFeedback hook
  - Create src/hooks/useActionFeedback.ts
  - Use React Query for caching with query key ['actionFeedback', userId]
  - Implement submitFeedback mutation
  - Calculate weeklyCount from current week's feedback
  - _Requirements: 3.4, 3.6_

- [ ]* 3.4 Write property test for action feedback
  - **Property 8: Action Feedback Persistence**
  - **Property 10: Weekly Action Count Accuracy**
  - **Validates: Requirements 3.4, 3.6**

- [ ] 3.5 Create DailyActionCard component
  - Create src/components/features/DailyActionCard.tsx
  - Implement props interface from design
  - Add action text display, complete button, new action button
  - Add FeedbackButtons component integration
  - Display feedback message when provided
  - Apply card styling from theme
  - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5_

- [ ] 3.6 Create FeedbackButtons component
  - Create src/components/features/FeedbackButtons.tsx
  - Implement three buttons: Meh, Liked, Loved
  - Handle onFeedback callback with rating
  - Apply theme styling
  - _Requirements: 3.4, 3.5_

- [ ]* 3.7 Write property tests for daily actions
  - **Property 6: Daily Action Selection Validity**
  - **Property 7: Action Completion State Update**
  - **Property 9: Feedback Message Display**
  - **Validates: Requirements 3.1, 3.2, 3.3, 3.5**

- [ ] 3.8 Implement HomeScreen
  - Create src/screens/home/HomeScreen.tsx
  - Load random daily action on mount
  - Implement action completion state management
  - Integrate DailyActionCard component
  - Display weekly progress counter using useActionFeedback
  - Add relationship tip card
  - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5, 3.6_

- [ ]* 3.9 Write unit tests for HomeScreen
  - Test action loading
  - Test completion flow
  - Test feedback submission
  - Test weekly count display

- [ ] 3.10 Create chat service
  - Create src/services/chat.service.ts
  - Implement sendMessage method that calls Supabase Edge Function
  - Return ReadableStream for SSE
  - Handle streaming response parsing
  - _Requirements: 4.1_

- [ ] 3.11 Create ChatMessage component
  - Create src/components/features/ChatMessage.tsx
  - Implement role-based styling (user vs assistant)
  - Handle loading state for streaming
  - Apply theme styling with proper alignment
  - _Requirements: 4.6_

- [ ]* 3.12 Write property test for chat
  - **Property 11: Chat Message Format**
  - **Property 13: Chat Message Formatting**
  - **Validates: Requirements 4.1, 4.6**

- [ ] 3.13 Implement ChatScreen
  - Create src/screens/chat/ChatScreen.tsx
  - Maintain messages array in state
  - Implement handleSendMessage with streaming
  - Parse SSE stream and update assistant message incrementally
  - Handle errors with retry option
  - Display messages using ChatMessage component
  - _Requirements: 4.1, 4.4, 4.5, 4.6_

- [ ]* 3.14 Write property test for chat error handling
  - **Property 12: Chat Error Handling**
  - **Validates: Requirements 4.5**

- [ ]* 3.15 Write unit tests for ChatScreen
  - Test message sending
  - Test streaming updates
  - Test error handling

- [ ] 3.16 Create reusable UI components
  - Create src/components/ui/Button.tsx (wrapper for Paper Button)
  - Create src/components/ui/Card.tsx (styled card component)
  - Create src/components/ui/Input.tsx (wrapper for Paper TextInput)
  - Create src/components/ui/LoadingSpinner.tsx
  - Create src/components/layout/Screen.tsx (SafeAreaView wrapper)
  - _Requirements: 11.1, 11.2_

- [ ] 3.17 Checkpoint - Ensure core screens work
  - Test HomeScreen daily actions
  - Test action feedback flow
  - Test ChatScreen messaging
  - Ensure all tests pass, ask the user if questions arise.


- [ ] 4. Phase 4: Calendar, Reminders, and Date Notes
  - Implement RemindersScreen with calendar
  - Create date notes CRUD operations
  - Implement cycle tracking calculations
  - Build calendar marking logic
  - Create date note dialogs
  - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5, 5.7, 5.8, 5.9_

- [ ] 4.1 Create date notes service
  - Create src/services/dateNotes.service.ts
  - Implement getAll, getByDate, upsert, delete methods
  - Use Supabase client for database operations
  - _Requirements: 5.7, 5.8_

- [ ] 4.2 Create useDateNotes hook
  - Create src/hooks/useDateNotes.ts
  - Use React Query with query key ['dateNotes', userId]
  - Implement upsertNote and deleteNote mutations
  - Invalidate query on mutation success
  - _Requirements: 5.7, 5.8_

- [ ]* 4.3 Write property tests for date notes
  - **Property 18: Date Note Persistence**
  - **Property 19: Date Note Deletion**
  - **Validates: Requirements 5.7, 5.8**

- [ ] 4.4 Create date utility functions
  - Create src/utils/date.ts
  - Implement calculateCycleDays function (period and PMS dates)
  - Use date-fns for date manipulation
  - Handle cycle data with enabled flag, last_start, cycle_length, duration
  - _Requirements: 5.2, 5.3_

- [ ]* 4.5 Write property tests for cycle calculations
  - **Property 14: Period Day Calculation**
  - **Property 15: PMS Day Calculation**
  - **Validates: Requirements 5.2, 5.3**

- [ ] 4.6 Create partner data service
  - Create src/services/partnerData.service.ts
  - Implement get, upsert, delete methods
  - Use Supabase client for database operations
  - _Requirements: 6.1, 6.3_

- [ ] 4.7 Create usePartnerData hook
  - Create src/hooks/usePartnerData.ts
  - Use React Query with query key ['partnerData', userId]
  - Implement updatePartnerData mutation
  - Invalidate query on mutation success
  - _Requirements: 6.1, 6.3_

- [ ]* 4.8 Write property tests for partner data
  - **Property 20: Partner Data Loading**
  - **Property 22: Partner Data Update Persistence**
  - **Validates: Requirements 6.1, 6.3**

- [ ] 4.9 Create CalendarLegend component
  - Create src/components/features/CalendarLegend.tsx
  - Display legend for period days, PMS days, important dates, notes
  - Use theme colors for indicators
  - _Requirements: 5.9_

- [ ] 4.10 Implement calendar marking logic
  - Create buildMarkedDates utility function in src/utils/date.ts
  - Combine period days, PMS days, important dates, and note dates
  - Return MarkedDates object for react-native-calendars
  - Use theme colors for different markers
  - _Requirements: 5.2, 5.3, 5.4, 5.5_

- [ ]* 4.11 Write property tests for calendar marking
  - **Property 16: Important Date Highlighting**
  - **Property 17: Note Indicator Display**
  - **Validates: Requirements 5.4, 5.5**

- [ ] 4.12 Implement RemindersScreen
  - Create src/screens/reminders/RemindersScreen.tsx
  - Integrate react-native-calendars Calendar component
  - Load partner data and date notes using hooks
  - Calculate cycle days using calculateCycleDays
  - Build marked dates using buildMarkedDates
  - Handle date press to show dialogs
  - Display CalendarLegend component
  - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5, 5.9_

- [ ] 4.13 Implement date note dialogs
  - Create note view/edit dialog in RemindersScreen
  - Handle note creation with upsertNote
  - Handle note editing with upsertNote
  - Handle note deletion with deleteNote
  - Show special date information (period, PMS, important dates)
  - _Requirements: 5.7, 5.8_

- [ ]* 4.14 Write unit tests for RemindersScreen
  - Test calendar rendering
  - Test date selection
  - Test note CRUD operations
  - Test cycle calculations

- [ ] 4.15 Checkpoint - Ensure calendar and notes work
  - Test calendar display with cycle tracking
  - Test date note creation, editing, deletion
  - Test important date highlighting
  - Ensure all tests pass, ask the user if questions arise.


- [ ] 5. Phase 5: Onboarding and Settings
  - Build onboarding flow screens
  - Implement partner data collection
  - Create SettingsScreen
  - Implement partner info editing
  - Handle preferences management
  - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7, 6.2, 6.4, 6.5, 7.1, 7.2, 7.3_

- [ ] 5.1 Create validation schemas
  - Create src/utils/validation.ts
  - Define Zod schemas for partner info (name, email, dates)
  - Define schema for cycle data
  - Export schemas for use in forms
  - _Requirements: 12.1, 12.2, 12.3, 12.4_

- [ ]* 5.2 Write property tests for validation
  - **Property 21: Partner Data Validation**
  - **Property 31: Form Validation Error Display**
  - **Property 32: Email Format Validation**
  - **Property 33: Date Format Validation**
  - **Validates: Requirements 6.2, 12.1, 12.2, 12.3, 12.4**

- [ ] 5.3 Create WelcomeScreen
  - Create src/screens/onboarding/WelcomeScreen.tsx
  - Display welcome message and app introduction
  - Add "Get Started" button to navigate to PartnerInfoScreen
  - _Requirements: 2.2_

- [ ] 5.4 Create PartnerInfoScreen (onboarding version)
  - Create src/screens/onboarding/PartnerInfoScreen.tsx
  - Implement form with react-hook-form
  - Add fields: name, pronouns, anniversary, birthday, first_met
  - Use Zod validation schema
  - Save to partner_data on submit
  - Navigate to CycleAwarenessScreen
  - _Requirements: 2.3, 6.2, 6.3_

- [ ]* 5.5 Write unit tests for PartnerInfoScreen
  - Test form validation
  - Test data submission
  - Test navigation

- [ ] 5.6 Create CycleAwarenessScreen
  - Create src/screens/onboarding/CycleAwarenessScreen.tsx
  - Add toggle for enabling cycle tracking
  - Show cycle configuration fields when enabled (last_start, cycle_length, duration)
  - Use Zod validation for cycle data
  - Save to partner_data on submit
  - Navigate to NotificationsScreen
  - _Requirements: 2.4, 6.4, 6.5_

- [ ]* 5.7 Write property tests for cycle tracking
  - **Property 23: Cycle Tracking Toggle Persistence**
  - **Property 24: Cycle Tracking Required Fields**
  - **Validates: Requirements 6.4, 6.5**

- [ ] 5.8 Create NotificationsScreen
  - Create src/screens/onboarding/NotificationsScreen.tsx
  - Request notification permissions using expo-notifications
  - Explain notification benefits
  - Add "Continue" button to navigate to CompleteScreen
  - _Requirements: 2.5_

- [ ] 5.9 Create CompleteScreen
  - Create src/screens/onboarding/CompleteScreen.tsx
  - Display completion message
  - Add "Get Started" button to navigate to MainNavigator
  - _Requirements: 2.6_

- [ ] 5.10 Update AppNavigator with onboarding logic
  - Check if partner data exists and has name
  - Navigate to OnboardingStack if profile incomplete
  - Navigate to MainNavigator if profile complete
  - _Requirements: 2.1, 8.2_

- [ ] 5.11 Create SettingsScreen
  - Create src/screens/settings/SettingsScreen.tsx
  - Display partner info section with navigation to edit screen
  - Add cycle tracking toggle
  - Add notification preferences section
  - Add sign out button
  - _Requirements: 7.1, 7.2, 7.3_

- [ ] 5.12 Create PartnerInfoScreen (settings version)
  - Create src/screens/settings/PartnerInfoScreen.tsx
  - Reuse form logic from onboarding version
  - Load existing partner data
  - Allow editing all fields
  - Save updates to partner_data
  - _Requirements: 6.1, 6.2, 6.3_

- [ ]* 5.13 Write unit tests for SettingsScreen
  - Test navigation to partner info
  - Test sign out functionality
  - Test preference updates

- [ ] 5.14 Checkpoint - Ensure onboarding and settings work
  - Test complete onboarding flow
  - Test settings navigation
  - Test partner info editing
  - Ensure all tests pass, ask the user if questions arise.


- [ ] 6. Phase 6: Polish, Error Handling, and Testing
  - Implement comprehensive error handling
  - Add loading states throughout
  - Implement offline behavior
  - Add UI polish and animations
  - Complete property-based tests
  - Perform manual testing
  - _Requirements: 9.6, 10.1, 10.2, 10.4, 11.3, 11.4, 11.5_

- [ ] 6.1 Implement error handling in services
  - Add try-catch blocks in all service methods
  - Return descriptive error messages
  - Log errors for debugging
  - Handle network errors specifically
  - _Requirements: 10.4_

- [ ] 6.2 Implement error handling in hooks
  - Use React Query's onError callbacks
  - Display user-friendly error messages
  - Provide retry options
  - Handle offline scenarios
  - _Requirements: 10.1, 10.2, 10.4_

- [ ]* 6.3 Write property tests for error handling
  - **Property 27: Input Validation Before API Calls**
  - **Property 29: Offline Write Error Handling**
  - **Property 30: Network Error Messages**
  - **Validates: Requirements 9.6, 10.2, 10.4**

- [ ] 6.4 Add loading states to all screens
  - Implement LoadingSpinner component usage
  - Show loading during data fetching
  - Show loading during mutations
  - Disable buttons during loading
  - _Requirements: 11.5_

- [ ] 6.5 Implement offline behavior
  - Configure React Query to use cached data when offline
  - Display offline indicator in UI
  - Show appropriate error messages for write operations when offline
  - Test offline scenarios
  - _Requirements: 10.1, 10.2_

- [ ]* 6.6 Write property test for offline cache
  - **Property 28: Offline Cache Display**
  - **Validates: Requirements 10.1**

- [ ] 6.7 Add haptic feedback
  - Integrate expo-haptics for button presses
  - Add haptic feedback for important actions (complete action, send message)
  - Use appropriate haptic patterns
  - _Requirements: 11.4_

- [ ] 6.8 Implement SafeAreaView for all screens
  - Ensure all screens use Screen layout component
  - Handle device notches and status bars
  - Test on various device sizes
  - _Requirements: 11.3_

- [ ] 6.9 Add animations and transitions
  - Implement smooth screen transitions
  - Add subtle animations for UI interactions
  - Use React Native Animated API or Reanimated
  - Ensure 60fps performance
  - _Requirements: 11.5_

- [ ] 6.10 Implement RLS data isolation verification
  - Test that queries only return user's own data
  - Verify RLS policies are enforced
  - Test with multiple user accounts
  - _Requirements: 9.2_

- [ ]* 6.11 Write property test for RLS
  - **Property 25: RLS Data Isolation**
  - **Property 26: Secure Token Storage**
  - **Validates: Requirements 9.2, 9.4**

- [ ] 6.12 Complete all remaining property tests
  - Review all 33 properties from design document
  - Ensure each property has a corresponding test
  - Run all property tests with 100+ iterations
  - Fix any failing tests

- [ ] 6.13 Perform manual testing on iOS
  - Test authentication flow
  - Test onboarding flow
  - Test all main screens
  - Test offline behavior
  - Test error scenarios
  - Test on multiple iOS devices/simulators

- [ ] 6.14 Perform manual testing on Android
  - Test authentication flow
  - Test onboarding flow
  - Test all main screens
  - Test offline behavior
  - Test error scenarios
  - Test on multiple Android devices/emulators

- [ ] 6.15 Checkpoint - Ensure app is polished and tested
  - All property tests passing
  - All unit tests passing
  - Manual testing complete on both platforms
  - Error handling working correctly
  - Offline behavior working correctly
  - Ensure all tests pass, ask the user if questions arise.


- [ ] 7. Phase 7: Deployment Preparation
  - Create app store assets
  - Configure production builds
  - Set up EAS builds
  - Prepare app store listings
  - Submit for review
  - _Requirements: 11.1_

- [ ] 7.1 Create app icon and splash screen
  - Design app icon (1024x1024)
  - Create icon.png in assets/images/
  - Create splash.png in assets/images/
  - Create adaptive-icon.png for Android
  - Update app.json with asset paths
  - _Requirements: 11.1_

- [ ] 7.2 Configure production environment
  - Create production .env file with production Supabase credentials
  - Update app.json with production bundle identifiers
  - Verify all environment variables are set
  - _Requirements: 11.1_

- [ ] 7.3 Set up EAS CLI and account
  - Install EAS CLI: `npm install -g eas-cli`
  - Login to Expo account: `eas login`
  - Configure project: `eas build:configure`
  - _Requirements: 11.1_

- [ ] 7.4 Create development builds
  - Build iOS development: `eas build --platform ios --profile development`
  - Build Android development: `eas build --platform android --profile development`
  - Test development builds on physical devices
  - _Requirements: 11.1_

- [ ] 7.5 Create production builds
  - Build iOS production: `eas build --platform ios --profile production`
  - Build Android production: `eas build --platform android --profile production`
  - Download and test production builds
  - _Requirements: 11.1_

- [ ] 7.6 Prepare App Store listing (iOS)
  - Create App Store Connect account
  - Prepare app description and keywords
  - Create screenshots for various device sizes
  - Prepare privacy policy
  - Set up app pricing and availability
  - _Requirements: 11.1_

- [ ] 7.7 Prepare Google Play listing (Android)
  - Create Google Play Console account
  - Prepare app description and keywords
  - Create screenshots for various device sizes
  - Prepare privacy policy
  - Set up app pricing and availability
  - _Requirements: 11.1_

- [ ] 7.8 Submit to App Store
  - Upload build to App Store Connect
  - Complete app information
  - Submit for review: `eas submit --platform ios`
  - Monitor review status
  - _Requirements: 11.1_

- [ ] 7.9 Submit to Google Play
  - Upload build to Google Play Console
  - Complete app information
  - Submit for review: `eas submit --platform android`
  - Monitor review status
  - _Requirements: 11.1_

- [ ] 7.10 Set up OTA updates
  - Configure EAS Update
  - Test OTA update flow
  - Document update process for future releases
  - _Requirements: 11.1_

- [ ] 7.11 Final checkpoint - Deployment complete
  - Apps submitted to both stores
  - OTA updates configured
  - Documentation complete
  - Monitor for any issues post-launch

## Notes

- Tasks marked with `*` are optional and can be skipped for faster MVP
- Each task references specific requirements for traceability
- Checkpoints ensure incremental validation at the end of each phase
- Property tests validate universal correctness properties with 100+ iterations
- Unit tests validate specific examples and edge cases
- The implementation follows the 7-phase structure from the original spec
- All tasks build incrementally on previous work
- Testing is integrated throughout, not saved for the end
