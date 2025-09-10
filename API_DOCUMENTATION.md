# Converso API Documentation

## Table of Contents
1. [Overview](#overview)
2. [API Endpoints](#api-endpoints)
3. [Server Actions](#server-actions)
4. [React Components](#react-components)
5. [Utility Functions](#utility-functions)
6. [Type Definitions](#type-definitions)
7. [Constants](#constants)
8. [Usage Examples](#usage-examples)

## Overview

Converso is a modern SaaS platform for interactive, AI-powered learning. This documentation covers all public APIs, functions, and components available in the application.

### Tech Stack
- **Framework**: Next.js 15 (App Router)
- **Authentication**: Clerk
- **Database**: Supabase
- **AI Voice**: Vapi AI
- **UI**: Tailwind CSS, Radix UI
- **Forms**: React Hook Form with Zod validation

---

## API Endpoints

### GET /api/sentry-example-api

A test endpoint for Sentry error monitoring.

**Description**: Throws a `SentryExampleAPIError` to test error monitoring functionality.

**Response**:
- **Status**: Always throws error
- **Error**: `SentryExampleAPIError` with message "This error is raised on the backend called by the example page."

**Usage**:
```typescript
// This endpoint is for testing purposes only
fetch('/api/sentry-example-api')
  .catch(error => {
    console.error('Expected error for Sentry testing:', error);
  });
```

---

## Server Actions

### createCompanion(formData: CreateCompanion)

Creates a new AI companion for learning sessions.

**Parameters**:
- `formData` (CreateCompanion): Object containing companion configuration

**Returns**: 
- `Promise<Companion>`: The created companion object

**Throws**:
- `Error`: If creation fails or user is not authenticated

**Example**:
```typescript
const companion = await createCompanion({
  name: "Math Tutor Pro",
  subject: "maths",
  topic: "Calculus and Derivatives",
  voice: "female",
  style: "formal",
  duration: 30
});
```

### getAllCompanions(options: GetAllCompanions)

Retrieves a paginated list of companions with optional filtering.

**Parameters**:
- `options.limit` (number, optional): Number of companions to return (default: 10)
- `options.page` (number, optional): Page number for pagination (default: 1)
- `options.subject` (string | string[], optional): Filter by subject(s)
- `options.topic` (string | string[], optional): Filter by topic or name

**Returns**: 
- `Promise<Companion[]>`: Array of companion objects

**Example**:
```typescript
// Get all companions
const companions = await getAllCompanions({});

// Get companions with filters
const mathCompanions = await getAllCompanions({
  subject: "maths",
  limit: 5,
  page: 1
});

// Search by topic
const calculus = await getAllCompanions({
  topic: "calculus"
});
```

### getCompanion(id: string)

Retrieves a specific companion by ID.

**Parameters**:
- `id` (string): The companion's unique identifier

**Returns**: 
- `Promise<Companion | undefined>`: The companion object or undefined if not found

**Example**:
```typescript
const companion = await getCompanion("companion-123");
if (companion) {
  console.log(`Found companion: ${companion.name}`);
}
```

### addToSessionHistory(companionId: string)

Adds a companion session to the user's history.

**Parameters**:
- `companionId` (string): The ID of the companion used in the session

**Returns**: 
- `Promise<any>`: Session history record

**Throws**:
- `Error`: If user is not authenticated or operation fails

**Example**:
```typescript
// Called automatically when a session ends
await addToSessionHistory("companion-123");
```

### getRecentSessions(limit?: number)

Retrieves recent learning sessions across all users.

**Parameters**:
- `limit` (number, optional): Maximum number of sessions to return (default: 10)

**Returns**: 
- `Promise<Companion[]>`: Array of companions from recent sessions

**Example**:
```typescript
const recentSessions = await getRecentSessions(5);
```

### getUserSessions(userId: string, limit?: number)

Retrieves learning sessions for a specific user.

**Parameters**:
- `userId` (string): The user's unique identifier
- `limit` (number, optional): Maximum number of sessions to return (default: 10)

**Returns**: 
- `Promise<Companion[]>`: Array of companions from user's sessions

**Example**:
```typescript
const userSessions = await getUserSessions("user_123", 10);
```

### getUserCompanions(userId: string)

Retrieves all companions created by a specific user.

**Parameters**:
- `userId` (string): The user's unique identifier

**Returns**: 
- `Promise<Companion[]>`: Array of companions created by the user

**Example**:
```typescript
const myCompanions = await getUserCompanions("user_123");
```

### newCompanionPermissions()

Checks if the current user can create new companions based on their subscription plan.

**Returns**: 
- `Promise<boolean>`: True if user can create companions, false otherwise

**Plans**:
- **Pro**: Unlimited companions
- **Feature "10_companion_limit"**: Up to 10 companions
- **Feature "3_companion_limit"**: Up to 3 companions
- **Default**: No companions allowed

**Example**:
```typescript
const canCreate = await newCompanionPermissions();
if (canCreate) {
  // Show create companion form
} else {
  // Show upgrade prompt
}
```

---

## React Components

### CompanionCard

A card component displaying companion information with launch functionality.

**Props**:
```typescript
interface CompanionCardProps {
  id: string;           // Unique companion identifier
  name: string;         // Display name of the companion
  topic: string;        // Learning topic
  subject: string;      // Subject category
  duration: number;     // Session duration in minutes
  color: string;        // Background color for the card
}
```

**Features**:
- Subject badge with dynamic coloring
- Bookmark functionality (UI only)
- Duration display with clock icon
- Launch lesson button linking to companion page

**Example**:
```tsx
<CompanionCard
  id="companion-123"
  name="Math Wizard"
  topic="Algebra Basics"
  subject="maths"
  duration={30}
  color="#FFDA6E"
/>
```

### CompanionForm

A form component for creating new AI companions with validation.

**Features**:
- Form validation using Zod schema
- Subject selection from predefined list
- Voice and style selection (Male/Female, Formal/Casual)
- Duration input with number validation
- Automatic redirect after successful creation

**Form Fields**:
- **name**: Companion display name (required)
- **subject**: Learning subject (required, from dropdown)
- **topic**: Detailed topic description (required, textarea)
- **voice**: Voice gender (required, Male/Female)
- **style**: Teaching style (required, Formal/Casual)
- **duration**: Session length in minutes (required, number)

**Example**:
```tsx
import CompanionForm from '@/components/CompanionForm';

export default function CreateCompanionPage() {
  return (
    <div className="max-w-md mx-auto">
      <h1>Create New Companion</h1>
      <CompanionForm />
    </div>
  );
}
```

### CompanionList

A table component displaying multiple companions in a structured layout.

**Props**:
```typescript
interface CompanionsListProps {
  title: string;        // Section title
  companions: Companion[]; // Array of companion objects
  classNames?: string;  // Additional CSS classes
}
```

**Features**:
- Responsive table layout
- Subject icons with dynamic colors
- Clickable rows linking to companion pages
- Duration display with formatting
- Mobile-optimized design

**Example**:
```tsx
<CompanionList
  title="Popular Companions"
  companions={companionsList}
  classNames="mt-8"
/>
```

### CompanionComponent

The main interactive component for AI-powered learning sessions.

**Props**:
```typescript
interface CompanionComponentProps {
  companionId: string;  // Companion identifier
  subject: string;      // Learning subject
  topic: string;        // Session topic
  name: string;         // Companion name
  userName: string;     // Current user's name
  userImage: string;    // User's profile image
  voice: string;        // Voice configuration
  style: string;        // Teaching style
}
```

**Features**:
- Real-time voice interaction using Vapi AI
- Visual feedback with Lottie animations
- Microphone controls with mute/unmute
- Live transcript display
- Session state management
- Automatic session history tracking

**Call States**:
- `INACTIVE`: Ready to start
- `CONNECTING`: Establishing connection
- `ACTIVE`: Session in progress
- `FINISHED`: Session completed

**Example**:
```tsx
<CompanionComponent
  companionId="comp-123"
  subject="maths"
  topic="Calculus"
  name="Math Tutor"
  userName="John Doe"
  userImage="/user-avatar.jpg"
  voice="female"
  style="formal"
/>
```

### Navbar

The main navigation component with authentication integration.

**Features**:
- Logo and home link
- Navigation items (NavItems component)
- Clerk authentication integration
- Sign-in button for unauthenticated users
- User button for authenticated users

**Example**:
```tsx
import Navbar from '@/components/Navbar';

export default function Layout({ children }) {
  return (
    <div>
      <Navbar />
      <main>{children}</main>
    </div>
  );
}
```

### SearchInput

A debounced search input component with URL parameter management.

**Features**:
- 500ms debounce delay
- Automatic URL parameter updates
- Search icon integration
- Responsive design
- Clears parameters when empty

**URL Parameters**:
- Adds `topic` parameter when searching
- Removes `topic` parameter when cleared

**Example**:
```tsx
<SearchInput />
```

### UI Components

#### Button

A versatile button component with multiple variants and sizes.

**Variants**:
- `default`: Primary button style
- `destructive`: Red button for dangerous actions
- `outline`: Bordered button
- `secondary`: Secondary styling
- `ghost`: Transparent button
- `link`: Link-styled button

**Sizes**:
- `default`: Standard size (h-9)
- `sm`: Small size (h-8)
- `lg`: Large size (h-10)
- `icon`: Icon-only button (size-9)

**Example**:
```tsx
<Button variant="default" size="lg">
  Create Companion
</Button>

<Button variant="outline" size="sm">
  Cancel
</Button>

<Button variant="destructive">
  Delete
</Button>
```

---

## Utility Functions

### cn(...inputs: ClassValue[])

Utility function for combining and merging CSS classes using clsx and tailwind-merge.

**Parameters**:
- `...inputs`: Variable number of class values (strings, objects, arrays)

**Returns**: 
- `string`: Merged and deduplicated CSS classes

**Example**:
```typescript
const className = cn(
  "base-class",
  isActive && "active-class",
  {
    "conditional-class": someCondition,
    "another-class": anotherCondition
  }
);
```

### getSubjectColor(subject: string)

Returns the theme color for a given subject.

**Parameters**:
- `subject` (string): The subject name

**Returns**: 
- `string`: Hex color code for the subject

**Available Subjects & Colors**:
- `science`: #E5D0FF (light purple)
- `maths`: #FFDA6E (yellow)
- `language`: #BDE7FF (light blue)
- `coding`: #FFC8E4 (pink)
- `history`: #FFECC8 (light orange)
- `economics`: #C8FFDF (light green)

**Example**:
```typescript
const color = getSubjectColor("maths"); // Returns "#FFDA6E"
```

### configureAssistant(voice: string, style: string)

Configures a Vapi AI assistant with specified voice and style parameters.

**Parameters**:
- `voice` (string): Voice gender ("male" | "female")
- `style` (string): Teaching style ("formal" | "casual")

**Returns**: 
- `CreateAssistantDTO`: Configured assistant object for Vapi

**Voice Mapping**:
- **Male Casual**: "2BJW5coyhAzSr8STdHbE"
- **Male Formal**: "c6SfcYrb2t09NHXiT80T"
- **Female Casual**: "ZIlrSGI4jZqobxRKprJz"
- **Female Formal**: "sarah"

**Configuration**:
- **Transcriber**: Deepgram Nova-3 (English)
- **Voice Provider**: ElevenLabs
- **Model**: OpenAI GPT-4
- **System Prompt**: Tutor guidelines with topic and style variables

**Example**:
```typescript
const assistant = configureAssistant("female", "formal");
// Creates assistant with formal female voice and appropriate system prompt
```

### createSupabaseClient()

Creates and configures a Supabase client with Clerk authentication integration.

**Returns**: 
- `SupabaseClient`: Configured Supabase client instance

**Features**:
- Automatic Clerk token integration
- Environment variable configuration
- Row Level Security (RLS) support

**Example**:
```typescript
const supabase = createSupabaseClient();
const { data, error } = await supabase
  .from('companions')
  .select('*');
```

---

## Type Definitions

### Core Types

```typescript
enum Subject {
  maths = "maths",
  language = "language",
  science = "science",
  history = "history",
  coding = "coding",
  geography = "geography",
  economics = "economics",
  finance = "finance",
  business = "business",
}

interface Companion {
  $id: string;
  name: string;
  subject: Subject;
  topic: string;
  duration: number;
  bookmarked: boolean;
}

interface CreateCompanion {
  name: string;
  subject: string;
  topic: string;
  voice: string;
  style: string;
  duration: number;
}

interface GetAllCompanions {
  limit?: number;
  page?: number;
  subject?: string | string[];
  topic?: string | string[];
}
```

### Vapi Types

```typescript
enum MessageTypeEnum {
  TRANSCRIPT = "transcript",
  FUNCTION_CALL = "function-call",
  FUNCTION_CALL_RESULT = "function-call-result",
  ADD_MESSAGE = "add-message",
}

enum MessageRoleEnum {
  USER = "user",
  SYSTEM = "system",
  ASSISTANT = "assistant",
}

enum TranscriptMessageTypeEnum {
  PARTIAL = "partial",
  FINAL = "final",
}

interface TranscriptMessage {
  type: MessageTypeEnum.TRANSCRIPT;
  role: MessageRoleEnum;
  transcriptType: TranscriptMessageTypeEnum;
  transcript: string;
}

type Message = TranscriptMessage | FunctionCallMessage | FunctionCallResultMessage;
```

### Component Props

```typescript
interface CompanionComponentProps {
  companionId: string;
  subject: string;
  topic: string;
  name: string;
  userName: string;
  userImage: string;
  voice: string;
  style: string;
}

interface Avatar {
  userName: string;
  width: number;
  height: number;
  className?: string;
}

interface SavedMessage {
  role: "user" | "system" | "assistant";
  content: string;
}
```

---

## Constants

### subjects
Array of available learning subjects:
```typescript
["maths", "language", "science", "history", "coding", "economics"]
```

### subjectsColors
Color mapping for subjects:
```typescript
{
  science: "#E5D0FF",
  maths: "#FFDA6E",
  language: "#BDE7FF",
  coding: "#FFC8E4",
  history: "#FFECC8",
  economics: "#C8FFDF",
}
```

### voices
Voice ID mapping for different combinations:
```typescript
{
  male: { 
    casual: "2BJW5coyhAzSr8STdHbE", 
    formal: "c6SfcYrb2t09NHXiT80T" 
  },
  female: { 
    casual: "ZIlrSGI4jZqobxRKprJz", 
    formal: "sarah" 
  },
}
```

---

## Usage Examples

### Creating a Complete Learning Session

```typescript
// 1. Check permissions
const canCreate = await newCompanionPermissions();
if (!canCreate) {
  throw new Error("Upgrade required to create companions");
}

// 2. Create companion
const companion = await createCompanion({
  name: "Advanced Calculus Tutor",
  subject: "maths",
  topic: "Integration by parts and substitution methods",
  voice: "female",
  style: "formal",
  duration: 45
});

// 3. Use in component
<CompanionComponent
  companionId={companion.id}
  subject={companion.subject}
  topic={companion.topic}
  name={companion.name}
  userName="Student Name"
  userImage="/student-avatar.jpg"
  voice={companion.voice}
  style={companion.style}
/>
```

### Building a Companion Dashboard

```tsx
import { getAllCompanions, getUserSessions } from '@/lib/actions/companion.actions';
import { CompanionList, SearchInput } from '@/components';

export default async function Dashboard({ searchParams }) {
  const { topic, subject } = await searchParams;
  
  // Get filtered companions
  const companions = await getAllCompanions({
    topic,
    subject,
    limit: 20
  });
  
  // Get user's recent sessions
  const recentSessions = await getUserSessions(userId, 5);
  
  return (
    <div className="space-y-8">
      <div className="flex justify-between items-center">
        <h1>Learning Dashboard</h1>
        <SearchInput />
      </div>
      
      <CompanionList 
        title="Available Companions"
        companions={companions}
      />
      
      <CompanionList 
        title="Recent Sessions"
        companions={recentSessions}
      />
    </div>
  );
}
```

### Custom Styling with Utility Functions

```tsx
import { cn, getSubjectColor } from '@/lib/utils';

function CustomCompanionCard({ companion, isActive, className }) {
  return (
    <div 
      className={cn(
        "rounded-lg p-4 transition-all",
        isActive && "ring-2 ring-primary",
        className
      )}
      style={{ backgroundColor: getSubjectColor(companion.subject) }}
    >
      <h3>{companion.name}</h3>
      <p>{companion.topic}</p>
    </div>
  );
}
```

### Error Handling Best Practices

```typescript
try {
  const companion = await createCompanion(formData);
  redirect(`/companions/${companion.id}`);
} catch (error) {
  if (error.message.includes('authentication')) {
    redirect('/sign-in');
  } else if (error.message.includes('permission')) {
    // Show upgrade modal
    showUpgradeModal();
  } else {
    // Show generic error
    toast.error('Failed to create companion. Please try again.');
  }
}
```

### Advanced Filtering

```typescript
// Multi-subject search
const companions = await getAllCompanions({
  subject: ["maths", "science"],
  topic: "advanced",
  limit: 10
});

// Pagination
const page2 = await getAllCompanions({
  page: 2,
  limit: 5
});
```

---

## Environment Variables

Required environment variables for the application:

```env
# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...

# Supabase
NEXT_PUBLIC_SUPABASE_URL=https://...
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJ...

# Vapi AI
NEXT_PUBLIC_VAPI_WEB_TOKEN=...
```

---

## Error Handling

### Common Error Types

1. **Authentication Errors**: User not signed in or invalid token
2. **Permission Errors**: User exceeds companion creation limits
3. **Validation Errors**: Invalid form data or parameters
4. **Network Errors**: Supabase or Vapi connection issues
5. **Not Found Errors**: Companion or user not found

### Error Response Format

```typescript
// Server actions throw Error objects
try {
  await createCompanion(data);
} catch (error) {
  console.error(error.message); // Human-readable error message
}
```

---

This documentation provides comprehensive coverage of all public APIs, functions, and components in the Converso application. For additional support or questions, please refer to the individual component files or reach out to the development team.