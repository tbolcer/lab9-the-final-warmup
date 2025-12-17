# Lab 9: The Final Warm-Up

A modern, interactive Todo application built with Lit web components, featuring a sleek UI, local storage persistence, and celebratory confetti animations.

## Features

- ✅ **Add Tasks**: Create new todo items with a clean input form
- ✅ **Toggle Completion**: Check/uncheck tasks with visual strikethrough feedback
- ✅ **Edit Tasks**: Double-click or use the edit button to modify task text
- ✅ **Delete Tasks**: Remove individual tasks with confirmation
- ✅ **Bulk Actions**: Clear all completed tasks or reset the entire list
- ✅ **Statistics**: View total, active, and completed task counts
- ✅ **Persistence**: Automatic saving to localStorage
- ✅ **Responsive Design**: Works on desktop and mobile devices
- ✅ **Confetti Celebration**: Enjoy confetti animation when completing tasks
- ✅ **Accessibility**: Proper ARIA labels and keyboard navigation

## Technologies Used

- **Lit**: Modern web components library for reactive UI
- **Vite**: Fast build tool and development server
- **Canvas Confetti**: Lightweight confetti animation library
- **ESLint & Prettier**: Code linting and formatting
- **Node.js**: JavaScript runtime for testing and tooling

## Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd lab9-the-final-warmup
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

## Usage

### Development

Start the development server:
```bash
npm run dev
```

Open [http://localhost:8080](http://localhost:8080) in your browser.

### Building

Create a production build:
```bash
npm run build
```

Preview the production build:
```bash
npm run preview
```

### Testing

Run the test suite:
```bash
npm test
```

### Linting

Check code quality:
```bash
npm run lint
```

Auto-fix linting issues:
```bash
npm run lint:fix
```

## Project Structure

```
src/
├── components/
│   ├── todo-app.js      # Main application component
│   ├── todo-form.js     # Task input form
│   ├── todo-item.js     # Individual task component
│   └── todo-list.js     # Task list container
├── models/
│   └── todo-model.js    # Business logic and state management
├── services/
│   └── storage-service.js # Local storage operations
├── index.html          # Main HTML file
└── styles.css          # Global styles
```

## Architecture

This application follows the **Model-View-Controller (MVC)** pattern:

- **Model** (`TodoModel`): Manages data and business logic
- **View** (Lit Components): Reactive UI components
- **Controller** (`TodoApp`): Coordinates between model and views

Key architectural decisions:
- **Observer Pattern**: Model notifies subscribers of state changes
- **Web Components**: Encapsulated, reusable UI components
- **Immutability**: State updates create new objects for reactivity
- **Event-Driven**: Components communicate via custom events

## Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature-name`
3. Make your changes and run tests: `npm test`
4. Lint your code: `npm run lint`
5. Commit your changes: `git commit -am 'Add feature'`
6. Push to the branch: `git push origin feature-name`
7. Submit a pull request

## License

MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Built as part of OOP coursework
- Inspired by modern todo applications
- Uses open-source libraries for enhanced functionality</content>
<parameter name="filePath">README.md