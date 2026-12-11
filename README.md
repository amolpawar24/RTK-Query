# RTK Query

A comprehensive learning repository dedicated to **Redux Toolkit Query (RTK Query)**, covering its fundamentals, API integration, data fetching, caching, mutations, authentication, and advanced concepts with practical examples.

## 📌 About This Repository

This repository is created to learn and understand **RTK Query**, a powerful data fetching and caching solution included in Redux Toolkit.

It contains structured notes, code examples, implementation patterns, and practical demonstrations to understand how RTK Query simplifies API communication and server-state management in React applications.

Whether you are starting with RTK Query or exploring advanced API management techniques, this repository provides a step-by-step learning path.

## 🎯 Learning Objectives

- Understand RTK Query architecture and its core concepts.
- Configure RTK Query in a React application.
- Create and manage API services using `createApi()`.
- Fetch, update, and manage server data.
- Understand automatic caching and cache invalidation.
- Handle loading, success, and error states.
- Implement authentication and authorization.
- Explore advanced data fetching and caching strategies.
- Build practical CRUD operations using RTK Query.

## 🛠️ Tech Stack

- **React.js** – UI development
- **JavaScript / TypeScript** – Programming language
- **Redux Toolkit** – State management
- **RTK Query** – Data fetching and caching
- **Vite** – Development environment
- **REST API** – API communication

## 📚 Topics Covered

### 01. Introduction to RTK Query
- What is RTK Query?
- Why use RTK Query?
- Features and benefits
- RTK Query vs traditional API calls
- RTK Query vs other data fetching approaches
- RTK Query architecture

### 02. Setup and Configuration
- Project setup
- Installing Redux Toolkit and React Redux
- Configuring the Redux store
- Setting up the API slice
- Integrating the API reducer
- Configuring middleware
- Connecting Redux Provider

### 03. Core Concepts
- `createApi()`
- `fetchBaseQuery()`
- API slice
- Base URL
- Endpoints
- Query endpoints
- Mutation endpoints
- Generated React hooks

### 04. Queries – Data Fetching
- What are queries?
- `builder.query()`
- `useQuery()`
- Fetching all records
- Fetching a single record
- Dynamic URL parameters
- Query parameters
- Request headers
- Conditional fetching
- Lazy queries
- Skipping queries

### 05. Mutations – Data Modification
- What are mutations?
- `builder.mutation()`
- `useMutation()`
- Creating records (POST)
- Updating records (PUT / PATCH)
- Deleting records (DELETE)
- Handling mutation responses
- Resetting mutation state

### 06. Loading and Error Handling
- `isLoading`
- `isFetching`
- `isSuccess`
- `isError`
- `error`
- `data`
- `currentData`
- Handling API errors
- Displaying loading indicators
- Managing empty states

### 07. Caching and Cache Management
- Understanding RTK Query caching
- Cache keys
- Cache lifetime
- Cache subscriptions
- Automatic cache management
- `keepUnusedDataFor`
- Cache invalidation
- `providesTags`
- `invalidatesTags`
- Tag types

### 08. Refetching and Polling
- Automatic refetching
- Manual refetching
- `refetch()`
- `refetchOnMountOrArgChange`
- `refetchOnFocus`
- `refetchOnReconnect`
- Polling with `pollingInterval`

### 09. Advanced Query Features
- `useLazyQuery()`
- `skip`
- `skipToken`
- Query options
- `selectFromResult`
- `transformResponse`
- `transformErrorResponse`
- Custom query arguments
- `serializeQueryArgs`

### 10. Cache Updates
- `updateQueryData()`
- `upsertQueryData()`
- `upsertQueryEntries()`
- `patchQueryData()`
- `patchResult.undo()`
- Manual cache updates
- Optimistic updates
- Pessimistic updates

### 11. Authentication and Authorization
- Authentication with RTK Query
- Access token management
- Adding authorization headers
- `prepareHeaders()`
- Handling expired tokens
- Refresh token implementation
- Custom base query
- Protected API requests

### 12. Pagination and Infinite Queries
- Basic pagination
- Page-based pagination
- Limit and offset
- Infinite queries
- `build.infiniteQuery()`
- `useInfiniteQuery()`
- Managing page parameters
- Loading additional data

### 13. Custom API Configuration
- Custom `baseQuery`
- `queryFn`
- Custom request handling
- Request customization
- Response transformation
- Centralized error handling
- Multiple API slices
- API injection with `injectEndpoints()`

### 14. Practical Implementations
- GET API integration
- POST API integration
- PUT / PATCH API integration
- DELETE API integration
- Complete CRUD application
- Search and filtering
- Pagination implementation
- Authentication workflow
- Reusable API services

## 📂 Project Structure

```text
RTK-Query/
│
├── 01-Introduction/
├── 02-Setup-and-Configuration/
├── 03-Core-Concepts/
├── 04-Queries/
├── 05-Mutations/
├── 06-Loading-and-Error-Handling/
├── 07-Caching-and-Cache-Management/
├── 08-Refetching-and-Polling/
├── 09-Advanced-Query-Features/
├── 10-Cache-Updates/
├── 11-Authentication-and-Authorization/
├── 12-Pagination-and-Infinite-Queries/
├── 13-Custom-API-Configuration/
├── 14-Practical-Implementations/
│
└── README.md
```

*The structure may evolve as additional topics and practical implementations are added.*

## ⚙️ Installation

Install the required dependencies in your React project:

```bash
npm install @reduxjs/toolkit react-redux
```

Start your development server:

```bash
npm run dev
```

## 💡 Why RTK Query?

RTK Query simplifies server-state management by providing built-in capabilities such as:

- Automatic data fetching and caching.
- Generated React hooks.
- Cache invalidation and automatic refetching.
- Request lifecycle management.
- Loading and error state handling.
- Optimistic cache updates.
- Reduced boilerplate for API integration.

## 📖 Learning Approach

Each topic is organized to support practical learning:

1. Concept explanation.
2. Syntax and configuration.
3. Important properties and methods.
4. Code examples.
5. Practical implementation.
6. Common use cases and scenarios.

## 🔗 Official Resources

- [RTK Query Documentation](https://redux-toolkit.js.org/rtk-query/overview)
- [Redux Toolkit Documentation](https://redux-toolkit.js.org/)
- [React Documentation](https://react.dev/)
- [Vite Documentation](https://vite.dev/)

## 🚀 Future Scope

- Advanced RTK Query patterns.
- Real-world REST API integrations.
- TypeScript-based implementations.
- Reusable API architecture.
- Performance optimization.
- Production-level project examples.

## 👨‍💻 Author

**Amol Pawar**

Frontend Developer | React.js | JavaScript | TypeScript | Redux Toolkit

- GitHub: [@amolpawar24](https://github.com/amolpawar24)
- Portfolio: [amolpawar.vercel.app](https://amolpawar.vercel.app/)

---

⭐ If you find this repository helpful, consider giving it a star!