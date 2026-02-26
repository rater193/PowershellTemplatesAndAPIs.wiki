# PowerShell WPF UI Framework (PS 5.1)
A lightweight, scriptable WPF UI system for building dynamic windows, menus, dashboards, and “screen/page” style apps in **Windows PowerShell 5.1**.

This document is written to be used as a `README.md` (or `docs/README.md`) for GitHub Pages.

---

## Quick Start

```powershell
# Load the framework (if you placed it in pswindow.ps1)
. "$PSScriptRoot\pswindow.ps1"

$window = New-PSWindow
$window.Settings.Title = "My App"
$window.Settings.Width = 800
$window.Settings.Height = 500

$main = $window.AddPage("Main")
$main.AddText(20,20,300,30,"Hello world") | Out-Null

$window.ShowPage("Main")
$window.Show()
```

---

## Concepts

### PSWindow
The root window that owns:
- A WPF `Window`
- A root `Canvas`
- A frame loop (dispatcher timer)
- A pages registry

Create a window with:

```powershell
$window = New-PSWindow
```

### PSUIElement
A wrapper around a WPF container `Canvas` that can:
- render/contain a visual child (button, textbox, rectangle, ellipse, image, text)
- contain other nested elements (hierarchy)
- apply transform settings (position/rotation/pivot)
- be shown/hidden and cleared

You get `PSUIElement` instances when you call:
- `window.AddText/AddButton/AddSquare/...`
- `page.AddText/AddButton/...`
- `element.AddText/AddButton/...`

### Pages
A “page” is just a full-window `PSUIElement` container that you can show/hide to swap screens (menus/settings/etc.):

```powershell
$main = $window.AddPage("Main")
$settings = $window.AddPage("Settings")

$window.ShowPage("Main")
```

---

# API Reference

## Window Construction

### `New-PSWindow`
Creates a `PSWindow`.

**Returns:** `PSWindow`

**Example**
```powershell
$window = New-PSWindow
```

---

## PSWindow

### PSWindow.Settings (type: `PSWindowSettings`)
Window-level settings.

| Setting | Type | Default | Description | Example |
|---|---:|---:|---|---|
| `Title` | `string` | `"Window"` | Window caption/title bar text | `$window.Settings.Title = "Toolbox"` |
| `Width` | `int` | `640` | Window width (pixels) | `$window.Settings.Width = 1024` |
| `Height` | `int` | `480` | Window height (pixels) | `$window.Settings.Height = 768` |
| `TopMost` | `bool` | `false` | Forces window above others | `$window.Settings.TopMost = $true` |
| `Background` | `System.Windows.Media.Color` | `Black` | Root canvas background color | `$window.Settings.Background = [System.Windows.Media.Colors]::DimGray` |
| `TargetFps` | `int` | `30` | Timer tick rate for `OnLoop` | `$window.Settings.TargetFps = 60` |

> After changing settings, `Show()` will call `ApplyWindowSettings()` automatically.

---

### PSWindow.Events (type: `PSEventHub`)
Window-level events.

| Event | Type | When it fires | Handler parameters |
|---|---|---|---|
| `OnLoop` | `scriptblock[]` | Every timer tick (~TargetFps) while the window is open | `param($sender, $args)` |

**Example**
```powershell
$window.Events.OnLoop += {
    param($sender, $args)
    # Keep this light; heavy work will make UI sluggish.
}
```

---

### PSWindow Methods

#### `Show()`
Shows the WPF window modally (blocks until closed) and runs the loop timer.

**Returns:** `void`

**Example**
```powershell
$window.Show()
```

#### `ApplyWindowSettings()`
Applies `PSWindowSettings` to the underlying WPF Window/Canvas. Also resizes pages to match current `Width/Height`.

**Returns:** `void`

**Example**
```powershell
$window.Settings.Width = 900
$window.Settings.Height = 600
$window.ApplyWindowSettings()
```

---

### PSWindow Element Factory Methods
Creates top-level elements attached to the window’s root canvas.

All factory methods return: `PSUIElement`.

| Method | Signature | Description |
|---|---|---|
| `AddText` | `(int x, int y, int w, int h, string text)` | Adds a `TextBlock` |
| `AddButton` | `(int x, int y, int w, int h, string text)` | Adds a `Button` |
| `AddInputField` | `(int x, int y, int w, int h, string defaultInfoText, string defaultInputValue)` | Adds a `TextBox` (simple) |
| `AddImage` | `(int x, int y, int w, int h, string imagePath)` | Adds an `Image` (loads if file exists) |
| `AddSquare` | `(int x, int y, int w, int h)` | Adds a filled `Rectangle` |
| `AddCircle` | `(int x, int y, int radius)` | Adds a filled `Ellipse` |

