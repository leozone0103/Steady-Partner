# Requirements Document

## Introduction

Steady Partner Mobile is a React Native mobile application designed to help partners support their significant others through relationship management, cycle tracking, and AI-powered guidance. The app provides daily actionable suggestions, calendar-based reminders, and an intelligent chat interface to strengthen relationships through awareness and thoughtful actions.

## Glossary

- **System**: The Steady Partner Mobile application
- **User**: The person using the app (the partner providing support)
- **Partner**: The user's significant other whose information is tracked
- **Daily_Action**: A suggested relationship-building activity presented to the user
- **Action_Feedback**: User's rating and response to a completed daily action
- **Date_Note**: A text note associated with a specific calendar date
- **Cycle_Data**: Menstrual cycle tracking information including start date, length, and duration
- **Chat_Interface**: AI-powered conversational interface using GPT-4
- **Supabase**: Backend service providing authentication, database, and edge functions
- **RLS**: Row Level Security - database security ensuring users only access their own data

## Requirements

### Requirement 1: User Authentication

**User Story:** As a user, I want to securely sign up and log in to the app, so that my personal data is protected and accessible only to me.

#### Acceptance Criteria

1. WHEN a user provides valid email and password credentials, THE System SHALL authenticate the user using Supabase Auth
2. WHEN authentication succeeds, THE System SHALL store the session token securely using expo-secure-store
3. WHEN a user signs up with new credentials, THE System SHALL create a new user account in Supabase
4. IF authentication fails, THEN THE System SHALL display a descriptive error message to the user
5. WHEN a user's session expires, THE System SHALL automatically refresh the session token
6. WHEN a user logs out, THE System SHALL clear the stored session token and navigate to the authentication screen

### Requirement 2: Onboarding Flow

**User Story:** As a new user, I want to complete an onboarding process, so that I can set up my partner's information and preferences.

#### Acceptance Criteria

1. WHEN a new user completes authentication, THE System SHALL navigate to the onboarding welcome screen
2. WHEN a user completes the welcome screen, THE System SHALL navigate to the partner information collection screen
3. WHEN a user enters partner information, THE System SHALL validate and store name, pronouns, anniversary, birthday, and first met date
4. WHEN a user completes partner information, THE System SHALL navigate to the cycle awareness configuration screen
5. WHEN a user enables cycle tracking, THE System SHALL collect and store cycle start date, cycle length, and duration
6. WHEN a user completes cycle configuration, THE System SHALL navigate to the notifications permission screen
7. WHEN a user completes all onboarding steps, THE System SHALL mark the profile as complete and navigate to the home screen

### Requirement 3: Daily Actions

**User Story:** As a user, I want to receive daily relationship-building action suggestions, so that I can actively strengthen my relationship.

#### Acceptance Criteria

1. WHEN a user opens the home screen, THE System SHALL display a randomly selected daily action from the predefined action list
2. WHEN a user marks an action as complete, THE System SHALL update the UI to show completion state
3. WHEN a user requests a new action, THE System SHALL display a different randomly selected action
4. WHEN a user provides feedback on an action, THE System SHALL save the rating (meh, liked, loved) and optional message to the action_feedback table
5. WHEN feedback is submitted, THE System SHALL display a contextual feedback message based on the rating
6. WHEN a user views the home screen, THE System SHALL display the count of actions completed in the current week

### Requirement 4: AI Chat Interface

**User Story:** As a user, I want to chat with an AI assistant about relationship topics, so that I can get personalized advice and guidance.

#### Acceptance Criteria

1. WHEN a user sends a message, THE System SHALL call the Supabase chat edge function with the conversation history
2. WHEN the edge function responds, THE System SHALL stream the response using Server-Sent Events
3. WHILE streaming is in progress, THE System SHALL incrementally update the assistant's message in the UI
4. WHEN streaming completes, THE System SHALL display the full assistant message
5. IF the chat request fails, THEN THE System SHALL display an error message and allow retry
6. WHEN a user views the chat screen, THE System SHALL display all messages in the current conversation with proper formatting

### Requirement 5: Calendar and Date Notes

**User Story:** As a user, I want to view a calendar with cycle tracking and add notes to specific dates, so that I can track important events and patterns.

#### Acceptance Criteria

