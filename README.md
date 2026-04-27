# Build-a-User-Configuration-Manager
A simple Python-based User Configuration Manager that allows adding, updating, deleting, and viewing user settings using dictionary operations with case normalization and formatted output.

# User Configuration Manager (Python)

A simple Python project that manages user settings such as theme, language, and notifications using dictionary-based operations.

## Overview

This project demonstrates basic data structure manipulation in Python by implementing a user configuration system. It allows users to add, update, delete, and view settings in a structured and case-insensitive way.

## Features

- Add new user settings
- Update existing settings
- Delete settings safely
- View all current settings in a formatted style
- Automatic lowercase normalization for consistency

## Functions

### add_setting(settings, pair)
Adds a new setting if it does not already exist.

### update_setting(settings, pair)
Updates the value of an existing setting.

### delete_setting(settings, key)
Deletes a setting if it exists.

### view_settings(settings)
Displays all settings in a readable format.

## Example Usage

```python
test_settings = {
    "theme": "dark",
    "language": "english",
    "notifications": "enabled"
}

print(add_setting(test_settings, ("volume", "high")))
print(update_setting(test_settings, ("theme", "light")))
print(delete_setting(test_settings, "language"))
print(view_settings(test_settings))
