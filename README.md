# To-Do List Application

A modern, responsive to-do list application with local storage functionality. Keep track of your tasks with an intuitive interface.

## Features

✅ **Add Tasks** - Quickly add new tasks to your list
✅ **Mark Complete** - Check off completed tasks
✅ **Delete Tasks** - Remove individual tasks
✅ **Filter Tasks** - View all, active, or completed tasks
✅ **Clear Completed** - Remove all completed tasks at once
✅ **Local Storage** - Automatically saves your tasks to browser storage
✅ **Responsive Design** - Works on desktop, tablet, and mobile devices
✅ **Task Counter** - See how many active tasks remain

## How to Use

1. **Open the Application** - Open `index.html` in your web browser
2. **Add a Task** - Type in the input field and click "Add Task" or press Enter
3. **Complete a Task** - Click the checkbox next to a task to mark it complete
4. **Delete a Task** - Click the "Delete" button to remove a task
5. **Filter Tasks** - Use the filter buttons to view All, Active, or Completed tasks
6. **Clear Completed** - Click "Clear Completed" to remove all finished tasks

## Data Persistence

Your tasks are automatically saved to your browser's local storage. This means:
- Tasks persist even after closing the browser
- Each browser and device stores its own tasks
- Clearing browser data will remove your tasks
- No account or server required

## File Structure

```
├── index.html      # Main HTML file with structure
├── styles.css      # Styling and responsive design
├── script.js       # Application logic and local storage
└── README.md       # This file
```

## Technology Stack

- **HTML5** - Structure
- **CSS3** - Styling with gradients and animations
- **JavaScript (ES6+)** - Application logic
- **Local Storage API** - Data persistence

## Browser Compatibility

Works on all modern browsers that support:
- ES6 JavaScript
- Local Storage API
- CSS Flexbox

## Features Explanation

### Local Storage
The application uses the browser's Local Storage API to persist tasks:
- Automatically saves when a task is added, modified, or deleted
- Data stored under the key `todos_app`
- Retrieves data on page load

### Task Object Structure
```javascript
{
    id: timestamp,              // Unique identifier
    text: string,               // Task description
    completed: boolean,         // Completion status
    createdAt: ISO string      // Creation timestamp
}
```

### Class-Based Architecture
The application uses an object-oriented approach with a `TodoApp` class that handles:
- Initialization
- Event listeners
- Task management (add, delete, toggle)
- Filtering
- Local storage operations
- Rendering

## Future Enhancements

- Due dates and reminders
- Categories and tags
- Priority levels
- Drag and drop reordering
- Dark mode
- Sync across devices
- Cloud backup

## License

Open source - feel free to use and modify!
