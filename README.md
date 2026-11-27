# Discourse custom emoji

Use [`standard-emoji-upload/`](standard-emoji-upload/) for the shared pack: GitHub, Discourse and 242 Font Awesome icons from Discourse's default interface set. No forum-specific artwork is included.

From the `discourse-custom-emoji-icons` repository root (the `emoji/` folder in the hosting workspace), run:

```console
dsc emoji list <forum>
dsc emoji push <forum> ./standard-emoji-upload
```

`dsc` needs a forum name and only uploads image files directly in the folder you pass. It skips existing custom emoji with the same name instead of replacing them. Check the existing list first, especially `github` and `discourse`, and verify a few icons in a post after upload. `dsc` 0.24.0 does not support a dry-run for emoji pushes. Try the first full upload on a demo or test forum before using it on production forums.

In posts, write instructions such as `Open the topic menu :ui-ellipsis-vertical: and select **Edit**.` Keep the button name in text so the instruction still makes sense without the icon. Other examples: `:ui-bars:`, `:ui-reply:`, `:ui-gear:`, `:ui-far-bookmark:`, `:github:` and `:discourse:`. The `ui-` prefix protects built-ins such as `:heart:`; `:ui-heart:` is the interface glyph, not a replacement for the Like reaction. `far-` distinguishes Font Awesome's regular icons from the corresponding solid ones.

## Outside the standard pack

- [`needs-review/`](needs-review/) contains the previous generic artwork, legacy interface icons, specialist sets, flags, service brands and social logos. Review the individual files and their terms before using them on a forum. Do not bulk-upload this directory or its groups as a cross-forum default.
- [`upload-ready/organisations/`](upload-ready/organisations/) is the existing organisation-specific collection. Despite its parent directory's historical name, these are not part of the standard upload; only use files explicitly approved for the destination forum.
- [`fontawesome-free-6.7.2-web/`](fontawesome-free-6.7.2-web/) is an older upstream distribution kept as reference. Do not bulk-upload it; different styles reuse names and unprefixed stems can shadow built-in emoji.

## Source and attribution

The standard pack uses [Font Awesome Free 7.3.1](https://fontawesome.com/license/free) as shipped in [Discourse at `5eb2603b3863`](https://github.com/discourse/discourse/tree/5eb2603b38634e60dca145e03d8ffaf7a74d5276/vendor/assets/svg-icons/fontawesome). It includes the solid and regular glyphs named in [Discourse's default `SVG_ICONS` list](https://github.com/discourse/discourse/blob/5eb2603b38634e60dca145e03d8ffaf7a74d5276/lib/svg_sprite.rb) and only two brand glyphs (`fab-github` and `fab-discourse`). It does not try to cover icons supplied by optional plugins, themes or Discourse-authored non-Font Awesome sprites.

Each icon was extracted into a standalone SVG. The original path and view box are unchanged; the image has a square canvas and a neutral fill for light and dark backgrounds. The SVGs retain the original attribution to Fonticons, Inc. under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The brand marks identify those services and are subject to their respective trademark rules. Keep this attribution with the source pack and include it in the forum's credits when distributing the icons.
