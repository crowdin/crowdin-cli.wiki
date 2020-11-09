There is a possibility to download the latest translation from Crowdin to the specified target file (Android XML or MacOS strings) regardless of the type of source files in Crowdin.

The `crowdin download targets` command is intended for this purpose.

### Usage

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
- `file` - the resulting file pattern. Currently, only Android XML (*.xml) and macOS strings (*.strings) file formats are supported.
- `sources` - source files in Crowdin whose translations should be exported. As an alternative, you can also specify `branches` and `directories` (but not simultaneously).
- `labels` - Labels for strings filtering. Optional.

As a result, `file.xlsx` translations (filtered by labels `mobile` and `ui`) will be downloaded to `targets/%two_letters_code%/android.xml` files.