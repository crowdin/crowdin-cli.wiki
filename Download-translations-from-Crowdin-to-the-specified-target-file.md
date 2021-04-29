Regardless of the initial source file format, there is a possibility to download translation files in the Android XML, iOS Strings, and XLIFF formats.

It's beneficial when localizing mobile app content or when the final translation file format differs from the initial source format. You can use beforehand generated source files or send strings to your Crowdin project directly from design tools. When translations are finished, you can download them in the needed format and easily integrate them into the codebase.

### Usage

To launch custom exporters and download files in the necessary format:
```console
crowdin download targets <name>
```

### Configuration

Add the `targets` section to your `crowdin.yml` configuration file with the following structure:

```yml
targets: [
  {
    name: "android",
    files: [
      {
        file: "targets/%two_letters_code%/android.xml",
        sources: [
            "file.xlsx"
        ],
        labels: [
            "mobile",
            "ui"
        ]
      }
    ]
  }
]
```

where:
- `name` - the name of your target. Will be used to downloading specific targets.
- `files` - a section that describes the resulting files that appear in your system after downloading. Each target supports downloading multiple files.
- `file` - the resulting file pattern. Currently supported file formats are the following: Android XML (.xml), iOS Strings (.strings), and XLIFF. New file formats are coming soon.
- `sources` - source files in Crowdin whose translations should be exported. As an alternative, you can also specify `branches` and `directories` (but not simultaneously).
- `labels` - Labels for strings filtering. Optional.

As a result, `file.xlsx` translations (filtered by labels `mobile` and `ui`) will be downloaded to `targets/%two_letters_code%/android.xml` files.