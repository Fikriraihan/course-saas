# Functions & Utilities Documentation

## Server Actions & Database Functions

This document provides detailed documentation for all server actions, utility functions, and helper methods in the Converso application.

---

## Server Actions

**File**: `lib/actions/companion.actions.ts`

All server actions are marked with `"use server"` and handle database operations with authentication.

### createCompanion

Creates a new AI companion in the database.

#### Signature
```typescript
async function createCompanion(formData: CreateCompanion): Promise<Companion>
```

#### Parameters
```typescript
interface CreateCompanion {
  name: string;        // Display name for the companion
  subject: string;     // Learning subject (maths, science, etc.)
  topic: string;       // Detailed topic description
  voice: string;       // Voice type (male/female)
  style: string;       // Teaching style (formal/casual)
  duration: number;    // Session duration in minutes
}
```

#### Returns
- `Promise<Companion>`: The created companion object with database ID

#### Throws
- `Error`: If user is not authenticated
- `Error`: If database operation fails
- `Error`: If required fields are missing

#### Implementation Details
1. Extracts user ID from Clerk authentication
2. Creates Supabase client with user context
3. Inserts companion data with author field
4. Returns the created companion object

#### Usage Example
```typescript
// In a form submission handler
async function handleCreateCompanion(formData: CreateCompanion) {
  try {
    const companion = await createCompanion({
      name: "Advanced Physics Tutor",
      subject: "science",
      topic: "Quantum mechanics and wave-particle duality",
      voice: "female",
      style: "formal",
      duration: 45
    });
    
    console.log(`Created companion: ${companion.name}`);
    redirect(`/companions/${companion.id}`);
  } catch (error) {
    console.error("Failed to create companion:", error.message);
  }
}
```

---

### getAllCompanions

Retrieves companions with optional filtering and pagination.

#### Signature
```typescript
async function getAllCompanions(options: GetAllCompanions): Promise<Companion[]>
```

#### Parameters
```typescript
interface GetAllCompanions {
  limit?: number;              // Number of results (default: 10)
  page?: number;               // Page number for pagination (default: 1)
  subject?: string | string[]; // Filter by subject(s)
  topic?: string | string[];   // Search in topic or name fields
}
```

#### Query Logic
1. **Subject + Topic**: Filters by subject AND searches in topic/name
2. **Subject Only**: Filters by subject using ILIKE pattern matching
3. **Topic Only**: Searches in both topic and name fields
4. **Neither**: Returns all companions with pagination

#### Returns
- `Promise<Companion[]>`: Array of matching companions

#### Usage Examples
```typescript
// Get all companions (first page)
const allCompanions = await getAllCompanions({});

// Filter by subject
const mathCompanions = await getAllCompanions({
  subject: "maths",
  limit: 20
});

// Search by topic
const calculusCompanions = await getAllCompanions({
  topic: "calculus"
});

// Complex filtering
const advancedMath = await getAllCompanions({
  subject: "maths",
  topic: "advanced",
  page: 2,
  limit: 5
});

// Multiple subjects
const stemCompanions = await getAllCompanions({
  subject: ["maths", "science", "coding"]
});
```

#### Performance Considerations
- Uses database indexes for efficient filtering
- Pagination prevents large result sets
- ILIKE operations may be slower on large datasets

---

### getCompanion

Retrieves a specific companion by ID.

#### Signature
```typescript
async function getCompanion(id: string): Promise<Companion | undefined>
```

#### Parameters
- `id` (string): The companion's unique identifier

#### Returns
- `Promise<Companion | undefined>`: The companion object or undefined if not found

#### Error Handling
- Logs errors to console but doesn't throw
- Returns undefined for not found or error cases

#### Usage Example
```typescript
async function CompanionPage({ params }: { params: { id: string } }) {
  const companion = await getCompanion(params.id);
  
  if (!companion) {
    return <div>Companion not found</div>;
  }
  
  return <CompanionDetail companion={companion} />;
}
```

---

### Session History Functions

### addToSessionHistory

Records a completed learning session in the user's history.

#### Signature
```typescript
async function addToSessionHistory(companionId: string): Promise<any>
```

#### Parameters
- `companionId` (string): ID of the companion used in the session

#### Implementation
1. Gets current user ID from Clerk authentication
2. Inserts record into `session_history` table
3. Links companion and user with timestamp

