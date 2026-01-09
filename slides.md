---
theme: seriph
background: https://cover.sli.dev
title: The Saturday Lab - Frontend Team
info: |
  ## The Saturday Lab
  Monthly Learning & Revision Session
  Frontend Team Presentation - Mobile App Setup
class: text-center
drawings:
  persist: false
transition: slide-left
mdc: true
duration: 45min
---

# The Saturday Lab

Monthly Learning & Revision Session

**Frontend Team Presentation**

<div class="pt-12">
  <span @click="$slidev.nav.next" class="px-2 py-1 rounded cursor-pointer" hover:bg="white op-10">
    Press Space for next page <carbon:arrow-right class="inline"/>
  </span>
</div>

<div class="abs-br m-6 flex gap-2">
  <a href="https://github.com/slidevjs/slidev" target="_blank" alt="GitHub" title="Open in GitHub"
    class="text-xl slidev-icon-btn opacity-50 !border-none !hover:text-white">
    <carbon-logo-github />
  </a>
</div>

<!--
Welcome to The Saturday Lab - our monthly learning session where we share knowledge and grow together as a team.
Today's focus: Frontend Mobile App Setup with React Native
-->

---
transition: fade-out
layout: center
class: text-center
---

# Project Context

<div class="text-2xl pt-8">
  <v-click>
    <div class="pb-4">📱 Mobile App</div>
  </v-click>
  <v-click>
    <div class="text-xl opacity-80">Built with React Native</div>
  </v-click>
</div>

<!--
Our project is a mobile application built with React Native, targeting both iOS and Android platforms.
This session will cover the key technologies and patterns we're using.
-->

---
layout: two-cols
layoutClass: gap-8
---

# Table of Contents

<Toc minDepth="1" maxDepth="2" />

::right::

<div class="pt-12 text-sm opacity-75">

### Topics Covered

- Styling with NativeWind
- Component Architecture
- Navigation Patterns
- State Management
- Flow Design

</div>

<!--
We'll cover a comprehensive range of topics from styling to state management and user flow design.
-->

---
layout: center
---

# NativeWind

## Tailwind CSS for React Native

<div class="grid grid-cols-2 gap-8 pt-8">
  <div v-click>
    <div class="text-4xl pb-2">🎨</div>
    <div class="text-sm">Utility-first styling</div>
  </div>
  <div v-click>
    <div class="text-4xl pb-2">⚡</div>
    <div class="text-sm">Familiar syntax</div>
  </div>
  <div v-click>
    <div class="text-4xl pb-2">📱</div>
    <div class="text-sm">Cross-platform</div>
  </div>
  <div v-click>
    <div class="text-4xl pb-2">🚀</div>
    <div class="text-sm">Fast development</div>
  </div>
</div>

<!--
NativeWind brings the power of Tailwind CSS to React Native.
It provides a utility-first approach that works seamlessly across iOS, Android, and Web.
-->

---
layout: default
---

# Why NativeWind?

<v-clicks>

- ⚡ **Faster UI development** - Write styles quickly with utility classes
- 🎯 **Consistent design system** - Unified styling approach across the app
- 📝 **Less custom StyleSheet code** - Reduce boilerplate and maintenance
- 🤝 **Easy collaboration** - Web and mobile devs speak the same language
- 🔄 **Reuse Tailwind knowledge** - Leverage existing expertise

</v-clicks>

<div v-click class="mt-8 p-4 bg-blue-500/10 rounded">

```jsx
// Before: StyleSheet
<View style={styles.container}>
  <Text style={styles.title}>Hello</Text>
</View>

// After: NativeWind
<View className="flex-1 items-center justify-center">
  <Text className="text-2xl font-bold">Hello</Text>
</View>
```

</div>

<!--
NativeWind significantly improves developer experience by reducing the amount of custom StyleSheet code.
Teams familiar with Tailwind can immediately be productive in React Native projects.
-->

