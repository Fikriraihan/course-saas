# Quick Reference Guide

## Converso API & Components Quick Reference

This is a condensed reference for developers working with the Converso codebase.

---

## 🚀 Quick Start Checklist

### Environment Setup
```bash
# Required environment variables
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...
NEXT_PUBLIC_SUPABASE_URL=https://...
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJ...
NEXT_PUBLIC_VAPI_WEB_TOKEN=...
```

### Installation
```bash
npm install
npm run dev
```

---

## 📋 Common Patterns

### Creating a New Companion
```tsx
const companion = await createCompanion({
  name: "Math Tutor",
  subject: "maths",
  topic: "Algebra basics",
  voice: "female",
  style: "formal",
  duration: 30
});
```

### Fetching Companions
```tsx
// All companions
const companions = await getAllCompanions({});

// Filtered
const mathCompanions = await getAllCompanions({
  subject: "maths",
  limit: 10
});

// Search
const searchResults = await getAllCompanions({
  topic: "calculus"
});
```

### Using Components
```tsx
// Display companions
<CompanionCard
  id={companion.id}
  name={companion.name}
  topic={companion.topic}
  subject={companion.subject}
  duration={companion.duration}
  color={getSubjectColor(companion.subject)}
/>

// Interactive session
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
```

---

## 🎨 Styling Utilities

### Class Names
```tsx
import { cn } from '@/lib/utils';

const className = cn(
  "base-class",
  isActive && "active-class",
  { "error-class": hasError }
);
```

### Subject Colors
```tsx
import { getSubjectColor } from '@/lib/utils';

const color = getSubjectColor("maths"); // "#FFDA6E"
```

### Available Subjects & Colors
- `maths` → `#FFDA6E` (yellow)
- `science` → `#E5D0FF` (light purple)
- `language` → `#BDE7FF` (light blue)
- `coding` → `#FFC8E4` (pink)
- `history` → `#FFECC8` (light orange)
- `economics` → `#C8FFDF` (light green)

---

## 🔧 Server Actions Reference

| Action | Purpose | Parameters |
|--------|---------|------------|
| `createCompanion` | Create new companion | `CreateCompanion` object |
| `getAllCompanions` | Fetch companions with filters | `GetAllCompanions` options |
| `getCompanion` | Get single companion | `id: string` |
| `addToSessionHistory` | Record session | `companionId: string` |
| `getRecentSessions` | Recent activity | `limit?: number` |
| `getUserSessions` | User's sessions | `userId: string, limit?: number` |
| `getUserCompanions` | User's companions | `userId: string` |
| `newCompanionPermissions` | Check creation rights | None |

---

## 🧩 Component Props Quick Reference

### CompanionCard
```tsx
interface CompanionCardProps {
  id: string;
  name: string;
  topic: string;
  subject: string;
  duration: number;
  color: string;
}
```

### CompanionComponent
```tsx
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
```

### CompanionList
```tsx
interface CompanionsListProps {
  title: string;
  companions: Companion[];
  classNames?: string;
}
```

---

## 🎯 Button Variants

```tsx
<Button variant="default">Primary Action</Button>
<Button variant="destructive">Delete</Button>
<Button variant="outline">Secondary</Button>
<Button variant="ghost">Subtle</Button>
<Button variant="link">Navigation</Button>

<Button size="sm">Small</Button>
<Button size="default">Default</Button>
<Button size="lg">Large</Button>
<Button size="icon">Icon Only</Button>
```

---

## 📊 Type Definitions

### Core Types
```typescript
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

enum Subject {
  maths = "maths",
  language = "language",
  science = "science",
  history = "history",
  coding = "coding",
  economics = "economics",
}
```

---

## 🔐 Authentication Patterns

### Server Actions
```tsx
// Automatic auth from Clerk
const { userId } = await auth();
const supabase = createSupabaseClient();
```

### Client Components
```tsx
import { useUser } from '@clerk/nextjs';

function MyComponent() {
  const { user } = useUser();
  
  if (!user) {
    return <div>Please sign in</div>;
  }
  
  return <div>Hello {user.firstName}</div>;
}
```

---

## 🎤 Vapi Integration

### Basic Setup
```tsx
import { vapi } from '@/lib/vapi.sdk';
import { configureAssistant } from '@/lib/utils';

// Start session
const assistant = configureAssistant("female", "formal");
vapi.start(assistant, {
  variableValues: { subject, topic, style }
});

// End session
vapi.stop();

// Control microphone
vapi.setMuted(true);
const isMuted = vapi.isMuted();
```

### Event Handling
```tsx
useEffect(() => {
  const onCallStart = () => setStatus("active");
  const onCallEnd = () => setStatus("finished");
  const onMessage = (msg) => setMessages(prev => [...prev, msg]);
  
  vapi.on("call-start", onCallStart);
  vapi.on("call-end", onCallEnd);
  vapi.on("message", onMessage);
  
  return () => {
    vapi.off("call-start", onCallStart);
    vapi.off("call-end", onCallEnd);
    vapi.off("message", onMessage);
  };
}, []);
```

