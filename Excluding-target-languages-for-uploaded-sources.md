Using *crowdin.yml* configuration file:

```yml
...

"files": [
    {
        "source": "...",
        "translation": "...",
        "excluded_target_languages": ["uk", "fr"]
    }
]

...
```

Using command parameters:

```console
crowdin upload sources --excluded-language uk fr
crowdin upload sources --excluded-language uk --excluded-language fr
```