---
layout: default
---

# NativeWind Setup

<v-clicks depth="2">

1. **Install dependencies**
   ```bash
   npm install nativewind tailwindcss
   ```

2. **Configure Babel plugin**
   ```js
   // babel.config.js
   plugins: ["nativewind/babel"]
   ```

3. **Setup Tailwind config**
   ```js
   // tailwind.config.js
   content: ["./App.{js,jsx,ts,tsx}", "./src/**/*.{js,jsx,ts,tsx}"]
   ```

4. **Enable className support**
   ```tsx
   import { View, Text } from 'react-native'
   // className prop now available!
   ```

</v-clicks>

<!--
Setting up NativeWind is straightforward - install packages, configure Babel, set up Tailwind config with proper content paths, and you're ready to use className in your components.
-->

---
layout: center
class: text-center
---

# Reusable Components

<div class="text-xl pt-4 opacity-80">
Build once, use everywhere
</div>

<div class="grid grid-cols-3 gap-6 pt-12">
  <div v-click class="p-4">
    <div class="text-3xl pb-2">🔧</div>
    <div class="text-sm font-bold">Shared UI & Logic</div>
  </div>
  <div v-click class="p-4">
    <div class="text-3xl pb-2">♻️</div>
    <div class="text-sm font-bold">Reduces Duplication</div>
  </div>
  <div v-click class="p-4">
    <div class="text-3xl pb-2">✨</div>
    <div class="text-sm font-bold">Improves Consistency</div>
  </div>
</div>

<!--
Reusable components are the foundation of scalable React Native applications.
They encapsulate both UI and logic that can be shared across different parts of the app.
-->

---
layout: default
---

# Why Reusable Components?

<div class="grid grid-cols-2 gap-8 pt-4">

<div>

### Benefits

<v-clicks>

- 🚀 **Faster feature development**
  - Don't reinvent the wheel
  - Focus on business logic

- 🔧 **Easier maintenance**
  - Fix once, apply everywhere
  - Centralized updates

</v-clicks>

</div>

<div>

<v-clicks>

- 🎨 **Consistent UX**
  - Same look and feel
  - Predictable behavior

- 📈 **Scalable architecture**
  - Grows with your app
  - Easy to extend

</v-clicks>

</div>

</div>

<div v-click class="mt-8 p-4 bg-green-500/10 rounded text-sm">

**Example:** A custom Button component used across 50+ screens. One update = 50 screens improved instantly.

</div>

<!--
Reusable components dramatically improve development velocity and code quality.
They ensure consistency across the app and make maintenance significantly easier.
-->

---
layout: default
---

# Setting Up Reusable Components

<v-clicks depth="2">

1. **Create shared package structure**
   ```
   packages/
     ui/
       components/
         Button.tsx
         Input.tsx
         Card.tsx
   ```

2. **Use props-driven design**
   ```tsx
   <Button variant="primary" size="lg" onPress={handlePress}>
     Submit
   </Button>
   ```

3. **Avoid app-specific logic**
   - Keep components generic
   - Use composition over configuration

4. **Follow atomic design principles**
   - Atoms → Molecules → Organisms → Templates

</v-clicks>

<!--
Organize reusable components in a dedicated package or folder.
Design them to be flexible through props while avoiding tight coupling to specific app features.
-->

---
layout: default
---

# Basic App Setup (React Native)

<div class="grid grid-cols-2 gap-6">

<div>

### Project Structure

```
my-app/
├── src/
│   ├── components/
│   ├── screens/
│   ├── navigation/
│   ├── utils/
│   ├── store/
│   └── App.tsx
├── assets/
├── .env
└── app.json
```

</div>

<div>

### Key Steps

<v-clicks>

- 📦 **Initialize with Expo**
  ```bash
  npx create-expo-app my-app
  ```

