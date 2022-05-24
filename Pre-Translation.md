There is a possibility to Pre-Translate files that match the wild-card pattern contained in the current project via TM or MT.

#### Command

```console
crowdin pre-translate
```

#### Usage

```console
crowdin pre-translate -h
crowdin pre-translate --method tm
crowdin pre-translate --method mt --engine-id=...
crowdin pre-translate --method tm --language "fr" --language "de"
```

### Options

```
  -V, --version           Print version information and exit
  -h, --help              Show this help message and exit
      --no-progress       Disable progress on executed command
  -v, --verbose           Provide more information on the command execution
      --no-colors         Disable colors and styles
  -c, --config=...        Specify a path to the configuration file. Default: crowdin.yml or crowdin.yaml
      --identity=...      Specify a path to user-specific credentials
  -l, --language=...      Languages to which pre-translation should be applied
      --method=...        Defines pre-translation method. Available values: 'mt', 'tm'
      --engine-id=...     Machine Translation engine Identifier
  -b, --branch=...        Specify branch name. Default: none

      --auto-approve-option=...                 Defines which translations added by TM pre-translation should be auto-approved. 
                                                  Available values: all, except-auto-substituted, perfect-match-only. Default: none
      --[no-]duplicate-translations             Adds translations even if the same translation already exists
      --[no-]translate-untranslated-only        Applies pre-translation for untranslated strings only
      --[no-]translate-with-perfect-match-only  Applies pre-translation only for the strings with perfect match
      --plain                                   Provide plain, processable output

```

### Notes

CLI is using the `crowdin.yml` configuration for pre-translating files.

- First, it will find local source files that are matching the source configuration pattern. 
- Then, CLI tries to find the corresponding files in the Crowdin project.
- After that CLI will request pre-translation for the found file IDs (matching these files to local sources and configuration file).