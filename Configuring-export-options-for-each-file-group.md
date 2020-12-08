There is a way to specify export options for each file-group in the *crowdin.yml* configuration file:

```
files: [
     {
         'source': ...
         'translation': ...
         'skip_untranslated_strings': true # Skip untranslated strings
     },
      {
         'source': ...
         'translation': ...
         'skip_untranslated_files': true # Skip untranslated files
     },
     {
         'source': ...
         'translation': ...
         'export_only_approved': true # Export only approved
     },
]
```