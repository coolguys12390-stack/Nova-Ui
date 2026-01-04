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
local NovaLib = loadstring(game:HttpGet('https://raw.githubusercontent.com/coolguys12390-stack/Nova-Ui-Setup/refs/heads/main/Nova'))()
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
MainTab:AddToggle({
    Name = "Infinite Jump",
    Default = false,
    Flag = "InfJump",
    Save = true,
    Callback = function(v) print("InfJump:", v) end
})
```



## Create a Slider

```lua
MainTab:AddSlider({
    Name = "WalkSpeed",
    Min = 16,
    Max = 300,
    Default = 16,
    Increment = 1,
    Flag = "WalkSpeed",
    Save = true,
    Callback = function(v)
        game.Players.LocalPlayer.Character.Humanoid.WalkSpeed = v
    end
})

```



## Create a Dropdown

```lua
MainTab:AddDropdown({
    Name = "Select Team",
    Options = {"Red", "Blue", "Auto"},
    Default = "Auto",
    Flag = "TeamChoice"
})
```



## Create a Keybind

```lua
MainTab:AddKeybind({
    Name = "Toggle GUI",
    Default = Enum.KeyCode.RightControl
})
```



## Create a Button

```lua
MainTab:AddButton({
    Name = "Instant Win",
    Callback = function()
        OrionLib:MakeNotification({
            Name = "Success",
            Content = "You won the game!",
            Time = 5
        })
    end
})
```



## Create a Text Label

```lua
MainTab:AddLabel("Made with Nova UI • 2026")
```
