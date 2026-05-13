# IndexedDB Todo App

## Overview
This project is a browser-based Todo App built using IndexedDB for data persistence. The app stores todos in the browser database so they remain available across reloads and browser sessions.

## Why IndexedDB?
IndexedDB is a low-level client-side storage API for structured data, including objects and files. It is more powerful than `localStorage` and is well suited for apps that need:

- persistent data storage
- large amounts of data
- searchable and indexed records
- transactional updates
- structured objects with multiple fields

## IndexedDB vs LocalStorage

| Feature | IndexedDB | localStorage |
|---|---|---|
| Storage size | Hundreds of MBs (browser-dependent) | ~5MB | 
| Data type | Objects, arrays, binary blobs | Strings only | 
| Performance | Optimized for many records and queries | Not optimized for many records | 
| Querying | Indexes, cursors, object stores | No native querying | 
| Asynchronous | Yes | No | 
| Transaction support | Yes | No | 

### When to use IndexedDB
Use IndexedDB when your app requires more than simple key/value storage. It is ideal for offline apps, todo lists with categories, media, cache layers, and any client app with structured or large data.

### When localStorage is enough
Use `localStorage` only for very small amounts of string data, simple settings, or feature flags.

## App Features

This todo app demonstrates:

- creating and opening an IndexedDB database
- defining an object store called `todos`
- adding todo items with category, createdAt, and updatedAt fields
- querying todos by category through an index
- filtering todos by completion status and search text
- updating and deleting todos
- clearing all completed todos
- editing todo text and category

## Code explanation

### Database setup
The app opens IndexedDB using:

```js
const request = indexedDB.open("TodoDatabase", 1);
```

- `TodoDatabase` is the database name.
- `1` is the version number.

The `onupgradeneeded` event creates the `todos` object store and adds indexes:

```js
const store = db.createObjectStore("todos", { keyPath: "id", autoIncrement: true });
store.createIndex("by_category", "category", { unique: false });
store.createIndex("by_completed", "completed", { unique: false });
```

This stores each todo with a unique `id` and allows queries by `category` and `completed` status.

### Adding todos
`addTodo()` reads the todo text and category from the form, then stores a record:

```js
const request = objectStore.add({
  text,
  category,
  completed: false,
  createdAt: new Date().toISOString(),
  updatedAt: new Date().toISOString()
});
```

### Querying and filtering
`displayTodos()` loads todos from IndexedDB and applies filters:

- category using the `by_category` index
- status filter to show active or completed items
- search term matching on todo text

This shows how IndexedDB can return a subset of records efficiently.

### Updating todos
`toggleTodo(id)` and `editTodo(id)` retrieve a todo by its `id`, modify fields, and save it back with `put()`.

### Deleting and clearing completed todos
- `deleteTodo(id)` removes a single record.
- `clearCompleted()` uses a cursor to delete all completed records in a transaction.

## How to use

1. Open `index.html` in a browser that supports IndexedDB.
2. Add a todo with a category.
3. Filter by category or status.
4. Edit or delete items as needed.

## Notes

- IndexedDB operations are asynchronous, so the app uses event callbacks like `onsuccess` and `onerror`.
- The app stores structured todo objects, not just strings.
- The category index improves the app by allowing category filtering without scanning the entire store.

