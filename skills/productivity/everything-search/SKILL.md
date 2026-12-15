---
name: everything-search
description: >-
  Everything (es.exe), the instant Windows file index: find files and folders on
  this PC, measure folder sizes and find what is using disk space, compose
  Everything 1.5 queries, manage bookmarks and filters, control the Everything
  window, or build SDK3 integrations.
---
# Everything Search

Everything indexes the names, sizes and dates of local drives. `es.exe` answers from that index in under a second, where a recursive walk (`Get-ChildItem -Recurse`, `du`, `find`) takes seconds to minutes.

## Route

- **Find files or folders:** **Search the index**.
- **Folder sizes, largest items, disk space:** **Measure disk usage**.
- **Write or explain a query:** **Compose a query**, which needs no local Everything or ES.
- **Bookmarks or filters:** **Manage bookmarks and filters**.
- **The Everything window:** **Control the Everything GUI**; ES cannot execute GUI search commands.
- **SDK3 integration:** **Evaluate or build SDK3**.

## Search the index

```powershell
es.exe -argv -timeout 5000 -n 50 -json -size -date-modified -date-format 3 -path 'C:\Users\User\Documents' file: ext:pdf report
```

- Always cap results with `-n`: the default returns every match from millions of entries.
- Pass `-argv` (PowerShell 7 and Git Bash) and give each search term its own single-quoted argument, so the shell leaves `| < > !` alone.
- Scope with the switches `-path <dir>` (recursive) or `-parent <dir>` (direct children); both take paths with spaces as a normal quoted argument. A path with spaces inside a search term needs inner quotes: `'parent:"C:\Program Files"'`.
- Select kind with `file:` or `folder:`. They work in every shell, whereas Git Bash rewrites `/a-d` and `/ad` into paths and returns nothing with exit 0.
- Looking for project or personal files, add `'!path:\node_modules\' '!path:C:\Windows\'`: they hold most same-named matches.
- Sort with `-sort-date-modified-descending`; count with `-get-result-count`; page with `-viewport-offset 50 -viewport-count 50` in place of `-n`; add columns with `-extension`, `-attributes`, `-date-created`.
- With no matches, ES prints nothing and exits 0. `-no-result-error` turns that into exit 9.

Check `$LASTEXITCODE` immediately and parse output only on 0. On another code, or empty, stale or duplicated results you did not expect, read [troubleshooting.md](references/troubleshooting.md) before declaring absence, and keep diagnosis read-only unless the user asks to change Everything's configuration.

Excluded folders are absent from the index, including the user's Temp directory (where agent scratchpads live). The live list is `exclude_folders` in `%APPDATA%\Everything\Everything.ini`; use filesystem tools inside those. For file contents, narrow by path and extension here, then text-search the candidates; use `content:` only when the user asks.

