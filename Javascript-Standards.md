The JavaScript files that are used by "The Bada Bing Casino" follow common standards across all files, these standards are as follows:

# Consistent Naming Conventions

- Use camelCase for regular variables (let and var) and function names (getButtonCells, placeBet).

- Use UPPER_CASE with underscores between words for constants (CHIP_IMAGES).

- Use PascalCase for class names/chat channels if the full names are applicable (HorseRaceChannel)

# Variable Types

- Use let for function/block specific variables, const for variables that shouldn't change/have consistent data and var for global access while keeping good global variable practice by avoiding unintended variable hoisting and overuse of global variables.

- Use Strict Equality (=== and !==) instead of loose equality (== and !=) when absolutely necessary (_in the instance of hovering over cells and chip selection in the roulette game_).

# Use Meaningful Variable Names

- Avoid single-letter or ambiguous variable names when used outside of loops to allow for easier understanding of what the variable is trying to accomplish from name only.

# Functions and Classes

- Each function is responsible for a single task, API call, and piece of logic. Each function contains comments for code which may require further explanation.

- Each JavaScript class handles it's specific portion of the application, the roulette and horse racing games have their own logic files, each chat channel has its own JavaScript file to handle appending and viewing chats, and starting chat channels upon loading.

# Error Handling

- Use try/catch blocks when handling API requests or potentially failing operations so that the application doesn't crash due to accessing missing UI components, invalid JSON, or requests with bad return codes.

# Event Listeners and Document Object Model (DOM) Manipulation

- Use addEventListener instead of inline event handlers (onclick) which handles modifying when music plays within the application or fixing placement of UI objects within the users browser.

- Avoid modifying innerHTML directly when possible and only do so on page start-up, or after very specific functions (bet/wager payout so user can see their balance in real time).

# Consistent Indentation & Spacing

- Use tabs for JavaScript indentation consistently.

- Maintain at least one blank line between functions for easier readability.

# Commenting & Documentation

- Use JSDoc-style comments (**/ & ***/) for larger sections of code which have more complex logic that may be explained with inline comments.

- Add inline comments (//) for simpler logic, smaller functions, variables, and statements which may need further clarification.