- 📁 **Organize folder structure**
- 🔐 **Environment configuration**
- 🧭 **Navigation setup**
- 🎨 **NativeWind integration**

</v-clicks>

</div>

</div>

<!--
A well-organized project structure is crucial for maintainability.
Start with Expo for easier setup and configuration, then organize your code logically.
-->

---
layout: default
---

# Platform API

Detect and handle platform-specific behavior

<div class="grid grid-cols-2 gap-6 pt-4">

<div>

### Usage

```tsx
import { Platform } from 'react-native'

// Check platform
if (Platform.OS === 'ios') {
  // iOS-specific code
}

// Platform-specific values
const padding = Platform.select({
  ios: 20,
  android: 16,
  default: 12
})
```

</div>

<div>

### Use Cases

<v-clicks>

- 🎨 **Platform-specific styling**
  - Different padding/margins
  - Shadow vs elevation

- 🔐 **Permissions handling**
  - iOS vs Android flows

- ⚙️ **Native features**
  - Platform-specific APIs

</v-clicks>

</div>

</div>

<!--
The Platform API helps you write code that adapts to iOS and Android differences.
Use it for styling adjustments, permission flows, and accessing platform-specific features.
-->

---
layout: default
---

# Dimensions API

Handle screen sizes and responsive layouts

<div class="grid grid-cols-2 gap-6 pt-4">

<div>

### Basic Usage

```tsx
import { Dimensions } from 'react-native'

const { width, height } = Dimensions.get('window')

// Responsive sizing
const cardWidth = width * 0.9

// Listen to changes
Dimensions.addEventListener('change', 
  ({ window, screen }) => {
    // Handle orientation change
  }
)
```

</div>

<div>

### Use Cases

<v-clicks>

- 📱 **Responsive layouts**
  - Adapt to screen size
  - Dynamic component sizing

- 🔄 **Orientation changes**
  - Portrait ↔ Landscape
  - Adjust UI accordingly

- 📐 **Device-based adjustments**
  - Tablet vs phone layouts
  - Scaling calculations

</v-clicks>

</div>

</div>

<!--
The Dimensions API provides screen dimensions and helps create responsive layouts.
Listen to dimension changes to handle device rotation and different screen sizes.
-->

---
layout: center
---

# Navigation Patterns

<div class="grid grid-cols-2 gap-12 pt-8">

<div v-click class="text-center">
  <div class="text-5xl pb-4">📱</div>
  <div class="text-xl font-bold pb-2">Bottom Tabs</div>
  <div class="text-sm opacity-75">Primary navigation</div>
</div>

<div v-click class="text-center">
  <div class="text-5xl pb-4">☰</div>
  <div class="text-xl font-bold pb-2">Sidebar Drawer</div>
  <div class="text-sm opacity-75">Secondary navigation</div>
</div>

</div>

<!--
We use two main navigation patterns: Bottom Tabs for primary navigation and Sidebar Drawer for secondary or role-based navigation.
-->

---
layout: default
---

# Bottom Tabs Navigation

Primary navigation pattern for the app

<div class="grid grid-cols-2 gap-6 pt-4">

<div>

### Setup

```tsx
import { createBottomTabNavigator } 
  from '@react-navigation/bottom-tabs'

const Tab = createBottomTabNavigator()

<Tab.Navigator>
  <Tab.Screen 
    name="Home" 
    component={HomeScreen}
    options={{
      tabBarIcon: ({ color }) => (
        <Icon name="home" color={color} />
      )
    }}
  />
</Tab.Navigator>
```

</div>

<div>

### Features

<v-clicks>

- 👆 **User-friendly pattern**
  - Familiar to users
  - Easy thumb access

- 🎨 **Customizable**
  - Icons and labels
  - Active/inactive states
  - Badge support

- 🧭 **Persistent navigation**
  - Always visible
  - Quick switching

</v-clicks>

</div>

</div>

