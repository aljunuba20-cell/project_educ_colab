# UI asset checklist

The Session 1 reference guides live Flutter widgets; it is not embedded as flattened screens. Existing explorer artwork and local fonts are reused. Session 1 missing artwork has original pixel-drawn fallbacks, listed below. The earlier general UI asset inventory is retained.

## Session 1 reference artwork

All twelve states are functional. The available artwork cannot reproduce the reference's detailed scenes exactly. No new PNG paths are referenced and no new currency system was added.

| Missing reference artwork | Current Session 1 fallback |
| --- | --- |
| Detailed School Town with red-roof school, fences, path, trees and flowers | `QuestScenePainter('school')`, drawn with hard square pixels |
| Classroom and green chalkboard | `QuestScenePainter('classroom')` with live lesson text |
| Reading student and bookshelves | `QuestScenePainter('reading')` |
| Football-playing child | `QuestScenePainter('football')` with child and ball |
| Sleeping cat and purple mat | `QuestScenePainter('cat')` |
| Two students playing together | `QuestScenePainter('friends')` |
| Dogs in a park | `QuestScenePainter('dogs')` |
| Happy, thoughtful, hint and trophy-holding explorer poses | Existing explorer PNG, pixel trophy and sparkle overlays; separate character pose artwork is still missing |
| Wooden frames, parchment, buttons and leaves | Reusable grain-textured `QuestPanel`, `QuestButton` and `QuestVines` painters |
| Book, star, trophy, bulb, arrow, lock and check sprites | Original 7-by-7 pixel masks in `QuestSymbol`; no Material icons in the Session 1 interface |

See [SESSION_ONE.md](docs/SESSION_ONE.md) for behavior, validation and the twelve rendered previews.

## Session 2 reference artwork

Session 2 reuses the explorer, fonts, panels and pixel icon masks above. New original `QuestScenePainter` fallbacks provide a flying bird (`bird`), running dog (`running-dog`), guitar-playing child with notes (`guitar`) and sleeping cat on a purple sofa (`cat-sofa`). The supplied reference's detailed town/park backgrounds, red-hat student and separate happy, encouraging, hint and trophy-holding poses are not bundled. The existing brown-hat explorer and pixel overlays remain visible working fallbacks. No nonexistent PNG paths are referenced.

See [SESSION_TWO.md](docs/SESSION_TWO.md) and [its twelve-screen gallery](docs/previews/session-two/index.html).

## Bundled and used

| Asset | Current path | Use |
| --- | --- | --- |
| Forest background | `assets/images/adventure_forest.png` | Student screen background, explorer portrait, and profile motivation panel. Reused from the earlier home design. |
| Explorer character | `assets/images/characters/adventure_explorer.png` | Home greeting and profile portrait. Reused transparent PNG; the saved avatar remains a separate emoji. |
| Pixelify Sans | `assets/fonts/PixelifySans.ttf` | Pixel headings, banners, navigation cards, and game typography; registered as `PixelifySans` in `pubspec.yaml`. |
| Pixelify Sans license | `assets/fonts/PixelifySans-OFL.txt` | Bundled SIL Open Font License 1.1. |
| Roboto | `assets/fonts/Roboto-Regular.ttf`, `assets/fonts/Roboto-Bold.ttf` | Readable lesson text, fields, and general body text. Existing bundled font. |
| Roboto license | `assets/fonts/LICENSE.txt` | Existing font attribution/license. |

Pixelify Sans was downloaded from the [Google Fonts Pixelify Sans directory](https://github.com/google/fonts/tree/main/ofl/pixelifysans). The upstream variable font is bundled under the local filename above; its accompanying license is retained. Fonts and artwork load locally after installation.

## Reference artwork still missing

Suggested paths below are future additions, **not files shipped by this task**.

| Missing artwork | Optional future path | Current working fallback |
| --- | --- | --- |
| Complete island adventure map | `assets/images/worlds/adventure_map.png` | `lib/features/adventure_map/island_map_painter.dart` draws water, stepped islands, cliffs, waterfalls, paths, bridges, trees, houses, rocks, and a summit flag. Seven real interactive world markers are Flutter widgets above it. |
| Individual world/building illustrations | `assets/images/worlds/world_1.png` through `world_7.png` | Code-drawn houses on the map; existing world emoji in mission lists. The existing `GameAssets.world()` naming convention is retained. |
| Reference trophy, calendar, laptop, transfer, and settings sprites | `assets/images/icons/` | Outlined Material glyphs in `PixelIcon` and live Flutter controls in `lib/core/widgets/pixel_widgets.dart`; this optional directory is not currently registered or populated. |
| Additional explorer/avatar portraits | `assets/images/characters/avatar_*.png` | Existing explorer art plus the learner's saved emoji selection. No new avatar IDs are introduced. |
| Profile mountain/flag motivation picture | `assets/images/profile_motivation.png` | Existing forest image behind the live motivation text. No matching flag landscape PNG is claimed. |
| Recorded background music | `assets/audio/music/` | No recorded track is bundled. The Music setting is visibly disabled. Existing sound effects and installed offline English voice support are retained. |

Panels, wooden frames, leaves, progress bars, buttons, tabs, badges, selection states, and marker colors are rendered in Flutter. Missing decorative assets do not block navigation, lessons, profile editing, reports, or data transfer.

See [UI_ENHANCEMENT.md](docs/UI_ENHANCEMENT.md) for source paths and verification status. Earlier home artwork provenance remains in [HOME_DESIGN.md](docs/HOME_DESIGN.md); its previous release results do not describe this source-only enhancement.
