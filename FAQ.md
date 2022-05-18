**Q1.** 

I'm trying to download translations and getting the following error: `Downloaded translations don't match the current project configuration. The translations for the following sources will be omitted`.

**A.**

The issue is related to the *Resulting file after translations export* files configuration.

For CLI this export pattern should be the same as the `translation` pattern in the `crowdin.yml` configuration file. CLI passing it during the sources upload, but in case of files were uploaded in a **different way** or **patterns mismatch**, it should be specified manually or updated.

The best way to update the *Resulting file after translations export* - is to run sources upload via CLI. Another way - manually modify files settings in Crowdin.

It might affect some existing integrations because the files structure will change in an exported archive with translations.

---

**Q2.**

Downloading sources doesn't work, getting the warning `No sources found for '***' pattern. Check the source paths in your configuration file`.

**A1.**

Probably, the same issue as in **Q1**.

**A2.**

Check your `base_path` configuration. `base_path` configured in the `crowdin.yml` config should be **relative to the config location**, not the current directory. When CLI searching files it uses the `base_path` + `source` or `translation` pattern relative to the `crowdin.yml` location.

In case you need a base path related to the current working directory, probably you need to use the `--base-path` command parameter instead of `base_path` in config. The command parameter has a higher priority than config `base_path`.

```console
crowdin download -c ~/project/crowdin.yml --base-path "..."
```

---


