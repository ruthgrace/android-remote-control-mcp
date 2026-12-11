# System actions

These seven tools press the system buttons, open the system panels and lock the device through the accessibility service's global actions, so they work the same in every app, take no arguments and return a short confirmation without the untrusted content warning.

| Tool | What it does | Result text |
|---|---|---|
| `android_press_back` | Presses the back button | `Back button press executed successfully` |
| `android_press_home` | Goes to the home screen | `Home button press executed successfully` |
| `android_press_recents` | Opens the recent apps screen | `Recents button press executed successfully` |
| `android_open_notifications` | Pulls down the notification shade | `Open notifications executed successfully` |
| `android_open_quick_settings` | Opens the quick settings panel | `Open quick settings executed successfully` |
| `android_lock_screen` | Locks the device and turns the display off | `Lock screen executed successfully` |
| `android_dismiss_keyboard` | Closes the on-screen keyboard when one is open | `Keyboard dismissed`, or `No keyboard was open` |

Every one of them is called with an empty arguments object, and every one of them fails with a permission denied error when the accessibility service is not enabled, or with an action failed error when Android does not carry out the action.

```json
{}
```

`android_lock_screen` puts the phone to sleep and locks it, so the display turns off within a couple of seconds, and when a screen lock is set the lock screen is up the next time the display turns on, while with none the phone only sleeps. The tools that read the screen or act on it then see the lock screen or the sleeping display instead of the apps until the phone is woken, and unlocked when a screen lock is set, while the tools that do not use the screen, such as the file and notification tools, keep working. Calling it on a phone that is already locked leaves it locked.

`android_dismiss_keyboard` does nothing when no keyboard is visible, so it never takes the user back the way `android_press_back` would, which makes it the safe way to reveal buttons or fields that the keyboard covers after typing.
