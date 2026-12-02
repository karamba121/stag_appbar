# stag_appbar

A customizable Flutter app bar designed to complement [stag_sidebar](https://pub.dev/packages/stag_sidebar). Both share dark and light palettes, rounded corners and shadows. The packages can be used independently.

## Visual reference

The image below shows the design that inspired the app bar and its companion sidebar. Run the [example](#example) to see the current implementation.

![Visual reference for the app bar and sidebar](assets/original-e6b2332094aad1caa8469b4730300dbe.webp)

### Example screenshots

The example combines both components in different layouts and themes:

| Dark theme, expanded sidebar | Light theme, compact sidebar | Light theme, app bar above sidebar |
| --- | --- | --- |
| ![Dark theme with the app bar beside the expanded sidebar](assets/image.png) | ![Light theme with the app bar beside the compact sidebar](assets/image-1.png) | ![Light theme with the app bar above the compact sidebar](assets/image-2.png) |

## Installation

Add `stag_appbar` to your `pubspec.yaml`. Add `stag_sidebar` only if you also want the companion sidebar:

```yaml
dependencies:
  stag_appbar: ^0.1.1
  stag_sidebar: ^0.2.3
```

## Usage

`StagAppBar` implements `PreferredSizeWidget`, so it can be used directly in a `Scaffold`:

```dart
Scaffold(
  appBar: StagAppBar(
    title: const Text('Dashboard', overflow: TextOverflow.ellipsis),
    leading: const Icon(Icons.dashboard_outlined),
    actions: [
      IconButton(
        tooltip: 'Notifications',
        onPressed: () {},
        icon: const Icon(Icons.notifications_outlined),
      ),
    ],
  ),
  body: const Center(child: Text('Content')),
)
```

The `title`, optional `leading` and `actions` accept Flutter widgets. Actions scroll horizontally when space is limited; use an ellipsis or another constrained widget for long titles. Set `height` to change the toolbar height.

## Using both components

Use `StagAppBarLayout` inside a bounded area, such as a `Scaffold` body. It accepts any sidebar widget and does not depend on `stag_sidebar`.

```dart
StagAppBarLayout(
  // The default is aboveSidebar; use besideSidebar for the other layout.
  mode: StagAppBarLayoutMode.aboveSidebar,
  appBar: const StagAppBar(title: Text('Dashboard')),
  sidebar: StagSidebar(
    selectedId: selectedId,
    onItemSelected: onItemSelected,
    sections: sections,
  ),
  body: page,
)
```

`aboveSidebar` places the app bar across the top, with the sidebar and page below. `besideSidebar` places the sidebar on the left and the app bar above the page to its right. Change `mode` to switch layouts and `spacing` to adjust the gaps. Set `responsiveBreakpoint` to fall back from `besideSidebar` to `aboveSidebar` on narrow layouts. The layout accepts any sidebar widget and does not depend on `stag_sidebar`; control that widget's compact state from a surrounding `LayoutBuilder` when needed. The sidebar still occupies a column below the breakpoint; use a drawer or overlay on very narrow screens when the content needs more width. Wrap the layout in `SafeArea` and `Padding` if needed.
Use `StagAppBarStyle()` and `StagSidebarStyle()` for the dark palette, or their `.light()` constructors for the light palette. Override the app bar style's colors, text style, padding, corner radius and shadows to match your application's branding.

## Example

The example includes both packages, navigation selection, a layout switch and a light/dark toggle. To run it, generate platform files once and start Flutter:

```bash
cd example
flutter create --platforms=web .
flutter run -d chrome
```

## License

[BSD 3-Clause](LICENSE).