If `es.exe` is missing, offer the official [ES releases](https://github.com/voidtools/ES/releases) or `scripts/install-es.ps1`, and run the installer after the user agrees.

The search is complete when the candidates answer the request, or a refined query plus the applicable troubleshooting checks return no match. Refine before raising the cap. Treat results as candidates: confirm a path exists before reading, editing, moving or deleting it.

## Measure disk usage

```powershell
es.exe -argv -get-folder-size 'C:\path'                                                           # total bytes of a folder or drive
es.exe -argv -n 20 -size -no-digit-grouping -sort-size-descending -parent 'C:\path' folder:       # largest direct subfolders
es.exe -argv -n 20 -size -no-digit-grouping -sort-size-descending -path 'C:\path' file:           # largest files beneath it
```

These are logical bytes from the index. Hard links count once per link, so a drive or `C:\Windows` total can exceed the space actually used, and excluded folders are not counted.

Use WizTree for allocated (on-disk) bytes, excluded folders, or a volume Everything does not index. It exports a CSV without admin rights, but then skips folders the user cannot open (such as `WindowsApps`, which Everything does count):

```powershell
$csv = Join-Path $env:TEMP "wiztree-$(Get-Random).csv"
Start-Process 'C:\Program Files\WizTree\WizTree64.exe' -ArgumentList "`"C:\path`" /export=`"$csv`" /admin=0 /exportfiles=0 /exportmaxdepth=2 /sortby=2" -Wait
Get-Content $csv | Select-Object -Skip 1 | ConvertFrom-Csv | Select-Object -First 20 'File Name', Size, Allocated
```

`/sortby=2` orders by allocated size; the skipped first line is a banner.

The measurement is complete when the reported sizes name their measure (logical or allocated) and any excluded area that affects the answer.

## Compose a query

1. Read only the reference needed to translate the request:
   - [search-syntax.md](references/search-syntax.md) for operators, wildcards, macros, entities, quoting, and argument boundaries.
   - [search-functions.md](references/search-functions.md) for property predicates, comparisons, dates, ranges, lists, formulas, or slow properties.
   - [search-modifiers.md](references/search-modifiers.md) for case, path, regex, whole-word, punctuation, indexed, or content matching behavior.
   - [search-preprocessor.md](references/search-preprocessor.md) for computed, conditional, environment-derived, or macro-parameter searches.
2. Prefer indexed name, path, extension, size, and date terms before disk-backed properties or `content:`.
3. Translate the request into the smallest query that covers every requested constraint. Verify version-sensitive terms against the relevant official source under **Documentation policy**.

The query-composition branch is complete when the query covers every requested constraint and each version-sensitive term has been verified.

## Manage bookmarks and filters

1. Read [bookmarks-filters.md](references/bookmarks-filters.md).
2. Choose a filter for a reusable search constraint, or a bookmark when the user wants a saved search plus filter, sort, columns, view, or folder organization.
3. Resolve the running Everything executable and require build `1.5.0.1384` or later for the documented headless import-and-save workflow.
4. Inspect the current instance's bookmark or filter CSV only to copy its exact header and detect existing names, macros, and keyboard shortcuts. Reject ambiguous collisions before changing state.
5. Preview the entries to add. After the user has supplied or approved their names and searches, create a UTF-8 import CSV that contains only those entries and uses the current file's exact columns.
6. Back up the current native CSV. Load the import with `Everything.exe -search-command` and `/load-bookmarks <filename>` or `/load-filters <filename>`, then run `/save-all`. Do not edit the native CSV while Everything is running.
7. Re-read the native CSV and verify every approved entry and field. Keep the backup until verification succeeds.

The branch is complete when every approved entry is present exactly once with the intended search and metadata, or no settings were changed and the collision or unsupported build is reported.

## Control the Everything GUI

1. Read [ui-commands.md](references/ui-commands.md).
2. Resolve the executable path for the running Everything instance and its full four-part version. Check the requested command's minimum build before execution.
3. Identify the target window or tab. When the existing target is ambiguous, create a new tab or window for presentation changes.
4. For configuration, database, application-exit, or file-changing commands, preview the exact effect and obtain explicit user intent before execution.
5. Execute only the requested command sequence, then verify the intended GUI or persistent state.

The GUI branch is complete when the intended state is observed, or the command is withheld with the unsupported build or unresolved target reported.

## Evaluate or build SDK3

1. Read [sdk3.md](references/sdk3.md).
2. Prefer ES unless the request needs a documented SDK-only capability or measured subprocess overhead justifies direct integration.
3. For an SDK implementation, account for connection, search-state creation and destruction, requested properties, result-list lifetime, errors, architecture, and Everything build compatibility.
4. For a build request, implement against the downloaded SDK headers and examples, then run the smallest integration check that connects, searches, reads one requested property, and releases every created state and result list.

An SDK evaluation is complete when the ES-versus-SDK choice is justified and every applicable lifecycle requirement is accounted for. An SDK build is complete when its integration check passes.

## Documentation policy

Use the local references first. When an exact function, modifier, preprocessor function, UI command, or SDK behavior is absent or version-sensitive, open only the official voidtools page linked at the bottom of the relevant reference and verify that item before composing or executing it. Treat the official page as authoritative and the local file as tested routing guidance. The references target Everything 1.5; check `es.exe -get-everything-version` when a documented term misbehaves.

Result paths and requested metadata enter the agent conversation. Avoid searching sensitive locations or properties beyond what the user requested, and follow the active agent provider's privacy terms.
