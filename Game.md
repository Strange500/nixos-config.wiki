# 🎮 Game Module

> Gaming configuration module for NixOS with Steam, VR support, and performance optimizations

---

## 📋 Overview

The Game module provides a comprehensive gaming setup for NixOS systems, including Steam integration, VR support, and performance enhancements. It's conditionally enabled through the `config.qgroget.nixos.gaming` option.

**Module Path**: `modules/game/game.nix`

---

## ✨ Features

### 🎯 **Core Gaming**
- **Steam**: Full Steam client with GameScope session support
- **GameMode**: Automatic performance optimizations for games
- **AppImage Support**: Run AppImage games and applications
- **Proton Tools**: Enhanced Windows game compatibility

### 🥽 **VR Support** *(Optional)*
- **OpenComposite**: OpenXR runtime for VR applications  
- **WLX Overlay**: Desktop overlay for VR environments
- **WiVRn**: Wireless VR streaming service
- **Monado**: OpenXR runtime with hand tracking

### 🎨 **RGB & Hardware**
- **OpenRGB**: RGB lighting control with all plugins
- **AMD GPU Support**: Optimized AMD graphics drivers
- **32-bit Graphics**: Support for older games requiring 32-bit libraries

---

## ⚙️ Configuration

### 🔧 **Enable Gaming Module**
```nix
{
  qgroget.nixos.gaming = true;  # Enable gaming features
  qgroget.nixos.vr = true;      # Enable VR features (optional)
}
```
## 📦 Installed Packages

### 🎮 **Always Installed**
- **`protontricks`** - Manage Proton prefixes and Windows games
- **`steam-rom-manager`** - Add non-Steam games to Steam library

### 🥽 **VR Packages** *(when VR enabled)*
- **`opencomposite`** - OpenXR to OpenVR translation layer
- **`wlx-overlay-s`** - Desktop overlay for VR environments

<div align="center">

*Part of Strange500's NixOS Configuration*

[[🏠 Back to Home](#)](Home) • [[🧩 All Modules](#)](Modules)

</div>