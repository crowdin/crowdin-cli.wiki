List target languages in the current project.

#### Command

```console
crowdin list languages
```

#### Usage

```console
crowdin list languages -h
crowdin list languages
crowdin list languages --code two_letters_code
crowdin list languages --plain
```

If your Crowdin project contains a Languages Mapping configuration, this command will return mapped language codes.

#### Options

```
  -c, --config=...        Specify a path to the configuration file. Default: crowdin.yml or crowdin.yaml
      --code=...          Specify language code. 
                            Available values: two_letters_code, three_letters_code, locale, android_code, osx_code, osx_locale. 
                            Default: two_letters_code

  -h, --help              Show this help message and exit
      --identity=...      Specify a path to user-specific credentials
      --no-colors         Disable colors and styles
      --no-progress       Disable progress on executed command
      --plain             Provide plain, processable output
  -v, --verbose           Provide more information on the command execution
  -V, --version           Print version information and exit

```