1. WHEN a user opens the reminders screen, THE System SHALL display a calendar component with the current month
2. WHEN cycle tracking is enabled, THE System SHALL calculate and highlight period days based on cycle data
3. WHEN cycle tracking is enabled, THE System SHALL calculate and highlight PMS days (typically 5-7 days before period)
4. WHEN important dates exist (anniversary, birthday, first met), THE System SHALL highlight those dates on the calendar
5. WHEN a date has an associated note, THE System SHALL display a visual indicator on that date
6. WHEN a user taps a date, THE System SHALL display a dialog showing any special information (period, PMS, important date) or note
7. WHEN a user creates or edits a note for a date, THE System SHALL save it to the date_notes table with the user_id and date
8. WHEN a user deletes a note, THE System SHALL remove it from the date_notes table
9. WHEN a user views the reminders screen, THE System SHALL display a legend explaining the calendar highlighting

### Requirement 6: Partner Data Management

**User Story:** As a user, I want to view and edit my partner's information, so that I can keep their details up to date.

#### Acceptance Criteria

1. WHEN a user navigates to partner info from settings, THE System SHALL load and display the current partner data
2. WHEN a user updates partner information fields, THE System SHALL validate the input data
3. WHEN a user saves partner information, THE System SHALL update the partner_data table with the new values
4. WHEN a user enables or disables cycle tracking, THE System SHALL update the cycle configuration in partner_data
5. WHEN cycle tracking is enabled, THE System SHALL require cycle start date, cycle length, and duration
6. IF partner data update fails, THEN THE System SHALL display an error message and retain the user's input

### Requirement 7: Settings and Preferences

**User Story:** As a user, I want to manage app settings and preferences, so that I can customize my experience.

#### Acceptance Criteria

1. WHEN a user opens the settings screen, THE System SHALL display all available settings options
2. WHEN a user navigates to partner info, THE System SHALL open the partner information editing screen
3. WHEN a user toggles cycle tracking, THE System SHALL update the preference in partner_data
4. WHEN a user signs out, THE System SHALL clear the authentication session and navigate to the auth screen

### Requirement 8: Navigation Structure

**User Story:** As a user, I want intuitive navigation between app sections, so that I can easily access different features.

#### Acceptance Criteria

1. WHEN a user is not authenticated, THE System SHALL display the authentication navigator
2. WHEN a user is authenticated but has not completed onboarding, THE System SHALL display the onboarding stack
3. WHEN a user is authenticated and has completed onboarding, THE System SHALL display the main bottom tab navigator
4. THE System SHALL provide bottom tabs for Home, Chat, Reminders, and Settings
5. WHEN a user taps a bottom tab, THE System SHALL navigate to the corresponding screen
6. WHEN a user navigates within the settings stack, THE System SHALL maintain the navigation history for back navigation

### Requirement 9: Data Persistence and Security

**User Story:** As a user, I want my data to be securely stored and accessible only to me, so that my privacy is protected.

#### Acceptance Criteria

1. THE System SHALL store all user data in Supabase with Row Level Security enabled
2. THE System SHALL enforce RLS policies ensuring users can only access their own data where user_id matches auth.uid()
3. WHEN a user's account is deleted, THE System SHALL cascade delete all associated data (date_notes, partner_data, action_feedback)
4. THE System SHALL store authentication tokens in expo-secure-store for secure local storage
5. THE System SHALL use the Supabase anon key for API authentication
6. THE System SHALL validate all user input before sending to the backend

### Requirement 10: Offline Behavior

**User Story:** As a user, I want the app to handle offline scenarios gracefully, so that I can still view cached data when connectivity is unavailable.

#### Acceptance Criteria

1. WHEN the device is offline, THE System SHALL display cached data from React Query
2. WHEN the device is offline and a user attempts a write operation, THE System SHALL display an error message indicating no connectivity
3. WHEN the device reconnects, THE System SHALL automatically refetch data to ensure freshness
4. WHEN network errors occur, THE System SHALL display user-friendly error messages

### Requirement 11: UI Components and Styling

**User Story:** As a user, I want a consistent and visually appealing interface, so that the app is pleasant to use.

#### Acceptance Criteria

1. THE System SHALL use React Native Paper components for Material Design consistency
2. THE System SHALL apply the defined theme with primary color #00C9A7 (teal/mint green)
3. THE System SHALL use SafeAreaView for all screens to handle device notches and status bars
4. THE System SHALL provide haptic feedback for important user interactions
5. THE System SHALL display loading indicators during asynchronous operations
6. THE System SHALL use consistent spacing, border radius, and typography throughout the app

### Requirement 12: Form Validation

**User Story:** As a user, I want clear validation feedback on forms, so that I know when I've entered invalid data.

#### Acceptance Criteria

1. WHEN a user submits a form with invalid data, THE System SHALL display field-specific error messages
2. THE System SHALL use Zod schemas for validation rules
3. THE System SHALL validate email format for authentication
4. THE System SHALL validate date formats for partner information and cycle data
5. THE System SHALL prevent form submission when validation fails