#### Usage
```typescript
// Called automatically when session ends
useEffect(() => {
  const onCallEnd = () => {
    addToSessionHistory(companionId);
  };
  
  vapi.on("call-end", onCallEnd);
  return () => vapi.off("call-end", onCallEnd);
}, [companionId]);
```

### getRecentSessions

Retrieves recent learning sessions across all users.

#### Signature
```typescript
async function getRecentSessions(limit = 10): Promise<Companion[]>
```

#### Parameters
- `limit` (number, optional): Maximum sessions to return (default: 10)

#### Returns
- `Promise<Companion[]>`: Array of companions from recent sessions

#### Usage Example
```typescript
// For homepage "Recent Activity" section
const recentActivity = await getRecentSessions(5);
```

### getUserSessions

Retrieves learning sessions for a specific user.

#### Signature
```typescript
async function getUserSessions(userId: string, limit = 10): Promise<Companion[]>
```

#### Parameters
- `userId` (string): The user's unique identifier
- `limit` (number, optional): Maximum sessions to return (default: 10)

#### Usage Example
```typescript
// For user's learning journey page
const { userId } = await auth();
const userJourney = await getUserSessions(userId, 20);
```

### getUserCompanions

Retrieves all companions created by a specific user.

#### Signature
```typescript
async function getUserCompanions(userId: string): Promise<Companion[]>
```

#### Usage Example
```typescript
// For user's created companions page
const { userId } = await auth();
const myCompanions = await getUserCompanions(userId);
```

---

### Permission Functions

### newCompanionPermissions

Checks if the current user can create new companions based on their subscription plan.

#### Signature
```typescript
async function newCompanionPermissions(): Promise<boolean>
```

#### Plan Logic
1. **Pro Plan**: Unlimited companions (returns true immediately)
2. **10 Companion Limit**: Checks if user has < 10 companions
3. **3 Companion Limit**: Checks if user has < 3 companions
4. **No Plan**: Returns false

#### Implementation
1. Gets user ID and plan information from Clerk
2. Queries user's current companion count
3. Compares against plan limits

#### Usage Example
```typescript
// Before showing create companion form
async function CreateCompanionButton() {
  const canCreate = await newCompanionPermissions();
  
  if (!canCreate) {
    return (
      <Button onClick={() => showUpgradeModal()}>
        Upgrade to Create Companions
      </Button>
    );
  }
  
  return (
    <Button asChild>
      <Link href="/companions/new">
        Create New Companion
      </Link>
    </Button>
  );
}
```

---

## Utility Functions

**File**: `lib/utils.ts`

### cn (Class Names)

Utility for combining and merging CSS classes with conflict resolution.

#### Signature
```typescript
function cn(...inputs: ClassValue[]): string
```

#### Parameters
- `...inputs`: Variable number of class values (strings, objects, arrays, conditionals)

#### Implementation
Uses `clsx` for class combination and `tailwind-merge` for Tailwind CSS conflict resolution.

#### Usage Examples
```typescript
// Basic combination
const className = cn("base-class", "additional-class");

// Conditional classes
const className = cn(
  "base-class",
  isActive && "active-class",
  isDisabled && "disabled-class"
);

// Object syntax
const className = cn({
  "text-red-500": hasError,
  "text-green-500": isSuccess,
  "text-gray-500": isDefault
});

// Array syntax
const className = cn([
  "base-class",
  condition && "conditional-class"
]);

// Complex combination
const className = cn(
  "px-4 py-2 rounded",
  {
    "bg-blue-500 text-white": variant === "primary",
    "bg-gray-200 text-gray-800": variant === "secondary"
  },
  size === "large" && "px-6 py-3 text-lg",
  className // Allow prop override
);
```

#### Tailwind Merge Benefits
```typescript
// Without tailwind-merge: "px-4 px-6" (both applied)
// With tailwind-merge: "px-6" (later value wins)
const merged = cn("px-4 py-2", "px-6"); // Results in "py-2 px-6"
```

---

### getSubjectColor

Maps subject names to their corresponding theme colors.

#### Signature
```typescript
function getSubjectColor(subject: string): string
```

#### Parameters
- `subject` (string): Subject name (case-sensitive)

#### Returns
- `string`: Hex color code for the subject

