# Niagara Outline variants

These vector icons come from Niagara Launcher's Android resources.

The SVGs retain the Android vector path data. Android theme attributes are resolved to an unfilled outline, scale 1, round ends and joins where specified, and Themis's `#ececec` foreground. Weather palette colors use the same monochrome foreground.

Stroked drawings are 2 units on the 24 grid (4 on the two 48-grid drawings). The few solid weather drawings have no stroke. Paths are untouched, so some detailed drawings run tight at small sizes.

## Folders and names

- `apps/16/` contains the app and category icons. Themis's existing app size folders and `apps/scalable` link here. Its `categories` directory links to `apps`, so category variants are also available there.
- `actions/16/` contains the action icons.
- `status/16/` contains the weather icons.

All imported names end in `-niagara-outline.svg`. App names preserve the package identifier encoded in the source resource, with underscores changed to hyphens, for example `com-spotify-music-niagara-outline.svg`. Category names start with `category-`, for example `category-web-browser-niagara-outline.svg`. Action and weather names describe the drawing.

Relative symlinks cover common desktop names, such as `spotify-niagara-outline.svg`, `firefox-niagara-outline.svg`, `org.mozilla.firefox-niagara-outline.svg`, and `edit-copy-niagara-outline.svg`.

[niagara-outline.tsv](niagara-outline.tsv) maps every source Android resource to its SVG and lists each alias target. Use the filename without `.svg` when choosing an icon by theme name. For example, use `firefox-niagara-outline` in an application's icon setting.

## Source and rights

The artwork comes from [Niagara Launcher](https://niagaralauncher.app/) by Mellowdrop. Niagara documents the original styles in its [Anycons guide](https://help.niagaralauncher.app/article/149-anycons).

No separate artwork redistribution license was found with the extracted resources. Themis's `COPYING` does not establish a GPL license for these imported drawings, and this import claims no such grant. The source APK and private app data are not included.
