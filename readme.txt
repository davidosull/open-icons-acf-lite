=== Open Icons – SVG Icon Picker Field for ACF ===
Contributors: davidbuilds
Tags: acf, custom-fields, icons, svg, icon-picker
Requires at least: 5.8
Tested up to: 7.1
Requires PHP: 7.4
Stable tag: 1.0.5
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

An icon picker field for Advanced Custom Fields. Search 324 Heroicons inside the field; PHP writes the SVG into your markup.

== Description ==

Open Icons adds one field type to Advanced Custom Fields: an icon picker. This is the free edition, with the complete Heroicons set and no licence to manage.

You search for an icon in the field, pick a colour, and `get_openicon()` writes the SVG into your template. All 324 Heroicons are bundled with the plugin, so nothing is fetched at runtime and nothing lands in the media library.

= What gets stored =

The field value is an array: which library, which version, which icon, which colour token, and the SVG markup itself.

No attachment. No media library row. Nothing for an editor to delete by accident. And because the markup is in the field, the value comes through the REST API with everything else — a headless frontend can print it without resolving anything.

= What reaches the browser =

Nothing. The SVG is written by PHP before the page is sent. No script, no stylesheet, no icon font, no CDN request. The picker's own assets load in the admin only.

= Search that forgives your typing =

Type in the field and the whole library filters as you go. The match is an ordered subsequence with up to three inserted characters, so `calendr` finds `calendar` and `arw` finds every arrow.

Icons you choose often and icons you chose most recently sit above the full grid, so the ones you actually use are one click away. The grid itself renders in windows, so scrolling 324 icons stays smooth.

= Colour, defined once =

Set up to three colour tokens under ACF → Open Icons: a label and a hex for each. Editors pick a token, not a hex, so the palette stays yours. Pass a `color` at render time when you need to override it.

= Works where ACF works =

It is an ordinary ACF field type. Field groups, options pages, repeaters, flexible content and the REST API read it the way they read anything else.

= The icons =

Heroicons by the Tailwind CSS team, MIT licensed. The full 24px outline set — 324 icons — bundled with the plugin. They stroke `currentColor` by default, so an icon inherits your text colour unless you give it one.

= Displaying an icon =

    <?php
    $icon = get_field( 'feature_icon' );

    get_openicon( $icon, [
        'size'  => 32,
        'class' => 'card__icon',
    ] );

Which outputs:

    <svg class="card__icon" width="32" height="32" viewBox="0 0 24 24" fill="none">…</svg>

= Open Icons Pro =

Pro adds two more libraries — Lucide (1,500 icons) and Tabler (5,200) — your own uploaded SVG sets, and a tool for remapping icons when you switch library. Same field, same picker, more to pick from.

Details at [acfopenicons.com](https://acfopenicons.com). This plugin is free, stays free, and does not expire.

== Installation ==

1. Install Advanced Custom Fields (free or Pro) and activate it.
2. Install Open Icons from Plugins → Add New, or upload the `open-icons-acf` folder to `/wp-content/plugins/`.
3. Activate Open Icons.
4. Add a field to any field group and choose the **Open Icons** type.

Colour tokens live under ACF → Open Icons.

== Frequently Asked Questions ==

= Do I need ACF Pro? =

No. Open Icons works with ACF free and ACF Pro. You need ACF installed and activated, nothing else.

= How do I display an icon in my theme? =

With `get_openicon()`:

    $icon = get_field( 'icon' );
    get_openicon( $icon, [ 'size' => 24, 'class' => 'my-icon' ] );

It echoes by default. Pass `'echo' => false` to get the markup back as a string.

= Can I set the colour at render time? =

Yes. Pass a hex and it overrides the stored token:

    get_openicon( $icon, [ 'color' => '#4f46e5' ] );

Leave it out and the icon uses the colour token chosen in the field.

= Does it slow the site down? =

No. The SVG is rendered by PHP into your markup. Nothing is enqueued on the frontend — no script, no stylesheet, no font file, no external request.

= Can I use it with headless WordPress? =

Yes. The field value is an array that includes the SVG markup, so it comes through the REST API with your other fields and your frontend prints it directly.

= What happens to my icons if I deactivate the plugin? =

The SVG is stored in your field data, so the markup survives. `get_openicon()` does not, so your templates will stop rendering until the plugin is active again.

= What icons are included? =

The complete Heroicons 24px outline set: 324 icons, MIT licensed, bundled with the plugin. Lucide (1,500 icons) and Tabler (5,200) are in [Pro](https://acfopenicons.com).

= Can I run this alongside Open Icons Pro? =

No, and you do not need to — Pro contains everything here. If both are present, only one will activate and WordPress will tell you which.

== Screenshots ==

1. The picker, open on the full Heroicons library, with the Accent token applied
2. Search that forgives your typing: calendr finds calendar-days
3. The field in context, on a category screen, with an icon chosen
4. Colour tokens under ACF → Open Icons

== Changelog ==

= 1.0.5 =
* Rewrote the plugin listing: clearer description, corrected code examples.

= 1.0.4 =
* Confirmed compatibility with WordPress 7.0.

= 1.0.3 =
* Release packaging fix.

= 1.0.2 =
* Search-first picker layout with a dedicated "Browse all icons" action.
* Added a Common Icons section that surfaces the icons you choose most.
* Virtualised the icon grid for smoother scrolling through large libraries.
* Improved keyboard and scroll behaviour across the recent, common and full lists.

= 1.0.1 =
* Compatibility update for the Pro migration release.
* Conflict detection for renamed Pro plugin paths and constants.

= 1.0.0 =
* First release.
* Breaking: the helper is now `get_openicon()`, not `openicon_open_icon()`. Update any template that calls the old name.

== Upgrade Notice ==

= 1.0.0 =
The render helper is now `get_openicon()`. Update any template calling `openicon_open_icon()` before updating.

== Development ==

The `src/` directory holds the uncompiled React and TypeScript for the admin UI.

Source: https://github.com/davidosull/open-icons-acf-lite

To build:

1. Clone the repository
2. `npm install`
3. `npm run build`

This bundles the Heroicons SVGs into `assets/icons/` and compiles `src/` into `assets/build/`.
