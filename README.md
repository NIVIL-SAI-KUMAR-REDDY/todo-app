# To-Do List Application

A modern, fully-functional to-do list application with local storage functionality. Built with vanilla JavaScript, HTML, and CSS.

## Features

✅ **Add Tasks** - Quickly add new tasks to your to-do list
✅ **Mark Complete** - Check off tasks as you complete them
✅ **Delete Tasks** - Remove tasks you no longer need
✅ **Filter Options** - View All, Active, or Completed tasks
✅ **Local Storage** - All tasks are automatically saved to your browser
✅ **Task Counter** - See how many tasks are remaining
✅ **Clear Completed** - Bulk delete all completed tasks
✅ **Responsive Design** - Works perfectly on desktop and mobile devices
✅ **Beautiful UI** - Modern gradient design with smooth animations

## How to Use

### Getting Started
1. Open `index.html` in your web browser
2. Enter a task in the input field
3. Click "Add Task" or press Enter

### Managing Tasks
- **Mark as Complete** - Click the checkbox next to a task
- **Delete a Task** - Click the Delete button
- **Filter Tasks** - Use the All, Active, or Completed buttons to filter
- **Clear Completed** - Click "Clear Completed" to remove all finished tasks

### Data Persistence
- All your tasks are automatically saved to your browser's local storage
- Your tasks will remain even after closing and reopening the browser
- Each task stores:
  - Task ID (unique identifier)
  - Task text
  - Completion status
  - Creation timestamp

## File Structure

```
todo-app/
├── index.html       # HTML structure
├── style.css        # Styling and animations
├── script.js        # JavaScript functionality
└── README.md        # Documentation
```

## Features Explained

### Local Storage
- Tasks are stored in the browser's `localStorage` under the key `todoTasks`
- Data persists across browser sessions
- No server or database required

### Filtering System
- **All** - Shows all tasks (completed and active)
- **Active** - Shows only incomplete tasks
- **Completed** - Shows only completed tasks

### Task Counter
- Displays the number of active (incomplete) tasks remaining
- Updates automatically when tasks are completed or deleted

## Browser Compatibility
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Optional Features (in script.js)

### Export Tasks
Use `exportTodos()` to download all tasks as a JSON file

### Import Tasks
Use `importTodos(file)` to upload tasks from a JSON file

## XSS Protection
- All user input is sanitized using `escapeHtml()` function
- Prevents injection of malicious scripts

## Customization

### Change Color Scheme
Edit the gradient colors in `style.css`:
```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

### Modify Accent Colors
- Primary color: `#667eea`
- Danger/Delete color: `#ff6b6b`
- Success/Complete color: `#4caf50`
- Warning/Clear color: `#ff9800`

## Performance
- Lightweight and fast
- No external dependencies
- Optimized animations
- Efficient DOM updates

## Future Enhancements
- 🔄 Drag and drop to reorder tasks
- 🏷️ Add categories/tags
- ⏰ Add due dates and reminders
- 🌙 Dark mode
- ☁️ Cloud sync across devices
- 📊 Task statistics and analytics

## License
Free to use and modify

---

**Enjoy organizing your tasks! 🚀**