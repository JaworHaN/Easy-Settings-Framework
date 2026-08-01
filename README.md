# Easy Settings Framework

Easy Settings Framework is a logic-only settings system for Unreal Engine 5. It helps you create, apply, save, load, cancel, and reset both ready-to-use graphics settings and fully custom game settings.

The framework provides a C++ runtime core, Blueprint-accessible nodes, automatic persistence, and an editor manager for creating custom Setting Blueprints. You keep full control over your user interface and game-specific behavior.

## Purpose

The plugin removes the repetitive work behind a settings system. Define a setting once, connect it to your game logic, and use the provided Blueprint nodes to manage its value from any menu or gameplay system.

## Top Features

- Ready-to-use display and graphics settings
- Custom Boolean, Integer, Float, and String settings
- Automatic startup, saving, and loading
- Pending, Applied, and Default value states
- Immediate and On Apply workflows
- Apply, Cancel, Reset, Confirm, and Revert operations
- Blueprint and C++ access
- Editor-integrated Easy Settings Manager
- Full source code

## Installation

### Fab Installation

Install the plugin through Fab or the Epic Games Launcher, enable **Easy Settings Framework** in the Plugins window, and restart the editor if requested.

### Manual Installation

Copy the plugin into:

```text
YourProject/Plugins/EasySettingsFramework
```

Regenerate the project files if required, compile the Editor target, and enable the plugin.

## Quick Start

### Use a Ready-to-Use Setting

1. Open **Project Settings > Plugins > Easy Settings Framework** and keep automatic built-in registration enabled.
2. Add a matching `Set` node, such as `Set Integer Setting` or `Set Bool Setting`.
3. Select a Setting ID from the dropdown and provide the new value.
4. For **On Apply** settings, call `Apply Setting` or `Apply All Pending Settings`.
5. Read the value with the matching `Get Pending` or `Get Applied` node.

### Create a Custom Setting

1. Open **Tools > Easy Settings Manager**.
2. Choose the Blueprint folder and Settings Collection.
3. Enter the Setting ID, display information, value type, default value, and behavior.
4. Click **Create, Register and Open Setting Blueprint**.
5. If the value must affect another game system, override the `Apply Value` function matching the selected value type.
6. Use the standard `Set`, `Get`, `Apply`, and `Save` nodes in your project.

## Easy Settings Manager

The Easy Settings Manager creates and registers custom Setting Blueprints without requiring manual asset setup.

### Available Settings

Lists all ready-to-use and custom settings. The information button shows the setting type, default value, behavior, and supported values when available.

### Create Blueprint Setting

Configures the Blueprint name, folder, collection, Setting ID, display information, value type, Apply Mode, default value, saving behavior, and loaded-value behavior.

If no collection is selected, the manager can create one in the chosen Blueprint folder and assign it as the project's default collection.

## Core Concepts

### Setting ID

A unique identifier used by every `Set`, `Get`, `Apply`, `Cancel`, and `Reset` node. Setting ID pins provide a dropdown containing registered built-in and custom IDs.

### Value Types

Custom settings can use:

- Boolean
- Integer
- Float
- String

### Apply Modes

**Immediate** applies the new value directly from the `Set` node.

**On Apply** stores the value as Pending until `Apply Setting` or `Apply All Pending Settings` is called.

### Value States

**Pending** is the latest requested value.

**Applied** is the value currently accepted by the game.

**Default** is the value used when a setting is initialized or reset.

### Automatic Persistence

Saved settings are stored through the framework's SaveGame system. Values can be loaded and applied automatically when the Game Instance subsystem starts.

## Ready-to-Use Graphics Settings

The following settings are available without creating custom Setting Blueprints:

- Resolution
- Window Mode
- VSync
- Frame Rate Limit
- Overall Graphics Quality
- View Distance Quality
- Anti-Aliasing Quality
- Shadow Quality
- Post Process Quality
- Texture Quality
- Effects Quality
- Foliage Quality
- Shading Quality

Supported values for these settings are shown in the Easy Settings Manager information tooltips.

## Blueprint Node Groups

### Setup and Registration

Access the subsystem, initialize a Settings Collection, or register built-in and custom setting classes.

Main nodes include:

- `Get Easy Settings Subsystem`
- `Initialize Settings Collection`
- `Register Built-In Settings`
- `Register Setting Class`

### Set and Get Values

Boolean, Integer, Float, and String settings each provide:

- `Set` nodes
- `Get Pending` nodes
- `Get Applied` nodes

The subsystem also provides access to Default values.

### Apply, Cancel, and Reset

Manage one setting or all pending settings:

- `Apply Setting`
- `Apply All Pending Settings`
- `Cancel Setting`
- `Cancel All Pending Settings`
- `Reset Setting To Default`
- `Reset All Settings To Defaults`

### Save and Load

Use the subsystem to configure the save slot and control persistence:

- `Set Save Slot`
- `Save Settings`
- `Load Settings`

### State and Display

Check for pending changes and safely manage resolution or window-mode changes:

- `Has Pending Settings`
- `Has Pending Change`
- `Confirm Display Settings`
- `Revert Display Settings`

### Events

React to framework activity through:

- `On Setting Updated`
- `On Settings Applied`
- `On Settings Loaded`

## Custom Setting Blueprints

The preconfigured properties define the setting's identity, display information, value type, default value, Apply Mode, saving behavior, and loaded-value behavior.

You normally only need to override the `Apply Value` function matching the selected type. Use its incoming value to update your game system and return `true` when the operation succeeds.

Additional overrides can provide dynamic default values or run initialization logic when the setting is registered. A separate Blueprint variable is not required for framework-managed value storage.

## Project Settings

Open **Project Settings > Plugins > Easy Settings Framework** to configure:

- Automatic built-in setting registration
- The default custom Settings Collection
- Applying loaded values during startup
- Detected or explicit built-in defaults
- Save slot name and user index
- Deferred save delay for Immediate settings

## Important Notes

- The plugin does not include a prebuilt settings menu or UI widgets.
- Connect the framework to your own UMG interface or existing settings menu.
- Integer and Float settings are not globally clamped or stepped by the framework.
- Validate custom numeric ranges in your widget or `Apply Value` logic when needed.
- Labels for custom Integer choices are owned by your game's UI.
- The current plugin descriptor targets Win64.

## Code Modules

- `EasySettingsFramework` - Runtime
- `EasySettingsFrameworkEditor` - Editor Only

## Basic Workflow

```text
Choose a Setting ID
        |
        v
Set the desired value
        |
        v
Apply immediately or keep it Pending
        |
        v
Apply, save, and read the Applied value
```

Build your own interface, define your custom behavior, and let Easy Settings Framework manage the setting state and persistence.
