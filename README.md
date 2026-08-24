# HotkeyViewTemplate
For Revit, context aware replacement for the VV hotkey. Opens whichever dialog actually controls visibility for the active view.

## Setup

1. Go to Keyboard Shortcuts window by pressing “KS” or by going to View panel > User Interface > Keyboard Shortcuts
2. Search Visibility/Graphics and **Remove** “VV” Shortcut
3. Search Hotkey View Template and **Assign** “VV” Shortcut
4. New “VV” shortcut is ready to use

⚠️Important⚠️:

- When run this tool will generate **2 or 3** actions on the Undo/Redo⚠️
    - 👉**So if you want to go back (Undo)**: Remember to manually Undo 2/3 actions when you want to go back on your changes after using this tool⚠️
    - Actions listed:
        - “**Add (Active) Prefix**” is added before opening **Manage View Templates**⚠️
        - “**Visibility Graphics**” is added when changes to the **View Template** are incorporated⚠️
        - **“Remove (Active) Prefix**” is added after closing **Manage View Templates**⚠️

### ⚠️Make sure you understand these issues before setting up the button⚠️<img width="1305" height="417" alt="Untitled" src="https://github.com/user-attachments/assets/4d8ec398-5c7c-457c-a128-12aa736e9419" />