<!--
Bottom tabs provide the main navigation structure. They're familiar to users and provide quick access to primary app sections.
-->

---
layout: default
---

# RefreshControl

Pull-to-refresh functionality

<div class="grid grid-cols-2 gap-6 pt-4">

<div>

### Implementation

```tsx
import { 
  ScrollView, 
  RefreshControl 
} from 'react-native'

const [refreshing, setRefreshing] = useState(false)

const onRefresh = async () => {
  setRefreshing(true)
  await fetchData()
  setRefreshing(false)
}

<ScrollView
  refreshControl={
    <RefreshControl
      refreshing={refreshing}
      onRefresh={onRefresh}
    />
  }
>
  {/* Content */}
</ScrollView>
```

</div>

<div>

### Use Cases

<v-clicks>

- 📋 **Lists & feeds**
  - Update content
  - Fetch new items

- 📊 **Dashboards**
  - Refresh data
  - Update metrics

- 💬 **Chat screens**
  - Load new messages
  - Sync conversations

</v-clicks>

<div v-click class="mt-4 p-3 bg-blue-500/10 rounded text-sm">
Works with ScrollView and FlatList
</div>

</div>

</div>

<!--
RefreshControl provides the familiar pull-to-refresh gesture that users expect in mobile apps.
It's commonly used in lists, dashboards, and any screen with dynamic content.
-->

---
layout: default
---

# Utils - Shared Utilities

Centralized helper functions and logic

<div class="grid grid-cols-2 gap-6 pt-4">

<div>

### Common Utilities

```ts
// utils/date.ts
export const formatDate = (date: Date) => {
  return date.toLocaleDateString('en-US')
}

// utils/validation.ts
export const validateEmail = (email: string) => {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)
}

// utils/api.ts
export const handleApiError = (error: any) => {
  // Centralized error handling
}
```

</div>

<div>

### Categories

<v-clicks>

- 📅 **Date & time formatting**
  - Consistent date display
  - Timezone handling

- ✅ **Validation logic**
  - Form validation
  - Data sanitization

- 🌐 **API helpers**
  - Request formatting
  - Error handling

- 🔧 **General helpers**
  - String manipulation
  - Array operations

</v-clicks>

</div>

</div>

<!--
Utility functions centralize common logic that's used throughout the app.
This promotes code reuse and maintains consistency in how operations are performed.
-->

---
layout: default
---

# Linking

Handle deep links and external URLs

<div class="grid grid-cols-2 gap-6 pt-4">

<div>

### Usage

```tsx
import { Linking } from 'react-native'

// Open external URL
const openURL = async (url: string) => {
  const supported = await Linking.canOpenURL(url)
  if (supported) {
    await Linking.openURL(url)
  }
}

// Handle deep links
Linking.addEventListener('url', ({ url }) => {
  // Parse and navigate
  const route = parseDeepLink(url)
  navigation.navigate(route)
})
```

</div>

<div>

### Use Cases

<v-clicks>

- 🔗 **Deep linking**
  - Navigate to specific screens
  - Handle app URLs

- 📧 **Email links**
  - Open email client
  - Pre-fill content

- 💳 **Payment redirects**
  - Return from payment gateway
  - Handle success/failure

- 🌐 **External websites**
  - Open in browser
  - Social media links

</v-clicks>

</div>

</div>

<!--
The Linking API handles both incoming deep links and outgoing external URLs.
It's essential for integrating with other apps and handling navigation from external sources.
-->

---
layout: default
---

# Permissions

Handle runtime permissions properly

<div class="grid grid-cols-2 gap-6 pt-4">

<div>

### Example

```tsx
import * as Permissions from 'expo-permissions'

const requestCameraPermission = async () => {
  const { status } = await 
    Permissions.askAsync(
      Permissions.CAMERA
    )
  
  if (status === 'granted') {
    // Open camera
  } else {
    // Show explanation
  }
}

// Check permission status
const { status } = await 
  Permissions.getAsync(Permissions.LOCATION)
```

