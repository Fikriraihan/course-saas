# Component Documentation

## React Components Reference

This document provides detailed documentation for all React components in the Converso application.

---

## Core Components

### CompanionCard

**File**: `components/CompanionCard.tsx`

A reusable card component for displaying companion information in grid layouts.

#### Props

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `id` | `string` | ✅ | Unique identifier for the companion |
| `name` | `string` | ✅ | Display name of the companion |
| `topic` | `string` | ✅ | Learning topic/description |
| `subject` | `string` | ✅ | Subject category (maths, science, etc.) |
| `duration` | `number` | ✅ | Session duration in minutes |
| `color` | `string` | ✅ | Background color (hex code) |

#### Features
- Dynamic background coloring based on subject
- Bookmark button (UI only)
- Duration display with clock icon
- "Launch Lesson" button with navigation
- Responsive design for mobile/desktop

#### Usage Example
```tsx
import CompanionCard from '@/components/CompanionCard';

function CompanionGrid({ companions }) {
  return (
    <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
      {companions.map((companion) => (
        <CompanionCard
          key={companion.id}
          id={companion.id}
          name={companion.name}
          topic={companion.topic}
          subject={companion.subject}
          duration={companion.duration}
          color={getSubjectColor(companion.subject)}
        />
      ))}
    </div>
  );
}
```

#### CSS Classes Used
- `.companion-card`: Main card container
- `.subject-badge`: Subject display badge
- `.companion-bookmark`: Bookmark button
- `.btn-primary`: Primary action button

---

### CompanionForm

**File**: `components/CompanionForm.tsx`

A comprehensive form for creating new AI companions with validation.

#### Props
No props required - this is a self-contained form component.

#### Form Schema
```typescript
const formSchema = z.object({
  name: z.string().min(1, { message: "Companion is required" }),
  subject: z.string().min(1, { message: "Subject is required" }),
  topic: z.string().min(1, { message: "Topic is required" }),
  voice: z.string().min(1, { message: "Voice is required" }),
  style: z.string().min(1, { message: "Style is required" }),
  duration: z.coerce.number().min(1, { message: "Duration is required" }),
});
```

#### Form Fields

| Field | Type | Options | Description |
|-------|------|---------|-------------|
| `name` | Text Input | - | Companion display name |
| `subject` | Select | maths, language, science, history, coding, economics | Learning subject |
| `topic` | Textarea | - | Detailed topic description |
| `voice` | Select | male, female | Voice gender selection |
| `style` | Select | formal, casual | Teaching style |
| `duration` | Number Input | - | Session length in minutes |

#### Features
- Real-time form validation with Zod
- Error message display for each field
- Automatic redirect after successful creation
- Integration with `createCompanion` server action
- Accessible form controls with proper labeling

#### Usage Example
```tsx
import CompanionForm from '@/components/CompanionForm';

export default function CreateCompanionPage() {
  return (
    <div className="container mx-auto max-w-md p-6">
      <h1 className="text-3xl font-bold mb-6">Create New Companion</h1>
      <CompanionForm />
    </div>
  );
}
```

#### Dependencies
- React Hook Form for form management
- Zod for validation
- Radix UI components for form controls
- Custom UI components (Button, Input, Select, Textarea)

---

### CompanionList

**File**: `components/CompanionList.tsx`

A table component for displaying companions in a structured, sortable format.

#### Props

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `title` | `string` | ✅ | Section heading |
| `companions` | `Companion[]` | ✅ | Array of companion objects |
| `classNames` | `string` | ❌ | Additional CSS classes |

#### Features
- Responsive table layout
- Subject icons with dynamic coloring
- Clickable rows for navigation
- Mobile-optimized display
- Duration formatting

#### Table Structure
- **Lessons**: Companion name, topic, and subject icon
- **Subject**: Subject badge (desktop) or icon (mobile)
- **Duration**: Session length with clock icon

#### Usage Example
```tsx
import CompanionList from '@/components/CompanionList';

function Dashboard({ companions, recentSessions }) {
  return (
    <div className="space-y-8">
      <CompanionList
        title="Available Companions"
        companions={companions}
        classNames="mb-8"
      />
      
      <CompanionList
        title="Recent Sessions"
        companions={recentSessions}
      />
    </div>
  );
}
```

#### Responsive Behavior
- **Desktop**: Full table with subject badges
- **Mobile**: Compact layout with icons only
- **Tablet**: Hybrid layout with adaptive sizing

