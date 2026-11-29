# Upgrading to Silverstripe CMS 6

## Requirements

⚠️ **BREAKING CHANGE:** Support for Silverstripe CMS 4 and 5 is dropped. The module now requires:

| Package | Old constraint | New constraint |
| --- | --- | --- |
| `silverstripe/framework` | `^4.0 \|\| ^5.0` | `^6.0` |
| `dnadesign/silverstripe-elemental` | `^4.0 \|\| ^5.0` | `^6.0` |

- Upgrade your project to Silverstripe CMS 6 and `dnadesign/silverstripe-elemental` 6 before updating this module.
- Projects that must stay on SS4/SS5 need to pin the previous release of this module.

## API changes

### `ElementalCanViewExtension` base class

⚠️ **BREAKING CHANGE:** `Sunnysideup\ElementalCanView\Extensions\ElementalCanViewExtension` now extends `SilverStripe\Core\Extension` instead of `SilverStripe\ORM\DataExtension`.

- Replace any code that relies on this class being a `DataExtension` (e.g. `instanceof DataExtension`, type hints, or subclasses that call `DataExtension`-only methods) with `Extension`-compatible code.
- If you subclass this extension, update any `use SilverStripe\ORM\DataExtension` imports and overridden signatures accordingly.
- No change is needed for the extension's own `canView()` and `updateCMSFields()` hooks.

**🚨 CRITICAL REVIEW REQUIRED: The extension still declares `$db` (e.g. `CanViewType`) and `$many_many` (e.g. `ViewerGroups`) config. After upgrading, run `dev/build?flush=1` and confirm that the schema fields and the `ViewerGroups` relation are still created on elements, and that the "Who can view this?" fields still appear in the CMS. Verify existing `CanViewType` and viewer group values are preserved.**

## Database

- No schema changes are made by this module directly.

**🚨 CRITICAL REVIEW REQUIRED: Because of the base class change above, run `dev/build` on a copy of your production database first and check that no columns or join tables are dropped or renamed.**

## Housekeeping (no action needed)

- `composer.json`: `suggested` changed from `{}` to `[]`.
- `.gitignore`: `.agents/` is now ignored.
- Added `docs/en/FINAL_REVIEW.md`, an internal review note.