</div>

<div>

### Common Permissions

<v-clicks>

- 📷 **Camera**
  - Photo capture
  - Video recording

- 📍 **Location**
  - GPS access
  - Background location

- 📁 **Storage**
  - File access
  - Media library

- 🎤 **Microphone**
  - Audio recording

</v-clicks>

<div v-click class="mt-4 p-3 bg-yellow-500/10 rounded text-sm">
⚠️ Handle platform differences (iOS vs Android)
</div>

</div>

</div>

<!--
Proper permission handling is crucial for user trust and app functionality.
Always explain why you need permissions and handle denial gracefully.
-->

---
layout: default
---

# AppState

Track app lifecycle and states

<div class="grid grid-cols-2 gap-6 pt-4">

<div>

### Implementation

```tsx
import { AppState } from 'react-native'

useEffect(() => {
  const subscription = AppState
    .addEventListener('change', nextAppState => {
      
      if (nextAppState === 'active') {
        // App came to foreground
        refreshData()
      }
      
      if (nextAppState === 'background') {
        // App went to background
        saveState()
      }
    })

  return () => subscription.remove()
}, [])
```

</div>

<div>

### Use Cases

<v-clicks>

- 🔄 **Refresh data**
  - Update when app returns
  - Sync latest content

- 🔐 **Auto logout**
  - Security timeout
  - Session management

- ⏸️ **Pause tasks**
  - Stop timers
  - Pause media playback

- 💾 **Save state**
  - Persist user progress
  - Cache data

</v-clicks>

</div>

</div>

<!--
AppState helps you respond to app lifecycle events.
Use it to refresh data when users return, implement security features, and manage resources efficiently.
-->

---
layout: default
---

# Sidebar Drawer Navigation

Alternative navigation for secondary routes

<div class="grid grid-cols-2 gap-6 pt-4">

<div>

### Setup

```tsx
import { createDrawerNavigator } 
  from '@react-navigation/drawer'

const Drawer = createDrawerNavigator()

<Drawer.Navigator
  drawerContent={(props) => 
    <CustomDrawer {...props} />
  }
>
  <Drawer.Screen name="Profile" />
  <Drawer.Screen name="Settings" />
  <Drawer.Screen name="Help" />
</Drawer.Navigator>
```

</div>

<div>

### Features

<v-clicks>

- 🎯 **Secondary navigation**
  - Settings, profile, help
  - Less frequently used screens

- 🎨 **Custom content**
  - User info display
  - Icons and styling
  - Sections and dividers

- 🔐 **Role-based menus**
  - Conditional items
  - Permission-based access

- 🔄 **Combined with tabs**
  - Drawer + Bottom Tabs
  - Flexible navigation

</v-clicks>

</div>

</div>

<!--
Drawer navigation is perfect for secondary routes and settings.
It can be combined with bottom tabs to create a comprehensive navigation system.
-->

---
layout: center
class: text-center
---

# State Management

<div class="text-xl pt-4 opacity-80">
Redux Toolkit for predictable state
</div>

<div class="grid grid-cols-3 gap-8 pt-12">
  <div v-click>
    <div class="text-4xl pb-2">🏪</div>
    <div class="text-sm font-bold">Centralized Store</div>
  </div>
  <div v-click>
    <div class="text-4xl pb-2">🔄</div>
    <div class="text-sm font-bold">Predictable Flow</div>
  </div>
  <div v-click>
    <div class="text-4xl pb-2">🌐</div>
    <div class="text-sm font-bold">Shared State</div>
  </div>
</div>

<!--
Redux Toolkit provides a centralized, predictable way to manage application state.
It's especially useful when state needs to be shared between web and mobile apps.
-->

---
layout: default
---

# Why Redux Toolkit?

Modern Redux with less boilerplate

