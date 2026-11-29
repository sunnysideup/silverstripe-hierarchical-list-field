## Fixed
- src/HierarchicalListField.php: `getArray()` had a bogus required `$array` parameter; removed so it works as a getter.

## 🚨 Security issues needing a human
- src/HierarchicalListField.php: keys and values are output as raw HTML in `createKeyHtml()` / `createValueHtml()` (XSS if the array holds user data). Not changed, because callers may rely on HTML in values; escape with `Convert::raw2xml()` if not.

No other SS5 leftovers or markers found; composer.json and config are SS6 compatible.
