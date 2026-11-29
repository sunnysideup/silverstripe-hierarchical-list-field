# Upgrading to Silverstripe CMS 6

## Requirements

⚠️ BREAKING CHANGE: Dependencies now target Silverstripe CMS 6.

- `silverstripe/framework`: `^5.0` → `^6.0`
- `silverstripe/admin`: `^2.0` → `^3.0`

Update your project's `composer.json` so that it requires SS6-compatible versions of these packages before updating this module.

## API changes

### `HierarchicalListField::getArray()`

⚠️ BREAKING CHANGE: The method signature changed from `getArray($array): array` to `getArray(): array`. The required `$array` parameter was removed because the method is a getter.

- Remove any argument passed to `getArray()`.
- If you override `getArray()` in a subclass, update its signature to take no parameters.

## Dev dependencies

- `sunnysideup/sswebpack_engine_only`: `5.x-dev` → `dev-main`.
- `phpunit/phpunit` is no longer required directly. Rely on the version supplied by the SS6 framework.

## Security

**🚨 CRITICAL REVIEW REQUIRED / RISKY: `createKeyHtml()` and `createValueHtml()` in `src/HierarchicalListField.php` output keys and values as raw HTML. If the array contains user-supplied data, this is an XSS risk. This was deliberately not changed, because existing callers may rely on HTML in values. Check what you pass to the field. If you do not need HTML, escape the data with `Convert::raw2xml()` before passing it in.**