#### Color Mapping
```typescript
const subjectsColors = {
  science: "#E5D0FF",    // Light purple
  maths: "#FFDA6E",      // Yellow
  language: "#BDE7FF",   // Light blue
  coding: "#FFC8E4",     // Pink
  history: "#FFECC8",    // Light orange
  economics: "#C8FFDF",  // Light green
};
```

#### Usage Examples
```typescript
// In component styling
function SubjectBadge({ subject }: { subject: string }) {
  return (
    <div 
      className="px-3 py-1 rounded-full text-sm font-medium"
      style={{ backgroundColor: getSubjectColor(subject) }}
    >
      {subject}
    </div>
  );
}

// For companion cards
<CompanionCard
  color={getSubjectColor(companion.subject)}
  {...otherProps}
/>

// Dynamic CSS variables
const style = {
  '--subject-color': getSubjectColor(subject)
} as React.CSSProperties;
```

#### Fallback Behavior
Returns `undefined` for unknown subjects, allowing fallback styling:

```typescript
function SubjectIcon({ subject }: { subject: string }) {
  const color = getSubjectColor(subject) || "#6B7280"; // Gray fallback
  
  return (
    <div style={{ backgroundColor: color }}>
      {/* Icon content */}
    </div>
  );
}
```

---

### configureAssistant

Creates a Vapi AI assistant configuration with specified voice and style.

#### Signature
```typescript
function configureAssistant(voice: string, style: string): CreateAssistantDTO
```

#### Parameters
- `voice` (string): Voice gender ("male" | "female")
- `style` (string): Teaching style ("formal" | "casual")

#### Voice Mapping
```typescript
const voices = {
  male: { 
    casual: "2BJW5coyhAzSr8STdHbE", 
    formal: "c6SfcYrb2t09NHXiT80T" 
  },
  female: { 
    casual: "ZIlrSGI4jZqobxRKprJz", 
    formal: "sarah" 
  },
};
```

#### Configuration Structure
```typescript
interface CreateAssistantDTO {
  name: string;
  firstMessage: string;
  transcriber: {
    provider: "deepgram";
    model: "nova-3";
    language: "en";
  };
  voice: {
    provider: "11labs";
    voiceId: string;
    stability: number;
    similarityBoost: number;
    speed: number;
    style: number;
    useSpeakerBoost: boolean;
  };
  model: {
    provider: "openai";
    model: "gpt-4";
    messages: SystemMessage[];
  };
}
```

#### System Prompt Template
The assistant includes a comprehensive system prompt with variables:

```typescript
const systemPrompt = `
You are a highly knowledgeable tutor teaching a real-time voice session with a student. 
Your goal is to teach the student about the topic and subject.

Tutor Guidelines:
- Stick to the given topic - {{ topic }} and subject - {{ subject }}
- Keep the conversation flowing smoothly while maintaining control
- From time to time make sure that the student is following you and understands you
- Break down the topic into smaller parts and teach the student one part at a time
- Keep your style of conversation {{ style }}
- Keep your responses short, like in a real voice conversation
- Do not include any special characters in your responses - this is a voice conversation
`;
```

#### Usage Example
```typescript
// In CompanionComponent
const assistant = configureAssistant("female", "formal");

const assistantOverrides = {
  variableValues: { 
    subject: "mathematics", 
    topic: "calculus", 
    style: "formal" 
  },
  clientMessages: ["transcript"],
  serverMessages: [],
};

vapi.start(assistant, assistantOverrides);
```

#### Voice Quality Settings
- **Stability**: 0.4 (balanced between consistency and variation)
- **Similarity Boost**: 0.8 (high voice similarity)
- **Speed**: 0.9 (slightly faster than normal speech)
- **Style**: 0.5 (balanced emotional expression)
- **Speaker Boost**: true (enhanced clarity)

---

## Database Functions

**File**: `lib/supabase.ts`

### createSupabaseClient

Creates a configured Supabase client with Clerk authentication integration.

#### Signature
```typescript
function createSupabaseClient(): SupabaseClient
```

#### Configuration
```typescript
const supabase = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
  {
    async accessToken() {
      return (await auth()).getToken();
    },
  }
);
```

#### Features
- **Automatic Authentication**: Integrates Clerk JWT tokens
- **Row Level Security**: Supports RLS policies
- **Environment Configuration**: Uses environment variables
- **Type Safety**: Full TypeScript support