**Examples**
```powershell
$btn = $window.AddButton(10,10,160,28,"Click")
$txt = $window.AddText(10,50,300,20,"Status: OK")
$sq  = $window.AddSquare(10,80,100,100)
$sq.Settings.color = [System.Windows.Media.Colors]::OrangeRed
$sq.Update()
```

---

## Pages (PSWindow Page API)

### `AddPage(name)`
Creates a page as a full-window `PSUIElement` container.

**Signature:** `AddPage(string name) -> PSUIElement`

**Behavior**
- Page starts **hidden**
- Page size is synced to `window.Settings.Width/Height`

**Example**
```powershell
$main = $window.AddPage("Main")
$settings = $window.AddPage("Settings")
```

### `ShowPage(pageOrName)`
Hides all pages and shows one.

**Signature:** `ShowPage(object pageOrName) -> void`

- If `pageOrName` is `string`, it’s looked up by name.
- If it’s a `PSUIElement`, it is shown directly.

**Example**
```powershell
$window.ShowPage("Main")
# or
$window.ShowPage($main)
```

### `GetPage(name)`
Returns the page or `$null`.

**Signature:** `GetPage(string name) -> PSUIElement`

**Example**
```powershell
$p = $window.GetPage("Main")
if ($p) { $p.Show() }
```

### `HideAllPages()`
Hides all pages.

**Example**
```powershell
$window.HideAllPages()
```

### `ClearPages()`
Calls `Clear()` then `Hide()` on all pages.

**Example**
```powershell
$window.ClearPages()
```

---

## PSUIElement

### PSUIElement.Settings (type: `PSUIElementSettings`)
Common element settings.

| Setting | Type | Default | Description | Example |
|---|---:|---:|---|---|
| `x` | `int` | `0` | Local X position relative to parent canvas | `$el.Settings.x = 50` |
| `y` | `int` | `0` | Local Y position relative to parent canvas | `$el.Settings.y = 20` |
| `width` | `int` | `0` | Element width (pixels) | `$el.Settings.width = 200` |
| `height` | `int` | `0` | Element height (pixels) | `$el.Settings.height = 40` |
| `rotation` | `double` | `0.0` | Rotation in degrees (applies to container, affects children) | `$el.Settings.rotation = 45` |
| `layer` | `int` | `0` | Z-index ordering (higher renders on top) | `$el.Settings.layer = 10` |
| `color` | `System.Windows.Media.Color` | `Transparent` | Used for Shape fills (Square/Circle) | `$el.Settings.color = [System.Windows.Media.Colors]::Lime` |
| `Text` | `string` | `""` | Used for `TextBlock` text and `Button` content | `$el.Settings.Text = "New Label"` |
| `DefaultInfoText` | `string` | `""` | Stored (placeholder concept for future) | `$el.Settings.DefaultInfoText = "Enter..."` |
| `DefaultInputValue` | `string` | `""` | Initial `TextBox` text (created by AddInputField) | `$el.Settings.DefaultInputValue = "abc"` |
| `ImagePath` | `string` | `""` | Path used by `AddImage` | `$el.Settings.ImagePath = "C:\img.png"` |

> **Important:** after changing any Settings value, call `Update()` to apply it visually.

---

### PSUIElement.Events (type: `PSEventHub`)
Element-level events.

| Event | Type | When it fires | Handler parameters |
|---|---|---|---|
| `OnMouseOver` | `scriptblock[]` | Mouse enters the element’s container | `param($sender, $args)` |
| `OnMouseOut` | `scriptblock[]` | Mouse leaves the element’s container | `param($sender, $args)` |
| `OnClick` | `scriptblock[]` | Mouse left button down on the container (and WPF button click for buttons) | `param($sender, $args)` |
| `OnShow` | `scriptblock[]` | When `Show()` is called | `param($sender, $args)` |
| `OnHide` | `scriptblock[]` | When `Hide()` is called | `param($sender, $args)` |

**Examples**
```powershell
$btn = $window.AddButton(20,20,160,30,"Click me")

$btn.Events.OnClick += {
    param($sender, $args)
    Write-Host "Clicked: $($sender.Settings.Text)"
}

$btn.Events.OnMouseOver += {
    param($sender, $args)
    $sender.Settings.rotation = 5
    $sender.Update()
}

$btn.Events.OnMouseOut += {
    param($sender, $args)
    $sender.Settings.rotation = 0
    $sender.Update()
}
```

