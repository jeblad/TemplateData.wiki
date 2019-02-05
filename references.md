# References for API functions

## TemplateData

Library for processing [TemplateData](https://www.mediawiki.org/wiki/Help:TemplateData).

### mw.templatedata()

Call syntax for TemplateData, returning an object instance.

```lua
mw.templatedata( title, langCode )
```

- title – name of the page where a TemplateData element resides
- langCode – identificator for the language to use while processing the page

Returns a Root instance.

### mw.templatedata.load()

Load a TemplateData object as a read-only cached table.

```lua
mw.templatedata.load( title, langCode )
```

- title – name of the page where a TemplateData element resides
- langCode – identificator for the language to use while processing the page

Returns a read-only table.