The JavaScript files that are used by "The Bada Bing Casino" follow common standards across all files, these standards are as follows:

# Consistent Naming Conventions

- Use camelCase for regular variables (let and var) and function names (getButtonCells, placeBet).

- Use UPPER_CASE for constants (CHIP_IMAGES).

- Use PascalCase for class names/chat channels if the full names are applicable (HorseRaceChannel)

# Avoid Global Variables

- Use let and const more than var (_still some var use_) to avoid unintended variable hoisting and bad global variable practice.

# Use Meaningful Variable Names

- Avoid single-letter or ambiguous variable names (e.g., num, i, len should be more descriptive).

# Split Functions and Classes

- Each function is responsible for a single task, API call, and piece of logic. Each function contains comments for code which may require further explanation.

# Error Handling

- Use try/catch blocks when handling API requests or potentially failing operations so that the application doesn't crash due to accessing missing UI components, invalid JSON, or requests with bad return codes.

# Event Listeners and DOM Manipulation

- Use addEventListener instead of inline event handlers (onclick) which handles modifying when music plays within the application or fixing placement of UI objects within the users browser.

- Avoid modifying innerHTML directly when possible and only do so on page start-up, or after very specific functions (bet/wager payout so user can see their balance in real time).

# Consistent Indentation & Spacing

- Use tabs for JavaScript indentation consistently.

- Maintain one blank line between functions for readability.

# Commenting & Documentation

- Use JSDoc-style comments (**/ & ***/)for larger sections of code which have more complex logic.

- Add inline comments (//) for simpler logic and smaller functions.
