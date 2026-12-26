"Live read-only demo: https://issues-before-parties.commonmwananchi.workers.dev".
# Issues Before Parties

**Choose by what matters to you, then see which party fits.**

An open, community-built tool for comparing political parties by the issues that shape daily life: wages, food, housing, health, schools, safety and more. For every party it asks four questions:

1. **What does it promise?**
2. **How has it voted?**
3. **What has it delivered?**
4. **Can the promise be done, and at what cost?**

Every statement carries a source and a status (**unverified**, **verified**, **disputed** or **rejected**). Unverified information is shown, clearly labelled, until a reviewer checks it.

This repository goes with the short manual *Issues Before Parties: Which Party Is Me?* by Common Mwananchi (published on Zenodo; see the DOI link when available).

## Status: pilot

This is an early pilot, not a finished product.

- The demo data (UK Labour and Conservative 2024 manifestos, three categories) was prepared with AI assistance and is **unverified until a person checks it against the source**.
- Party accounts and automatic notices to parties are not built yet. See Part 7 of the manual.
- The tool does not say which party is best or most honest, and it does not tell anyone how to vote.

## What is here

| Folder or file | What it is |
|---|---|
| `issues-before-parties/site/` | The web app (static files) and its sample data |
| `issues-before-parties/1-setup.sql` | Creates the database tables and the safety rules |
| `issues-before-parties/2-starter-data.sql` | Optional starter entries |
| `issues-before-parties/3-give-roles.sql` | Gives people the editor or reviewer role |
| `issues-before-parties/SETUP.md` | Step-by-step setup on free hosting (GitHub, Cloudflare, Supabase) |

## Make your own version for your country

This repository is a **template and a working demo**. The live demo is read-only and shows sample UK data. To build a version for your own country:

1. **Fork or copy this repository** (the green "Use this template" or "Fork" button on GitHub).
2. Follow `issues-before-parties/SETUP.md`. It uses free tools (GitHub, Cloudflare, Supabase) and takes an afternoon.
3. In your copy, set up the editor and reviewer accounts, add your country (it starts from the blank 10 categories and 34 issues), then add your parties.
4. Add information with a source link for every entry, and use the CSV import for many entries at once. A starter CSV template is in the tool.
5. Keep the **unverified / verified** labels, and have a second person check the sources.

Your version is yours to run, adapt and improve. If you improve the template, such as a better category, a bug fix or a translation, please share it back with an Issue or a pull request so that everyone benefits.

## About the demo data

The demo is not kept up to date. It shows how the tool works, using a small amount of UK data (Labour and Conservative 2024 manifestos, three categories). Do not rely on it to decide how to vote. Entries are marked unverified or verified as shown on each entry.

## Contribute

See `CONTRIBUTING.md`. Useful help: improving the template and categories, fixing bugs, translating, and writing up how you set it up in your country.

## Licences

- Code: MIT (`LICENSE`)
- Data and the manual: CC BY 4.0 (`DATA-LICENSE.md`)

Party manifestos belong to their parties. Entries here are short summaries in our own words, with a link to the source.
