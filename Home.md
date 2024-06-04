# Hatch & Grind
A Pet Simulator 99 macro for Windows.

## Functionality
This macro hatches the best egg, grinds the last zone, and completes related tasks:
- Enables your AutoHatch preferences.
- Eats fruit as often as you want.
- Claims free gifts.
- Drops flags in the last zone.
- Drop sprinklers in the last zone.
- Uses your ultimate in the last zone.
- Hatches your best egg.

# 🛠️ Installation

## AutoHotKey
Download AutoHotKey 2.0 from https://www.autohotkey.com/ and install it.

## Macro
1. Download the macro's zip file.
2. Unzip the downloaded file.
3. Remove the zip file after extraction.

# 🖥️ System, Client, & Game Requirements

## Computer
| Setting | Requirement | How To Change |
| --- | --- | --- |
| Display Resolution | 1920x1080 | <kbd>Windows</kbd>+<kbd>I</kbd> > `Home` > `Display` |
| Scale | 100% | <kbd>Windows</kbd>+<kbd>I</kbd> > `Home` > `Display` |
| Keyboard | QWERTY | <kbd>Windows</kbd>+<kbd>I</kbd> > `Time & language` > `Language & region` |
| Language | English | <kbd>Windows</kbd>+<kbd>I</kbd> > `Time & language` > `Language & region` |

## Roblox
| Setting | Requirement | How To Change |
| --- | --- | --- |
| Roblox Version | Web (not Microsoft Store) | https://www.roblox.com/ |
| Camera Mode | Classic | <kbd>Escape</kbd> > `Settings` |
| Movement Mode | Default | <kbd>Escape</kbd> > `Settings` |
| Action Mode | Priority | `Settings icon` > `Action Menu` |
| Vibrations | Off | `Settings icon` > `Action Menu` |

## Pet Simulator 99
Ensure all worlds and zones are unlocked.

# 🍎 Item Requirements

## Items Required
The following are recommended for the macro.
- Auto Farm Gamepass

## Items Recommended
The following are recommended for the macro.
- Super Magnet Enchant

# ▶️ Running the Macro

## Loading the Macro
1. Navigate to the folder where you extracted the zip file.
2. Double-click the `ahk` file. This will initiate the macro and display the user interface.

# 🕹️ Using the Macro

## Regular Use
1. Load Pet Simulator 99.
2. Navigate to the last world.
3. Run the macro.

> [!NOTE]  
> Do not rotate the camera. It can be zoomed in and out but any rotation will cause any movement to certain areas to fail.

# ⌨️ Hot Keys
| Key | Function |
| --- | --- |
| <kbd>F5</kbd> | Exit the macro. |
| <kbd>F8</kbd> | Pause the macro. |

> [!NOTE]  
>  These shortcuts are configurable in the `Settings.ini` file.

# 🗔 User Interface

| Control | Type | Description |
| --- | --- | --- |
| Pause | Button | Pauses the macro |
| Help | Button | Displays the README.txt file |
| Refresh | Button | Manually refreshes the quest list |
| Reconnect | Button | Initiates a reconnection |
| Default Font | Button | Reinstates the default Roblox font (requires changing worlds or restarting Roblox to take effect) |

# ⚙️ User Configuration

## Basic Configuration
Basic configuration is completed in the `Settings\Settings.ini` file. Any changes made to this file take effect immediately.

## Advanced Configuration
Advanced configuration is completed using the following `ahk` files. The macro must be restarted for any of these changes to take effect.
| File | Description |
| --- | --- |
| `Lib\Quests.ahk` | Contains individual quest priorities (a priority of 0 disables a quest). |
| `Lib\Movement.ahk` | Contains paths to different areas (e.g., VIP, best egg). |
| `Lib\Coords.ahk` | Contains coordinate locations for PS99 controls. |
| `Lib\Delays.ahk` | Contains delay times between different in-game actions (e.g., after closing the Inventory menu). |

# ⚠️ Known Issues

### Supercomputer!
> [!IMPORTANT]
> When performing automated conversions with calculated angles under 10°, the macro initiates at a 2.5° angle and increments as needed. However, there is an issue where 2.5° selections are occasionally misinterpreted as approximately 90°, resulting in significantly more pets being converted than required.