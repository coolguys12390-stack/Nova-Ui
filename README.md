# Nova UI Library
Modern, clean, Orion-inspired UI Library for Roblox exploits (2026)

## Features
- Dark/Neon theme
- Window, Tabs, Sections
- Button, Toggle, Slider, Dropdown, Keybind, Colorpicker
- Flags system (`Library.Flags.flagName.Value`)
- Config saving (`SaveConfig = true`)
- Notifications

## Loading / Booting the library

```lua
local NovaLib = loadstring(game:HttpGet("https://raw.githubusercontent.com/YOUR_USERNAME/YOUR_REPO/main/source.lua"))()
```



## Make a Window

```lua
local Window = OrionLib:MakeWindow({
    Name = "My Exploit Hub",
    SaveConfig = true,
    ConfigFolder = "MyHub"
})
```



## Create a Tab

```lua
local MainTab = Window:MakeTab({Name = "Main"})
```



## Create a Section

```lua
MainTab:AddSection({Name = "Combat"})
```



## Create a Togle

```lua
MainTab:AddSection({Name = "Combat"})
```
