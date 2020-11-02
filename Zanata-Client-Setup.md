[Zanata](https://translate.zanata.org/) is used to manage Alice localizations.

Synchronizing the properties files in the code base with Zanata updates requires an account with access to the [Alice Zanata Project](https://translate.zanata.org/project/view/alice)

Log in to Zanata and follow the [configuration instructions](https://docs.zanata.org/en/release/client/configuration/) to get a generated API key and username into an ini file, probably `~/.config/zanata.ini`.

```
[servers]
translate_zanata_org.url=https://translate.zanata.org/
translate_zanata_org.username=yourNameHere
translate_zanata_org.key=yourKeyHere
```

---

Once setup, [[Alice Localization with Zanata]] can be done.