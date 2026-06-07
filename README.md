# dingi.modder
Yes, a mod menu

A BepInEx plugin for Gorilla Tag that provides a powerful mod menu UI system.

## Features

- 🎮 Intuitive mod menu UI with controller navigation
- ⚙️ Easy mod management and toggling
- 🎨 Clean and responsive interface
- 🔧 Simple API for mod developers to extend
- ⌨️ Customizable keybinds

## Installation

### Requirements
- Gorilla Tag (Steam VR)
- BepInEx 5.4+ ([Download](https://github.com/BepInEx/BepInEx/releases))
- .NET Framework 4.7.2+

### Setup

1. Install BepInEx to your Gorilla Tag directory
2. Download the latest `dingi.modder.dll` release
3. Place it in `Gorilla Tag/BepInEx/plugins/`
4. Launch the game

## Usage

- Press **Right Grip + Right Trigger** to toggle the menu
- Use **Right Joystick Up/Down** to navigate
- Press **Right Trigger** to select/toggle options
- Press **Left Grip + Left Trigger** to close menu

## Building from Source

### Prerequisites
- Visual Studio 2019+ or Visual Studio Code
- .NET Framework 4.7.2 Developer Pack
- Gorilla Tag game files (for assembly references)

### Build Steps

```bash
git clone https://github.com/dingicoder/dingi.modder.git
cd dingi.modder
dotnet build -c Release