<div class="grid grid-cols-2 gap-8 pt-4">

<div>

### Benefits

<v-clicks>

- ⚡ **Simplified setup**
  - Less configuration
  - Sensible defaults

- 📝 **Less boilerplate**
  - No action types
  - Automatic action creators

- ✅ **Built-in best practices**
  - Immer for immutability
  - DevTools integration

</v-clicks>

</div>

<div>

<v-clicks>

- 🌐 **Easy async handling**
  - RTK Query for API calls
  - Automatic caching
  - Loading states

- 🔧 **TypeScript support**
  - Full type safety
  - Better DX

</v-clicks>

</div>

</div>

<div v-click class="mt-6 p-4 bg-purple-500/10 rounded">

```ts
// Create a slice with Redux Toolkit
const userSlice = createSlice({
  name: 'user',
  initialState: { name: '', email: '' },
  reducers: {
    setUser: (state, action) => {
      state.name = action.payload.name
      state.email = action.payload.email
    }
  }
})
```

</div>

<!--
Redux Toolkit modernizes Redux by removing boilerplate and providing powerful features like RTK Query.
It's the recommended way to write Redux logic today.
-->

---
layout: default
---

# Shared State Architecture

Organize state for scalability

<div class="grid grid-cols-2 gap-6 pt-4">

<div>

### Structure

```
packages/
  store/
    slices/
      auth.slice.ts
      user.slice.ts
      properties.slice.ts
    api/
      baseApi.ts
      authApi.ts
    store.ts
    hooks.ts
```

### Usage

```ts
// In any component
import { useAppSelector } from '@/store/hooks'

const user = useAppSelector(state => state.user)
```

</div>

<div>

### Principles

<v-clicks>

- 📦 **Feature-based slices**
  - One slice per feature
  - Clear boundaries

- 🔄 **Shared between platforms**
  - Web and mobile use same store
  - Consistent state logic

- 🎯 **App-specific extensions**
  - Base state in shared package
  - Platform-specific additions

- 🔐 **Common patterns**
  - Auth state
  - User preferences
  - API data caching

</v-clicks>

</div>

</div>

<!--
Organize your Redux store by features using slices.
Share the core state logic between web and mobile while allowing platform-specific extensions.
-->

---
layout: center
class: text-center
---

# Frontend Flow Design

<div class="text-xl pt-4 opacity-80">
Property Management System
</div>

<div class="grid grid-cols-2 gap-12 pt-12">

<div v-click class="p-6 bg-blue-500/10 rounded">
  <div class="text-4xl pb-4">🏠</div>
  <div class="text-xl font-bold">Property Owner</div>
  <div class="text-sm opacity-75 pt-2">Manage properties & tenants</div>
</div>

<div v-click class="p-6 bg-green-500/10 rounded">
  <div class="text-4xl pb-4">👤</div>
  <div class="text-xl font-bold">Property Tenant</div>
  <div class="text-sm opacity-75 pt-2">View property & pay rent</div>
</div>

</div>

<!--
Our property management system has two distinct user roles with different flows and features.
Let's explore each role's journey through the app.
-->

---
layout: default
---

# Property Owner Flow

Complete journey for property owners

<v-clicks depth="2">

1. **Registration & Login**
   - Create account
   - Verify identity
   - Setup profile

2. **Property Listing Management**
   - Add new properties
   - Edit property details
   - Upload photos
   - Set rental terms

3. **Tenant Management**
   - Invite tenants
   - Approve applications
   - View tenant details
   - Communication

</v-clicks>

<v-clicks depth="2">

4. **Rent & Payment Tracking**
   - View payment history
   - Track due dates
   - Send reminders
   - Generate reports

5. **Notifications & Reports**
   - Payment alerts
   - Maintenance requests
   - Monthly summaries
   - Analytics dashboard

</v-clicks>