---

## 📝 Form Validation

### Zod Schema Example
```tsx
import { z } from 'zod';

const companionSchema = z.object({
  name: z.string().min(1, "Name is required"),
  subject: z.string().min(1, "Subject is required"),
  topic: z.string().min(1, "Topic is required"),
  voice: z.enum(["male", "female"]),
  style: z.enum(["formal", "casual"]),
  duration: z.coerce.number().min(1).max(120),
});
```

### Form Usage
```tsx
const form = useForm({
  resolver: zodResolver(companionSchema),
  defaultValues: {
    name: "",
    subject: "",
    topic: "",
    voice: "female",
    style: "formal",
    duration: 15,
  }
});
```

---

## 🔍 Search & Filtering

### URL Parameter Search
```tsx
// SearchInput automatically manages URL params
<SearchInput /> // Adds ?topic=searchTerm

// Reading search params
const searchParams = useSearchParams();
const topic = searchParams.get('topic');
const subject = searchParams.get('subject');
```

### Database Filtering
```tsx
// Multiple filters
const companions = await getAllCompanions({
  subject: ["maths", "science"],
  topic: "advanced",
  page: 1,
  limit: 10
});
```

---

## 🎨 CSS Classes Reference

### Custom Classes
```css
.navbar { /* Navigation styling */ }
.companion-card { /* Card container */ }
.subject-badge { /* Subject labels */ }
.companion-bookmark { /* Bookmark button */ }
.btn-primary { /* Primary button */ }
.btn-signin { /* Sign in button */ }
.btn-mic { /* Microphone button */ }
.companion-section { /* Session layout */ }
.user-section { /* User area */ }
.companion-avatar { /* Avatar container */ }
.user-avatar { /* User avatar */ }
.companion-lottie { /* Animation container */ }
.transcript { /* Transcript area */ }
.transcript-message { /* Message container */ }
.transcript-fade { /* Fade effect */ }
.companion-list { /* List container */ }
```

---

## 🚨 Error Handling

### Server Actions
```tsx
try {
  const result = await createCompanion(data);
} catch (error) {
  if (error.message.includes('authentication')) {
    redirect('/sign-in');
  } else if (error.message.includes('permission')) {
    showUpgradeModal();
  } else {
    toast.error('Something went wrong');
  }
}
```

### Component Error Boundaries
```tsx
function CompanionCard({ companion }) {
  if (!companion) {
    return <div>Companion not found</div>;
  }
  
  return (
    <article className="companion-card">
      {/* Component content */}
    </article>
  );
}
```

---

## 📱 Responsive Design

### Breakpoint Classes
```tsx
// Tailwind responsive prefixes
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3">
  {/* Responsive grid */}
</div>

// Hide/show on mobile
<span className="max-md:hidden">Desktop only</span>
<span className="md:hidden">Mobile only</span>
```

---

## 🔄 State Management

### Call Status Enum
```tsx
enum CallStatus {
  INACTIVE = "INACTIVE",
  CONNECTING = "CONNECTING", 
  ACTIVE = "ACTIVE",
  FINISHED = "FINISHED",
}
```

### Common State Patterns
```tsx
const [callStatus, setCallStatus] = useState(CallStatus.INACTIVE);
const [isSpeaking, setIsSpeaking] = useState(false);
const [isMuted, setIsMuted] = useState(false);
const [messages, setMessages] = useState<SavedMessage[]>([]);
```

---

## 📚 Import Paths

### Common Imports
```tsx
// Components
import CompanionCard from '@/components/CompanionCard';
import CompanionForm from '@/components/CompanionForm';
import { Button } from '@/components/ui/button';

// Actions
import { createCompanion, getAllCompanions } from '@/lib/actions/companion.actions';

// Utils
import { cn, getSubjectColor, configureAssistant } from '@/lib/utils';

// Constants
import { subjects, subjectsColors, voices } from '@/constants';

// Types
import type { Companion, CreateCompanion } from '@/types';

// Auth
import { auth } from '@clerk/nextjs/server';
import { useUser } from '@clerk/nextjs';

// Vapi
import { vapi } from '@/lib/vapi.sdk';
```

---

## 🎯 Performance Tips

1. **Use React.memo** for expensive components
2. **Debounce search inputs** (500ms recommended)
3. **Limit database queries** with pagination
4. **Use Suspense** for async components
5. **Optimize images** with Next.js Image component
6. **Cache server actions** where appropriate

---

## 📖 Documentation Files

- `API_DOCUMENTATION.md` - Complete API reference
- `COMPONENT_DOCUMENTATION.md` - Component details
- `FUNCTIONS_DOCUMENTATION.md` - Server actions & utilities
- `QUICK_REFERENCE.md` - This file
- `README.md` - Project overview

---

This quick reference provides the essential information needed for day-to-day development with the Converso codebase. For detailed documentation, refer to the comprehensive documentation files.