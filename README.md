# Ad Campaign Dashboard

A React dashboard for managing advertising campaigns with search and filtering capabilities.

## Approach

**Simple, Single-File Architecture**

- One `App.tsx` file containing all components and logic
- TypeScript for type safety
- Tailwind CSS for styling
- JSONPlaceholder API for mock data

**Key Features**

- Fetch campaign data from API
- Real-time search by title or ID
- Responsive grid layout
- Loading and error states
- Blue-themed UI with hover effects

**Tech Stack**

- React 18 + TypeScript
- Vite
- Tailwind CSS
- JSONPlaceholder API

## Getting Started

```bash
npm install
npm run dev
```

Open `http://localhost:5173`

## API

Currently uses: `https://jsonplaceholder.typicode.com/albums`

Easy to switch to other APIs:

- Posts: `https://jsonplaceholder.typicode.com/posts`
- Todos: `https://jsonplaceholder.typicode.com/todos`
- Products: `https://dummyjson.com/products`

## Structure

```
src/
├── App.tsx     # Main component with all logic
├── main.jsx    # Entry point
└── index.css   # Tailwind styles
```

## Development Approach

1. **Single Component**: Everything in App.tsx for simplicity
2. **State Management**: React hooks (useState, useEffect)
3. **Styling**: Tailwind utility classes
4. **API Integration**: Fetch with error handling
5. **Responsive**: Mobile-first design with Tailwind breakpoints

## Skills Demonstrated

- **React Development**: Modern hooks, state management, component lifecycle
- **TypeScript**: Type safety, interfaces, proper typing
- **API Integration**: Fetch API, error handling, loading states
- **Responsive Design**: Mobile-first approach with Tailwind CSS
- **User Experience**: Loading states, error handling, smooth animations
- **Code Organization**: Clean, readable, maintainable code structure

## Performance Features

- **Fast Loading**: Vite for instant development and optimized builds
- **Efficient Rendering**: Proper React patterns and key props
- **Responsive Images**: Optimized for all screen sizes
- **Smooth Animations**: CSS transitions and hover effects

Simple, clean, and functional.
