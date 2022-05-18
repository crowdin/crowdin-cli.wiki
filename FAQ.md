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

**A.**

Probably, the same issue as in **Q1**.

---


