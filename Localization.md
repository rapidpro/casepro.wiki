If you are new to Django you can read about the Django approach to localization used by TracPro at http://www.djangobook.com/en/2.0/chapter19.html.

## Adding New Languages

To add a new language to TracPro:

1. Edit [settings_common.py](https://github.com/rapidpro/ureport-partners/blob/master/tracpro/settings_common.py) and add the language to the `LANGUAGES` list setting.
2. If the language is RTL, add its code to `RTL_LANGUAGES`.
3. Create an empty directory under the [locale](https://github.com/rapidpro/ureport-partners/tree/master/locale) folder using the 2-letter ISO code of the language as the folder name.

## Translating

To generate new *.po files run the following command:

```
./manage.py makemessages --all --ignore=*/compressor/* --ignore=*/sorl/* --ignore=*/xlwt/*
```

This project uses [Transifex](https://www.transifex.com/projects/p/ureport-partners/) for translation. The English *.po file is uploaded there and translators can provide translations of the various strings used in the application. We can then download *.po files in different languages.

When Django is running, it fetches localized messages from *.mo files. We can generate these from the *.po files as follows:

```
./manage.py compilemessages
```