#### Usage Examples
```typescript
// In server actions
const supabase = createSupabaseClient();

// Basic query
const { data, error } = await supabase
  .from('companions')
  .select('*');

// Insert with authentication
const { data, error } = await supabase
  .from('companions')
  .insert({ name: 'New Companion', author: userId });

// Complex query with joins
const { data, error } = await supabase
  .from('session_history')
  .select(`
    id,
    created_at,
    companions:companion_id (
      name,
      subject,
      topic
    )
  `)
  .eq('user_id', userId)
  .order('created_at', { ascending: false });
```

#### Error Handling
```typescript
async function safeQuery() {
  const supabase = createSupabaseClient();
  
  try {
    const { data, error } = await supabase
      .from('companions')
      .select('*');
    
    if (error) {
      console.error('Database error:', error.message);
      throw new Error('Failed to fetch companions');
    }
    
    return data;
  } catch (error) {
    console.error('Query failed:', error);
    throw error;
  }
}
```

---

## SDK Integration

**File**: `lib/vapi.sdk.ts`

### vapi

Singleton instance of the Vapi AI client.

#### Configuration
```typescript
import Vapi from "@vapi-ai/web";

export const vapi = new Vapi(process.env.NEXT_PUBLIC_VAPI_WEB_TOKEN!);
```

#### Key Methods
- `vapi.start(assistant, overrides)`: Start a voice session
- `vapi.stop()`: End the current session
- `vapi.isMuted()`: Check microphone mute status
- `vapi.setMuted(muted)`: Control microphone muting

#### Event Handling
```typescript
// Session events
vapi.on("call-start", onCallStart);
vapi.on("call-end", onCallEnd);

// Message events
vapi.on("message", onMessage);

// Speech events
vapi.on("speech-start", onSpeechStart);
vapi.on("speech-end", onSpeechEnd);

// Error handling
vapi.on("error", onError);
```

#### Usage in Components
```typescript
useEffect(() => {
  const onCallStart = () => setCallStatus(CallStatus.ACTIVE);
  const onCallEnd = () => setCallStatus(CallStatus.FINISHED);
  
  vapi.on("call-start", onCallStart);
  vapi.on("call-end", onCallEnd);
  
  return () => {
    vapi.off("call-start", onCallStart);
    vapi.off("call-end", onCallEnd);
  };
}, []);
```

---

## Error Handling Patterns

### Server Action Error Handling
```typescript
export const safeServerAction = async (action: () => Promise<any>) => {
  try {
    return await action();
  } catch (error) {
    console.error('Server action failed:', error);
    
    if (error.message.includes('authentication')) {
      throw new Error('Authentication required');
    } else if (error.message.includes('permission')) {
      throw new Error('Insufficient permissions');
    } else {
      throw new Error('Operation failed. Please try again.');
    }
  }
};
```

### Client-Side Error Handling
```typescript
const handleAsyncOperation = async () => {
  try {
    const result = await someServerAction();
    // Handle success
  } catch (error) {
    if (error.message.includes('Authentication')) {
      redirect('/sign-in');
    } else if (error.message.includes('permissions')) {
      showUpgradeModal();
    } else {
      toast.error(error.message);
    }
  }
};
```

---

## Performance Optimization

### Database Query Optimization
```typescript
// Use select() to limit fields
const { data } = await supabase
  .from('companions')
  .select('id, name, subject') // Only needed fields
  .limit(10);

// Use indexes for filtering
const { data } = await supabase
  .from('companions')
  .select('*')
  .eq('subject', 'maths') // Indexed field
  .order('created_at', { ascending: false });
```

### Caching Strategies
```typescript
// Server-side caching with Next.js
export const getCachedCompanions = cache(async () => {
  return getAllCompanions({ limit: 20 });
});

// Client-side memoization
const memoizedGetSubjectColor = useMemo(() => {
  return (subject: string) => getSubjectColor(subject);
}, []);
```

### Debouncing for Search
```typescript
// In SearchInput component
useEffect(() => {
  const timeoutId = setTimeout(() => {
    if (searchQuery) {
      updateUrlWithSearch(searchQuery);
    }
  }, 500); // 500ms debounce

  return () => clearTimeout(timeoutId);
}, [searchQuery]);
```

This comprehensive documentation covers all server actions, utility functions, and helper methods in the Converso application, providing detailed usage examples and best practices for each function.