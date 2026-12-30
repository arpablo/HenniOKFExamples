# Examples in other formats

`ObsidianVault/` holds demo vaults for Obsidian. Each folder in it is a
vault of its own.

| Vault | Content |
| --- | --- |
| `ObsidianVault/Zettelkasten/` | notes on the Zettelkasten principle of Niklas Luhmann, themselves a small Zettelkasten. The entry note is `Home` |

Open the folder of a vault in Obsidian, not `ObsidianVault` itself.

The file `obsidian-okf.json` in a vault is for the converter
`apps/obsidian-okf` of the OKF Viewer. It makes `Home` the map of the bundle
and leaves out the templates.

`CSV/` holds tables. Each folder in it is a source for the converter
`apps/csv-okf` of the OKF Viewer, with the table and the file `csv-okf.json`,
which says what the columns mean.

| Folder | Content |
| --- | --- |
| `CSV/software-list/` | the software list of an invented company with 26 tools. It says what each tool is for, who looks after it, when it last changed and was last reviewed, and what replaced it |

Run this in a clone of the
[OKF Viewer](https://github.com/arpablo/HenniOKFMono) to turn the list into
a bundle.

```bash
npm run csv -- publish --source <path>/other/CSV/software-list --target <empty-folder>
```

A review counts only when it is not older than the last change of its row. The
rows for Zoom, Mailchimp and BambooHR changed after their review, so the viewer
no longer shows them as reviewed.

The products in the list exist. The company, its people, the dates of the
changes and reviews and the notes on the use are invented.
