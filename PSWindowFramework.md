# PowerShell WPF UI Framework

Lightweight UI system for building dynamic windows, menus, and tools in
PowerShell 5.1

## Getting Started

``` powershell
$window = New-PSWindow
$window.Settings.Title = "My App"
$window.Settings.Width = 800
$window.Settings.Height = 500
$window.Show()
```

## Core Concepts

### Window

Root container holding all UI elements and pages.

### UI Elements

Every object on screen is a PSUIElement with: - Settings (position,
size, rotation, color) - Events (click, hover, loop, show/hide) -
Update()

## Creating Elements

### Text

``` powershell
$text = $window.AddText(20,20,200,30,"Hello world")
```

### Button

``` powershell
$btn = $window.AddButton(20,60,200,30,"Click me")
$btn.Events.OnClick += { Write-Host "Clicked!" }
```

### Image

``` powershell
$img = $window.AddImage(100,100,64,64,"C:\image.png")
```

### Square

``` powershell
$sq = $window.AddSquare(50,50,100,100)
$sq.Settings.color = [System.Windows.Media.Colors]::Red
$sq.Update()
```

### Circle

``` powershell
$circle = $window.AddCircle(200,200,40)
```

### Input Field

``` powershell
$input = $window.AddInputField(20,120,200,30,"Enter name","")
```

## Hierarchy

Elements can contain children:

``` powershell
$panel = $window.AddSquare(50,50,300,200)
$panel.AddText(10,10,200,20,"Inside panel")
$panel.AddButton(10,40,120,25,"Child Button")
```

## Updating Elements

``` powershell
$element.Settings.x = 200
$element.Settings.rotation = 45
$element.Update()
```

## Pivot & Rotation

``` powershell
$img.SetPivot(32,32)
$img.Settings.rotation = 45
$img.Update()
```

## Visibility

``` powershell
$element.Hide()
$element.Show()
```

## Clearing

``` powershell
$page.Clear()
```

## Pages System

``` powershell
$main = $window.AddPage("Main")
$settings = $window.AddPage("Settings")

$window.ShowPage("Main")
$window.HideAllPages()
$window.ClearPages()
```

## Navigation Example

``` powershell
$window = New-PSWindow
$window.Settings.Width = 600
$window.Settings.Height = 400

$main = $window.AddPage("Main")
$settings = $window.AddPage("Settings")

$main.AddText(20,20,200,30,"Main Menu") | Out-Null
$go = $main.AddButton(20,60,200,30,"Settings")

$settings.AddText(20,20,200,30,"Settings Page") | Out-Null
$back = $settings.AddButton(20,60,200,30,"Back")

$go.Events.OnClick += { $window.ShowPage("Settings") }
$back.Events.OnClick += { $window.ShowPage("Main") }

$window.ShowPage("Main")
$window.Show()
```

## Window Loop

``` powershell
$window.Events.OnLoop += {
    # Runs every frame
}
```

## Use Cases

-   Script editors
-   Game launchers
-   Admin dashboards
-   Visual tools
-   Menu-driven apps

## License

MIT recommended for GitHub usage.