---

### CompanionComponent

**File**: `components/CompanionComponent.tsx`

The main interactive component for AI-powered learning sessions with real-time voice interaction.

#### Props

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `companionId` | `string` | ✅ | Unique companion identifier |
| `subject` | `string` | ✅ | Learning subject |
| `topic` | `string` | ✅ | Session topic |
| `name` | `string` | ✅ | Companion display name |
| `userName` | `string` | ✅ | Current user's name |
| `userImage` | `string` | ✅ | User's profile image URL |
| `voice` | `string` | ✅ | Voice configuration (male/female) |
| `style` | `string` | ✅ | Teaching style (formal/casual) |

#### Call States

```typescript
enum CallStatus {
  INACTIVE = "INACTIVE",     // Ready to start
  CONNECTING = "CONNECTING", // Establishing connection
  ACTIVE = "ACTIVE",         // Session in progress
  FINISHED = "FINISHED",     // Session completed
}
```

#### Features
- **Real-time Voice Interaction**: Powered by Vapi AI
- **Visual Feedback**: Lottie animations during speech
- **Microphone Controls**: Mute/unmute functionality
- **Live Transcript**: Real-time conversation display
- **Session Management**: Automatic state tracking
- **History Integration**: Saves sessions automatically

#### Event Handlers
- `onCallStart`: Sets status to ACTIVE
- `onCallEnd`: Sets status to FINISHED, saves to history
- `onMessage`: Processes transcript messages
- `onSpeechStart/End`: Controls visual animations
- `onError`: Handles connection errors

#### Usage Example
```tsx
import CompanionComponent from '@/components/CompanionComponent';

export default function CompanionSession({ companion, user }) {
  return (
    <div className="container mx-auto p-6">
      <CompanionComponent
        companionId={companion.id}
        subject={companion.subject}
        topic={companion.topic}
        name={companion.name}
        userName={user.firstName}
        userImage={user.imageUrl}
        voice={companion.voice}
        style={companion.style}
      />
    </div>
  );
}
```

#### Key Methods
- `handleCall()`: Initiates new session
- `handleDisconnect()`: Ends active session
- `toggleMicrophone()`: Controls mic state

---

### Navigation Components

### Navbar

**File**: `components/Navbar.tsx`

Main navigation component with authentication integration.

#### Props
No props required - this is a self-contained navigation component.

#### Features
- Logo with home link
- Navigation items (via NavItems component)
- Clerk authentication integration
- Conditional rendering based on auth state

#### Structure
```tsx
<nav className="navbar">
  <Logo />
  <div className="nav-content">
    <NavItems />
    <AuthSection />
  </div>
</nav>
```

#### Authentication States
- **Signed Out**: Shows "Sign In" button
- **Signed In**: Shows user profile button

#### Usage Example
```tsx
import Navbar from '@/components/Navbar';

export default function Layout({ children }) {
  return (
    <div className="min-h-screen">
      <Navbar />
      <main className="container mx-auto">
        {children}
      </main>
    </div>
  );
}
```

### SearchInput

**File**: `components/SearchInput.tsx`

Debounced search input with URL parameter management.

#### Props
No props required - manages its own state and URL synchronization.

#### Features
- 500ms debounce delay
- URL parameter synchronization
- Search icon integration
- Auto-clear functionality

#### URL Parameters
- Adds `topic` parameter when searching
- Removes `topic` parameter when cleared
- Maintains other URL parameters

#### Usage Example
```tsx
import SearchInput from '@/components/SearchInput';

function CompanionBrowser() {
  return (
    <div className="flex justify-between items-center mb-6">
      <h1>Find Companions</h1>
      <SearchInput />
    </div>
  );
}
```

#### Implementation Details
- Uses `useSearchParams` and `useRouter` for URL management
- Debounced with `setTimeout` for performance
- Clears parameters when on companions page and search is empty

---

## UI Components

### Button

**File**: `components/ui/button.tsx`

Versatile button component built with Radix UI and class-variance-authority.

#### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `variant` | `ButtonVariant` | `"default"` | Visual style variant |
| `size` | `ButtonSize` | `"default"` | Size variant |
| `asChild` | `boolean` | `false` | Render as child component |

#### Variants

