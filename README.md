# Ashura.LIB
made my own first ui lib gng Discord: iiv.exe feel free to edit sources just give credit code is half coded half ai but optimized
```
-- ===========================================================================
-- Ashura.Lib v8.0 - Example Usage & Complete API Reference
-- ===========================================================================
-- How to load the Library:
--   Option 1 (Roblox Studio ModuleScript named "AshuraLib"):
--     local Library = require(script.Parent:WaitForChild("AshuraLib"))
--
--   Option 2 (Remote link / raw GitHub URL):
--     local Library = loadstring(game:HttpGet("https://raw.githubusercontent.com/ZqyC/Ashura.LIB/refs/heads/main/Ashura%20Lib"))()
-- ===========================================================================

local Library = loadstring(game:HttpGet("https://raw.githubusercontent.com/ZqyC/Ashura.LIB/refs/heads/main/Ashura%20Lib"))()

-- Create the main window
local Window = Library.CreateWindow({
	Title = "Ashura.Lib",
	Build = "v8.0",
	Size = Vector2.new(604, 448),
	ToggleKey = Enum.KeyCode.RightControl,
	Startup = {
		Enabled = true,       -- set false to skip login/loader/intro completely
		Username = "IIV",
		Password = "123",
		SkipLogin = false,
		SkipQuickLoad = false,
		SkipLoader = false,
		SkipIntro = false,
	},
})

-- ---------------------------------------------------------------------------
-- 1. Tabs
-- Available icon kinds: "aim", "visuals", "lines", "gear"
-- ---------------------------------------------------------------------------
local MainTab     = Window:AddTab("Main", "aim")
local VisualsTab  = Window:AddTab("Visuals", "visuals")
local MiscTab     = Window:AddTab("Misc", "lines")

-- Calling AddSettingsTab() OR AddTab("Settings", "gear") automatically
-- populates ALL built-in Settings options (Session Info, Configuration, Menu,
-- Background Visuals, Theming, Theme Config, Intro Customization, UI Settings).
local SettingsTab = Window:AddSettingsTab()

-- ---------------------------------------------------------------------------
-- 2. Main Tab - Left Section (All Core Controls)
-- ---------------------------------------------------------------------------
local S1 = MainTab:AddSection("General", "Left")

-- Dropdown (searchable or plain)
S1:AddDropdown({
	Flag = "easing_style",
	Text = "Easing Style",
	Options = { "Linear", "Sine", "Quad", "Cubic", "Quart", "Quint", "Exponential", "Circular" },
	Default = "Cubic",
	Searchable = true,
	Callback = function(val)
		Window.Log("Dropdown changed: " .. tostring(val), "info")
	end,
})

-- Slider
S1:AddSlider({
	Flag = "strength",
	Text = "Strength",
	Min = 0,
	Max = 100,
	Default = 65,
	Step = 1,
	Suffix = "%",
	Tooltip = "Adjusts primary response intensity with smooth animated scaling.",
	Callback = function(val)
		Window.Log("Slider: " .. tostring(val), "info")
	end,
})

-- Button
S1:AddButton({
	Text = "Test Action",
	Tooltip = "Fires a demo callback with sheen hover and click particles.",
	Callback = function()
		Window.Log("Test Action clicked", "accent")
	end,
})

-- Textbox / Input
S1:AddInput({
	Flag = "custom_text",
	Text = "Custom Text",
	Placeholder = "Type here...",
	Callback = function(val)
		Window.Log("Textbox: " .. tostring(val), "info")
	end,
})

-- Keybind ONLY (left-click badge to rebind; right-click for Hold / Toggle / Always On)
S1:AddKeybind({
	Flag = "kb_mode_only",
	Text = "Keybind",
	ShowCheckbox = false,
	DefaultKey = Enum.KeyCode.M,
	Mode = "toggle",
	Tooltip = "Left-click key to bind; right-click for Hold / Toggle / Always On menu.",
	Callback = function(on)
		Window.Log("Keybind active: " .. tostring(on), "info")
	end,
})

-- Enable/Disable Toggle + Keybind (checkbox + right-side badge + right-click mode menu)
S1:AddKeybind({
	Flag = "kb_toggle_mode",
	Text = "Toggle + Keybind",
	ShowCheckbox = true,
	Default = false,
	DefaultKey = Enum.KeyCode.G,
	Mode = "toggle",
	Tooltip = "Checkbox enables/disables; left-click key to bind; right-click for Hold / Toggle / Always On menu.",
	Callback = function(on)
		Window.Log("Toggle + Keybind active: " .. tostring(on), "info")
	end,
})

-- Side-by-side Button Row + Notifications (auto-logged into Ashura Console)
S1:AddButtonRow({
	{ Text = "Short Notification", Callback = function()
		Window.NotifyShort("Notification test")
	end },
	{ Text = "Long Notification", Callback = function()
		Window.NotifyLong("Long Message", "Notifications hug their text and wrap onto the next line once they get wider than the maximum width")
	end },
})

S1:AddButtonRow({
	{ Text = "Reset", Callback = function() Window.Log("Reset clicked", "warn") end },
	{ Text = "Apply", Callback = function() Window.Log("Apply clicked", "accent") end },
})

-- Toggle + Inline Color Picker
S1:AddToggleColor({
	Flag = "highlight_color",
	Text = "Highlight + Color",
	Default = true,
	Color = Color3.fromRGB(86, 164, 248),
	Callback = function(on, col)
		Window.Log("Highlight: " .. tostring(on), "info")
	end,
})

-- Toggle + Inline Text/Numeric Input
S1:AddToggleInput({
	Flag = "fov_value",
	Text = "FOV Value",
	Default = false,
	Value = 120,
	Numeric = true,
	Min = 10,
	Max = 500,
	Tooltip = "Toggle on/off and type a number, then press Enter.",
	Callback = function(on, val)
		Window.Log("FOV: " .. tostring(on) .. " / " .. tostring(val), "info")
	end,
})

-- Multi-swatch Color Picker
S1:AddColorPicker({
	Flag = "palette_color",
	Text = "Palette (+ Multi)",
	Default = Color3.fromRGB(86, 164, 248),
	Multi = true,
})

-- ---------------------------------------------------------------------------
-- 3. Main Tab - Right Section (Sub-Tabs, Toggle, Graph Editor, Multi List)
-- ---------------------------------------------------------------------------
local S2 = MainTab:AddSection("Smoothing", "Right")
local sub = S2:AddSubTabs({ "Curve", "Flags" })

sub.Curve:AddToggle({
	Flag = "smooth_enabled",
	Text = "Enabled",
	Default = true,
	Tooltip = "Enables curve smoothing interpolation.",
})
sub.Curve:AddSlider({
	Flag = "smooth_pct",
	Text = "Smoothing",
	Min = 0,
	Max = 100,
	Default = 80,
	Step = 1,
	Suffix = "%",
})
sub.Curve:AddGraph({ Text = "Curve Editor", Dots = 5 })

sub.Flags:AddList({
	Flag = "smooth_flags",
	Text = "Flags (Multi)",
	Options = { "option1", "option2", "option3", "option4", "option5", "option6", "option7" },
	Multi = true,
	Searchable = true,
	Height = 132,
})

-- ---------------------------------------------------------------------------
-- 4. Visuals Tab (auto-opens Character Preview when selected)
-- ---------------------------------------------------------------------------
local V1 = VisualsTab:AddSection("Display", "Left")
V1:AddToggleColor({ Flag = "esp_box", Text = "Box ESP", Default = false, Color = Color3.fromRGB(240, 96, 128) })
V1:AddToggleColor({ Flag = "esp_tracers", Text = "Tracers", Default = true, Color = Color3.fromRGB(86, 164, 248), Tooltip = "Click the color swatch to open animated color modes like Rainbow & Flash." })
V1:AddColorPicker({ Flag = "chams_combo", Text = "Chams Combo", Default = Color3.fromRGB(164, 112, 255), Multi = true })
V1:AddSlider({ Flag = "esp_opacity", Text = "Opacity", Min = 0, Max = 100, Default = 80, Step = 1, Suffix = "%" })
V1:AddLabel("Character Preview opens top-left. Drag on the viewport to freely orbit, scroll or drag Zoom to adjust distance.")

-- ---------------------------------------------------------------------------
-- 5. Misc Tab (Searchable & Multi-Select Lists)
-- ---------------------------------------------------------------------------
local M1 = MiscTab:AddSection("List (Search)", "Left")
M1:AddList({
	Flag = "misc_search_list",
	Options = { "option1", "option2", "option3", "option4", "option5", "option6", "option7", "option8", "option9", "option10" },
	Searchable = true,
	Height = 140,
})

local M2 = MiscTab:AddSection("List (Multi)", "Right")
M2:AddList({
	Flag = "misc_multi_list",
	Options = { "alpha", "beta", "gamma", "delta", "epsilon" },
	Multi = true,
	Height = 110,
})

-- ---------------------------------------------------------------------------
-- 6. Useful Window API Helpers (uncomment to call anywhere in your script)
-- ---------------------------------------------------------------------------
-- Window.NotifyShort("Short toast")
-- Window.NotifyLong("Title", "Long wrapping toast body text")
-- Window.Log("Custom log line", "info")       -- kinds: "info", "warn", "error", "notify", "accent"
-- Window.SetConsoleVisible(true)
-- Window.SetPlayerListVisible(true)
-- Window.SetKeybindListVisible(true)
-- Window.SetWatermarkVisible(true)
-- Window.SetWatermarkRole("Custom Name")
-- Window.SetBacktrack(true)
-- Window.ReplayIntro()
-- Window.SetToggleKey(Enum.KeyCode.Insert)
-- Window:Destroy()