---

### PSUIElement Methods

#### `Update()`
Applies `Settings` to the underlying WPF container and its first child visual (if present).

**Returns:** `void`

**Example**
```powershell
$el.Settings.x = 100
$el.Settings.y = 50
$el.Settings.layer = 3
$el.Update()
```

#### `SetPivot(px, py)`
Sets the rotation pivot point (in pixels) relative to the element’s local width/height.

**Signature:** `SetPivot(int px, int py) -> void`

**Example**
```powershell
$img = $window.AddImage(200,200,64,64,"C:\icon.png")
$img.SetPivot(32,32)
$img.Settings.rotation = 45
$img.Update()
```

#### `Hide()`
Collapses the element and its entire subtree.

**Example**
```powershell
$panel.Hide()
```

#### `Show()`
Shows the element and its entire subtree.

**Example**
```powershell
$panel.Show()
```

#### `Clear()`
Removes **all child visuals** from the element container. This effectively deletes all children.

**Example**
```powershell
$page.Clear()
$page.AddText(20,20,300,30,"Rebuilt page!") | Out-Null
```

---

### PSUIElement Factory Methods (Children)
These are the same as `PSWindow` factories, but add children under the element.

All return: `PSUIElement`

| Method | Signature | Description |
|---|---|---|
| `AddText` | `(int x, int y, int w, int h, string text)` | Child `TextBlock` |
| `AddButton` | `(int x, int y, int w, int h, string text)` | Child `Button` |
| `AddInputField` | `(int x, int y, int w, int h, string defaultInfoText, string defaultInputValue)` | Child `TextBox` |
| `AddImage` | `(int x, int y, int w, int h, string imagePath)` | Child `Image` |
| `AddSquare` | `(int x, int y, int w, int h)` | Child `Rectangle` |
| `AddCircle` | `(int x, int y, int radius)` | Child `Ellipse` |

**Example (nested UI)**
```powershell
$panel = $window.AddSquare(40,40,400,240)
$panel.Settings.color = [System.Windows.Media.Colors]::DarkSlateGray
$panel.Update()

$panel.AddText(10,10,300,20,"Panel Header") | Out-Null
$ok = $panel.AddButton(10,40,120,28,"OK")
$ok.Events.OnClick += { Write-Host "OK clicked" }
```

---

# Practical Recipes

## Menu Navigation with Pages

```powershell
$window = New-PSWindow
$window.Settings.Title = "Pages Demo"
$window.Settings.Width = 640
$window.Settings.Height = 480

$main = $window.AddPage("Main")
$settings = $window.AddPage("Settings")

$main.AddText(20,20,250,24,"Main Menu") | Out-Null
$go = $main.AddButton(20,60,200,30,"Settings")

$settings.AddText(20,20,250,24,"Settings") | Out-Null
$back = $settings.AddButton(20,60,200,30,"Back")

$go.Events.OnClick += { $window.ShowPage("Settings") }
$back.Events.OnClick += { $window.ShowPage("Main") }

$window.ShowPage("Main")
$window.Show()
```

---

## Rebuilding a Page Dynamically

```powershell
$main.Events.OnShow += {
    param($sender, $args)
    $sender.Clear()
    $sender.AddText(20,20,320,24,"Main Menu (rebuilt)") | Out-Null
    $b = $sender.AddButton(20,60,200,30,"Settings")
    $b.Events.OnClick += { $window.ShowPage("Settings") }
}
```

---

## Using the Loop Safely

The loop runs on the UI thread. Keep it lightweight.

```powershell
$window.Settings.TargetFps = 30

$window.Events.OnLoop += {
    param($sender, $args)
    # Avoid heavy I/O and constant Write-Host spam here.
}
```

---

# Notes & Limitations

- This is a deliberately minimal “UI DSL” layer over WPF.
- `DefaultInfoText` is stored but not implemented as a full placeholder behavior yet.
- Modal window (`ShowDialog`) blocks the PowerShell script until the window closes.
- Avoid long-running work in event handlers; use background jobs/runspaces if needed.

---

# Suggested Repository Layout

```
/ps-wpf-ui
  /src
    pswindow.ps1
  /examples
    menu-pages.ps1
    simple-controls.ps1
  README.md
  LICENSE
```

---

# License
MIT is recommended for GitHub publishing.