| Variant | Description | Use Case |
|---------|-------------|----------|
| `default` | Primary blue button | Main actions |
| `destructive` | Red button | Delete/dangerous actions |
| `outline` | Bordered button | Secondary actions |
| `secondary` | Gray button | Alternative actions |
| `ghost` | Transparent button | Subtle actions |
| `link` | Link-styled button | Navigation |

#### Sizes

| Size | Height | Padding | Use Case |
|------|--------|---------|----------|
| `sm` | 32px | 12px | Compact spaces |
| `default` | 36px | 16px | Standard use |
| `lg` | 40px | 24px | Prominent actions |
| `icon` | 36px | 36px | Icon-only buttons |

#### Usage Examples
```tsx
import { Button } from '@/components/ui/button';

// Primary action
<Button variant="default" size="lg">
  Create Companion
</Button>

// Destructive action
<Button variant="destructive" onClick={handleDelete}>
  Delete Companion
</Button>

// Secondary action
<Button variant="outline" size="sm">
  Cancel
</Button>

// Icon button
<Button variant="ghost" size="icon">
  <Icon name="settings" />
</Button>

// As link
<Button asChild variant="link">
  <Link href="/about">Learn More</Link>
</Button>
```

#### Accessibility Features
- Proper focus management with ring indicators
- ARIA support for screen readers
- Keyboard navigation support
- Disabled state handling

---

### Form Components

The form components work together to create accessible, validated forms.

#### Form

**File**: `components/ui/form.tsx`

Wrapper component providing form context using React Hook Form.

#### FormField

Context provider for individual form fields with validation.

#### FormItem

Container for form field with proper spacing and layout.

#### FormLabel

Accessible label component with error state styling.

#### FormControl

Wrapper for form inputs with ARIA attributes.

#### FormMessage

Error message display with proper ARIA associations.

#### Usage Example
```tsx
import {
  Form,
  FormControl,
  FormField,
  FormItem,
  FormLabel,
  FormMessage,
} from '@/components/ui/form';

function MyForm() {
  const form = useForm({
    resolver: zodResolver(schema),
    defaultValues: { name: "" }
  });

  return (
    <Form {...form}>
      <form onSubmit={form.handleSubmit(onSubmit)}>
        <FormField
          control={form.control}
          name="name"
          render={({ field }) => (
            <FormItem>
              <FormLabel>Name</FormLabel>
              <FormControl>
                <Input placeholder="Enter name" {...field} />
              </FormControl>
              <FormMessage />
            </FormItem>
          )}
        />
      </form>
    </Form>
  );
}
```

---

## Component Composition Patterns

### Layout Composition
```tsx
// App layout with navigation
function AppLayout({ children }) {
  return (
    <div className="min-h-screen">
      <Navbar />
      <main className="container mx-auto p-6">
        {children}
      </main>
    </div>
  );
}
```

### Dashboard Composition
```tsx
// Dashboard with search and lists
function Dashboard({ companions, sessions }) {
  return (
    <div className="space-y-8">
      <div className="flex justify-between items-center">
        <h1>Dashboard</h1>
        <SearchInput />
      </div>
      
      <CompanionList 
        title="Available Companions"
        companions={companions}
      />
      
      <CompanionList 
        title="Recent Sessions"
        companions={sessions}
      />
    </div>
  );
}
```

### Form Page Composition
```tsx
// Create companion page
function CreateCompanionPage() {
  return (
    <div className="max-w-md mx-auto">
      <h1 className="text-3xl font-bold mb-6">
        Create New Companion
      </h1>
      <CompanionForm />
    </div>
  );
}
```

---

## Best Practices

### Component Design
1. **Single Responsibility**: Each component has one clear purpose
2. **Prop Validation**: Use TypeScript interfaces for all props
3. **Accessibility**: Include proper ARIA attributes and keyboard support
4. **Responsive Design**: Components adapt to different screen sizes
5. **Error Handling**: Graceful fallbacks for loading and error states

### Performance Optimization
1. **Memoization**: Use React.memo for expensive components
2. **Lazy Loading**: Code-split large components
3. **Debouncing**: Implement for search and input components
4. **Virtualization**: Consider for large lists

### Testing Considerations
1. **Unit Tests**: Test component logic and rendering
2. **Integration Tests**: Test component interactions
3. **Accessibility Tests**: Verify ARIA compliance
4. **Visual Tests**: Ensure consistent styling

This component documentation provides comprehensive coverage of all React components in the Converso application, including their props, features, and usage examples.