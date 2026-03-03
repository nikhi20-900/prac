# To-Do List App Specification

## Project Overview
- **Project Name**: TodoApp
- **Type**: Mobile Application (React Native with Expo)
- **Core Functionality**: A simple to-do list app that allows users to add, view, and delete tasks
- **Target Users**: Anyone needing a basic task management tool

## Technology Stack
- **Framework**: React Native with Expo
- **Language**: JavaScript
- **State Management**: React useState hook (local state)

## UI/UX Specification

### Layout Structure
- Single screen app with vertical layout
- Header section at the top
- Input section below header
- Scrollable task list below input
- No navigation required (single page)

### Visual Design

#### Color Palette
- Primary: `#4A90E2` (Blue)
- Background: `#FFFFFF` (White)
- Text Primary: `#333333` (Dark Gray)
- Text Secondary: `#888888` (Gray)
- Delete Button: `#E74C3C` (Red)
- Border: `#E0E0E0` (Light Gray)

#### Typography
- Font Family: System default (San Francisco on iOS)
- Header: 24px, Bold
- Input: 16px, Regular
- Task Text: 16px, Regular
- Button Text: 14px, Medium

#### Spacing
- Screen Padding: 16px
- Component Margin: 12px
- Input Padding: 12px

### Components

#### 1. Header Component
- Title: "My Tasks"
- Centered text
- Background: Primary color
- Text color: White

#### 2. TaskInput Component
- Text input field with placeholder "Add a new task..."
- "Add" button on the right side
- Horizontal layout (input + button)
- Border radius: 8px

#### 3. TaskList Component
- FlatList of TaskItem components
- Scrollable vertically
- Empty state message when no tasks

#### 4. TaskItem Component
- Task text on the left
- Delete button (trash icon or "X") on the right
- Horizontal layout
- Border bottom separator
- Padding: 12px vertical

## Functionality Specification

### Core Features

1. **Add Task**
   - User enters task text in input field
   - Press "Add" button to add task
   - Input clears after adding
   - Empty tasks are not allowed

2. **View Tasks**
   - All tasks displayed in a scrollable list
   - Tasks show in order of addition (newest at top)

3. **Delete Task**
   - Each task has a delete button
   - Tap delete button to remove task from list

### User Interactions
- Tap input field to enter text
- Tap "Add" button to submit task
- Tap delete icon to remove task

### Data Handling
- Tasks stored in React state (useState)
- Data persists only during app session
- No backend or database required

### Edge Cases
- Empty input submission: Show validation message
- Very long task text: Truncate with ellipsis or wrap
- No tasks: Display "No tasks yet" message

## File Structure
```
TodoApp/
├── App.js           # Main app component
├── app.json         # Expo configuration
└── package.json     # Dependencies
```

## Acceptance Criteria
1. App launches without errors
2. User can type and add a new task
3. Added tasks appear in the list
4. User can delete any task from the list
5. Empty tasks cannot be added
6. App displays message when task list is empty
