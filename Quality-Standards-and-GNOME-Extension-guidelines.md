### 1. Code Quality and Formatting
*   JavaScript code must be readable, reasonably structured, and use consistent indentation.
*   Code must not be minified or obfuscated.
*   When using TypeScript, the code must be transpiled into well-formatted JavaScript.
*   Contributors must maintain a maximum line length of 200 characters to ensure readability and avoid unnecessary horizontal scrolling within the EGO review UI.
*   Contributions should utilize modern features, such as ES6 classes and `async` / `await`.
*   Repetitive logic should be extracted into modular helper functions instead of copying and pasting identical code blocks.
*   Contributors must use the project's linter to check for logic and syntax errors prior to submitting a pull request.
*   Code must use clear variable and function names to remain self-explanatory. 
*   Comments explaining basic JavaScript syntax, translating code into natural language, or describing trivial operations are not allowed.

### 2. Extension Lifecycle Management
*   The extension must not create objects, connect signals, add main loop sources, or modify GNOME Shell before the `enable()` function is called.
*   The `enable()` function must be used to create objects, connect signals, and add main loop sources.
*   The `disable()` function must be used to cleanly remove any modifications made during `enable()`.
*   All objects or widgets created by the contributed code must be explicitly destroyed in the `disable()` function.
*   All signal connections established by the contributor must be explicitly disconnected in the `disable()` function.
*   Contributors must not use boolean flags, such as `this._destroyed` or `this._enabled`, to guard against race conditions or improper lifecycle calls.
*   Custom `destroy()` methods must be executed in a specific order: remove active timeouts and GLib sources, disconnect signal handlers, release child references, and finally call `super.destroy()`.

### 3. Architecture and Process Isolation
*   Contributions must extend or modify GNOME Shell behavior without attempting to replace entire applications.
*   Contributors must not include binary executables, external libraries, or package a GTK+ application/script inside the extension, as this compromises user security and EGO review processes.
*   Command-line spawning is strongly discouraged and must only be used if completely necessary. If spawned, processes must be executed carefully and exit cleanly.
*   Contributors should use D-Bus for communication with system services or external background processes to keep the main GNOME Shell process lightweight.
*   UI modules must be strictly separated based on their execution environment. Shared utility modules used by both `extension.js` and `prefs.js` must never import `St`, `Clutter`, `Gtk`, `Gdk`, or `Adw` libraries.

### 4. Error Handling and APIs
*   Unnecessary `try-catch` wrappers must be avoided for functions that do not throw errors during normal execution. 
*   Standard methods such as `destroy()`, `connect()`, and `disconnect()` do not throw unhandled exceptions and should not be wrapped.
*   Contributors must avoid redundant optional chaining (`?.()`) and function type checks (`=== 'function'`) for guaranteed methods and built-in APIs.

### 5. Contribution and Submission Guidelines
*   Contributors are responsible for thoroughly testing their code locally before opening a pull request to ensure it does not break GNOME Shell functionality. 
*   While project maintainers handle the long-term upkeep and EGO publication of the extension, contributors must ensure their submitted code is clean, modular, and easy for the core team to maintain in the future.
*   Contributions must respect the project's existing namespace and structure. Do not alter base GSettings Schema IDs (e.g., `org.gnome.shell.extensions...`), as these are strictly required for the maintainers to successfully publish the extension to EGO.