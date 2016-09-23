# Localization

By default designer form has interface in english. To add your language, you have to create file
`waPluginator.lng.{nn}.php` where {nn} is a two-char ISO code for your language ("fr" for french and so on)
with all strings translated. English file `waPluginator.lng.en.php` can be used as a source for translation.

There are two ways to attach new language:

1. Explicitly calling `waPluginator::setLocalization($lang_id)`, where $langid is your language id ('fr' for example).
2. Use auto-localization feature : call function `waPluginator::autoLocalize()`. Program tries to detect active language
by fetching PHP function `setlocale(LC_CTYPE, 0)` and if respective language file found, it will be used.

Labels in "var" definitions cannot be localized for this moment.