<!--
Property owners have comprehensive tools to manage their properties, tenants, and finances.
The flow is designed to be intuitive and efficient for managing multiple properties.
-->

---
layout: default
---

# Property Tenant Flow

Simplified experience for tenants

<v-clicks depth="2">

1. **Registration & Login**
   - Create account
   - Accept invitation
   - Setup profile

2. **View Assigned Property**
   - Property details
   - Lease information
   - Contact landlord
   - View documents

3. **Rent Payment**
   - View due amount
   - Payment history
   - Multiple payment methods
   - Payment receipts

</v-clicks>

<v-clicks depth="2">

4. **Maintenance Requests**
   - Submit requests
   - Upload photos
   - Track status
   - Communication

5. **Notifications**
   - Payment reminders
   - Request updates
   - Important announcements

</v-clicks>

<!--
Tenants have a streamlined experience focused on viewing their property, paying rent, and submitting maintenance requests.
The interface is simple and focused on their specific needs.
-->

---
layout: default
---

# Flow Design Principles

Creating intuitive user experiences

<div class="grid grid-cols-2 gap-8 pt-4">

<div>

<v-clicks>

### 🎯 Role-based Navigation
- Different menus per role
- Relevant features only
- Clear user context

### 🗺️ Clear User Journeys
- Logical flow progression
- Minimal steps to complete tasks
- Guided onboarding

</v-clicks>

</div>

<div>

<v-clicks>

### 🧠 Minimal Cognitive Load
- Simple, focused screens
- Progressive disclosure
- Familiar patterns

### 🎨 Consistent UI Patterns
- Reusable components
- Predictable interactions
- Visual hierarchy

</v-clicks>

</div>

</div>

<div v-click class="mt-8 p-4 bg-blue-500/10 rounded text-center">
Design with empathy - understand what each user role needs to accomplish
</div>

<!--
Good flow design considers the user's mental model and makes their tasks as simple as possible.
Role-based navigation ensures users only see what's relevant to them.
-->

---
layout: center
class: text-center
---

# Key Learnings

<div class="grid grid-cols-2 gap-6 pt-8 text-left">

<div>

<v-clicks>

- 📦 **Monorepo improves scalability**
  - Shared code between platforms
  - Easier dependency management

- 🧩 **Shared components save time**
  - Build once, use everywhere
  - Consistent UX

- ⚡ **NativeWind boosts productivity**
  - Faster styling
  - Familiar syntax

</v-clicks>

</div>

<div>

<v-clicks>

- 🧭 **Proper navigation improves UX**
  - Intuitive user flows
  - Role-based access

- 🏪 **Shared state simplifies logic**
  - Centralized data management
  - Predictable updates

</v-clicks>

</div>

</div>

<!--
These are the key takeaways from our mobile app setup.
Each decision was made to improve developer experience and user satisfaction.
-->

---
layout: default
---

# What's Next?

Future improvements and goals

<v-clicks>

- 📚 **Improve shared UI library**
  - More reusable components
  - Better documentation
  - Storybook integration

- 🧪 **Add automated testing**
  - Unit tests for utilities
  - Component tests
  - E2E testing

- ⚡ **Optimize performance**
  - Code splitting
  - Image optimization
  - Reduce bundle size

- 📖 **Better documentation**
  - Component guidelines
  - Architecture decisions
  - Onboarding guides

</v-clicks>

<!--
We're continuously improving our setup and processes.
These next steps will help us scale the team and maintain code quality.
-->

---
layout: center
class: text-center
---

# Thank You

<div class="text-2xl pt-8 pb-4">
  <span class="font-bold text-blue-500">The Saturday Lab</span>
</div>

<div class="text-lg opacity-75">
  Learning • Collaboration • Growth
</div>

<div class="pt-12 text-sm opacity-50">
  Questions? Let's discuss!
</div>

<!--
Thank you for attending The Saturday Lab.
Keep learning, keep building, and keep growing together as a team!
-->
