# Changelog

All notable changes to `@dforge-core/dforge-cli` are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this package adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

The CLI is a thin wrapper over native binaries built from `dForge-core`; each
release corresponds to a `cli-vX.Y.Z` tag in that repo. Because `pack`, `validate`
and `install` share the platform's module loader/installer, most CLI behaviour
changes ride along with the shared services — noted below per release.

## [0.2.67] — 2026-12-30

`cli-v0.2.67`. The `admin` system module is 1.48.3; `metadata` is unchanged.

### Added

- **`module test` runs several users' steps at once** (core #1985). A `parallel` step sends the calls together, each as its own
  fixture user, and its `parallel` expectation counts the calls that succeeded and were refused. A deadlock, a database failure, an
  action that did not run, or calls that ran one after another fail the test. `"lockWait": true` also asks to have seen one call wait
  for another's lock, which needs a server with this change. A test's `"repeat"` runs it several times, each in a fresh workspace.
- **Demo data can carry pictures and files.** A demo row fills an `image` or `file` column with `{ "$file": "laptop.jpg" }` from
  `demo-data/files/`. `module validate`, `pack` and `install` refuse a file the package does not have or the column does not accept.
- **Gallery views are checked.** `validate`, `pack` and `install` refuse a `titleField`, `subtitleField`, `imageField`, `imageStyle`
  or `badgeFields` that the view or the entity cannot show.

### Changed

- **`module test` refuses `"as"` on a step outside `parallel`.** It was ignored, and the step ran as the test's user.
- **A local install keeps `last_updated` / `last_updated_by` right with database triggers**, on every change to a record.

### Fixed

- **A local install stores a module's files where the API serves them from**: the root the tenant's storage config names.

## [0.2.66] — 2026-12-28

`cli-v0.2.66`. The `admin` and `metadata` system modules are unchanged.

### Added

- **`module test` runs tests as fixture users** (core #1980). The fixtures of `tests/test.json` are now applied: each is a template of
  its own, with its users and their roles. A suite starts from the fixture its `"fixture"` names (else `default`), a test's `"as"` runs
  its steps and checks as that user, and the new `can` expectation checks a user's right on an entity, action or report. `module validate`
  checks the fixture, the user and what `can` names. `sql` in `expect` is refused on a test with `"as"`, since it reads as the admin.
- **`"$name.column"` in `equals` and `contains`** (core #1981), on `record` and on the checks over rows. An expected text that starts
  with `$` is now read as a reference: write `$$` for the text itself.

## [0.2.65] — 2026-12-27

`cli-v0.2.65`. The `admin` and `metadata` system modules are unchanged.

### Added

- **`tests/test.json`:** `module test` and `module validate` read a module's fixtures, each with `demoData` and `users` (a user's `roles` and
  an optional `folder`). The fixtures are not applied yet. A file holding what the runner does not read (a fixture's `settings`, `data`,
  `extends`, `generate` or `clock`, or `smoke` / `upgrade`), a name that is not lower case, or `admin` as a fixture user stops `module test`
  with exit 2. `module validate` reports the same, and a role that neither the module nor a dependency declares.

### Fixed

- **`module test`:** formula columns can be checked and used. A `record` check, `"$name.column"`, a step's `$as` and a `ref` parameter read
  them. A formula the server cannot compute fails the test with its warning instead of reading empty.

## [0.2.64] — 2026-12-27

`cli-v0.2.64`. The `admin` and `metadata` system modules are unchanged.

### Changed

- **`exit()` levels:** `validate`, `pack` and `install` refuse a level written in the call that is not `info`, `success`, `warning`, `danger` or one
  of the new spellings `warn`, `error` and `err`. A level held in a variable is not checked.
- **`module validate`:** checks an action step's `params` in module tests against the action's `params:`, and reports a `"$name"` that no earlier
  step or `given` block named. A `ref` parameter given a record of another entity is an error.

### Fixed

- **`module test`:** an action with a `ref` parameter can be tested. The parameter takes a record (`"$d"`, `{ "driver": { "name": "Anna" } }`) or
  its key (`"$d.driver_id"`, `7`), and the action gets the whole record, as from its dialog. `null` or an empty key column leaves it empty.
- **`module validate`:** a package that does not load is reported as a validation failure, not with a stack trace.

## [0.2.63] — 2026-12-23

`cli-v0.2.63`. The `admin` and `metadata` system modules are unchanged.

### Fixed

- **`module validate` / `pack`:** no warning about a missing `S` on a lookup's target when the entity views bound by the role's folders show the column read-only or hide it.

## [0.2.62] — 2026-12-23

`cli-v0.2.62`. The `admin` system module is 1.48.1 (`audit.log_change()`); `metadata` is unchanged (1.23.0).

### Fixed

- **Audit:** lines removed by `onDelete: cascade` and links cleared by `onDelete: setNull` are logged with the delete.
- **Register reports:** `visible: false` in `columnsDef` hides the column.

## [0.2.61] — 2026-12-22

`cli-v0.2.61`. The `admin` system module is 1.48.0 (`webhook_subscription.declared_by_package`, unique entity name per schema); `metadata` is unchanged (1.23.0).

### Changed

- **Webhooks:** `validate`, `pack` and `install` refuse a `logic/webhooks.json` with an unknown `event`, an entity that is not defined, a `condition`
  that does not parse or names a missing column, or a repeated `code`.
- **Ref params:** `[col] = params[x]`, where `x` is a ref param, is refused; it wrote the whole picked record and failed when the action ran.
- **Charts:** `validate` and `pack` warn about a `seriesCol` the chart does not draw.

### Fixed

- **Upgrade:** a webhook the new version no longer declares is deleted, so it stops sending.
- **Upgrade:** a report stored procedure whose return type changed installs.
- **DSL `insert()`:** a column defaulting to a `lookup` setting binds the setting's text key to a whole-number column.

 — 2026-12-20

`cli-v0.2.60`. The `admin` system module is 1.46.0 (`folder.is_personal`); `metadata` is unchanged (1.23.0).

### Added

- **Personal folders:** `"personal": true` on a folder in `ui/folders.json` lists it in the My Work space instead of the folder tree.
  `validate`, `pack` and `install` refuse one that lists no entities, or an entity whose `rowFilter` does not require `isCurrentUser`.
- **`folder:<code>` role rights:** a role opens a folder of its own module with `"folder:<code>": "E"` in `security/roles.json`
  (the module code for the root, `<module>_<child>` below it). A key that names no folder, or carries another right, is refused.
- **Views of one record:** `viewConfig.singleRecord` opens the row as its card when the reader's view holds exactly one.
- **Insert defaults from a folder's row filter:** `data.insert` fills the column an `isCurrentUser` condition compares, so a record created in
  a personal folder is the reader's.

### Changed

- **`members` is now `grantedTo`:** `"members": "*"` on a role is written `"grantedTo": "everyone"`; the old name is refused, as is a role granted
  to everyone with no `folder:` key. The `roles` map on a folder in `ui/folders.json` is refused, with the `folder:` key to write instead.
- Studio import, fork and publish carry `grantedTo`, `personal` and folder rights (`studio` module 0.1.3).

### Fixed

- The post-install scan for broken filters no longer reports a row filter through a reference (`employee.user_id`) as removed, which would
  have offered `module.dropBrokenFilters` for a good filter.

## [0.2.59] — 2026-12-19

`cli-v0.2.59`. The `admin` system module is unchanged (1.45.1); `metadata` is 1.23.0.

### Added

- **Entity aliases:** `aliasOf` in an entity file gives one table another code, narrowed by an equality `filter` with its own `defaults`
  and `numberSequence`. `module pack`, `validate` and `install` refuse `fields` or `views` on an alias, an alias of an alias, a missing base,
  and a missing or non-column `filter` (#1934).
- **Dropdown `params.path`:** a dropdown shows as a path of steps on the card and in grids; pack and install refuse a malformed path (#1941).
- **Card layouts:** a field's `hideLabel`, and a set tab's `hideTitle` (on by default) with the row count on the tab (#1941).

## [0.2.58] — 2026-12-16

`cli-v0.2.58`. The `admin` system module is 1.45.1; `metadata` is unchanged.

### Added

- **Module tests, `react` step:** `{ "react": "<reaction code>", "entity": "<entity>", "values": { … } }` runs an entity's field-change
  reaction as the form does and writes nothing. The `message` expectation checks the `info()` / `warn()` messages that `react` and `action`
  steps returned (`level`, `contains` / `matches`, `count`; `0` for none). A reaction that raises `error()` fails the step with
  `REACTION_ERROR`; a failed action run is `ACTION_FAILED`, and the messages of the runs that finished stay. `module validate` checks the
  step's entity and columns. A message regex has a 2 second limit.
- **Translated names:** `module pack` and `validate` refuse a print template or Excel export template without a title, and a card section
  tab without a heading, in a declared language. A stored procedure with a `description` needs `storedProcedures.<code>.label` per language,
  and an exported module keeps it. Export template names are translated per culture (admin 1.45.0).
- **Stale translation keys warn:** install warns about a translation key naming a view, folder, menu, action, report, setting, print/export
  template or procedure the module does not declare.

### Fixed

- Deleting an entity removes its export templates and their translations (admin 1.45.1).

## [0.2.57] — 2026-12-15

`cli-v0.2.57`. The `admin` and `metadata` system modules are unchanged.

### Added

- **Date range params:** a `date` / `datetime` param with `params.range: true` (`range=true presets=[...]` in an action's `params:` block) holds one period `{ from, to }` with preset spans. `module pack`, `validate` and `install` refuse `range` on any other type, an unknown span, a bound naming another param, and `@period.from` / `@period.to` on a param that is not a range. A stored-procedure argument `{period}_from` / `{period}_to` takes that end of the report's period.

## [0.2.56] — 2026-12-13

`cli-v0.2.56`. The `admin` system module is **1.43.0** (was 1.42.0); `metadata` is unchanged at 1.22.0.

### Added

- **`before_insert` / `before_update` triggers** (`logic/triggers.json`): the trigger's action runs ahead of `data.insert` / `data.update`,
  and what it assigns with `[field] = value` becomes part of the stored row, so a `check` constraint or `NOT NULL` sees it; `error()`
  refuses the write. Synchronous only (`async: true` is refused). A DSL `insert()` / `update()` and an import do not run them (#1909).
- **DSL `attachFile(fileValue, fileName?)`**: attaches a file a record holds to `sendEmail()`; `module pack` and `module validate` know it.

### Changed

- `module pack` and install refuse a before trigger whose action has no compiled code (pack: a blank script), instead of installing a
  trigger that would refuse every write of the entity.
- **Event names are case-sensitive** for triggers and webhooks: `"Insert"` or `"Before_Update"` used to pass validation and never fire,
  and is now refused. A module that ships such a name fails to pack and install until it is corrected.

## [0.2.55] — 2026-12-11

`cli-v0.2.55`. The `admin` system module is **1.42.0** (was 1.41.0); `metadata` is **1.22.0** (was 1.21.1).

### Added

- **A successful action run is logged in the history of the record it ran on** ("ran *module.action*", by whom and when), beside the
  changes the action made to the record's own fields. A batch run and a run queued to the background are logged too; a run that fails
  or rolls back logs nothing. An action that is housekeeping sets `"logHistory": false` in `ui/actions.json` (`action.log_history`,
  metadata 1.22.0; `audit.change_log.action_cd`, admin 1.42.0).
- **The module's own name and descriptions can be translated:** a `module` block (`displayName`, `description`, `shortDescription`) in
  `translations/<locale>.json` is shown wherever an installed module is listed and on the marketplace, in the reader's language. A
  translation file that holds only the `module` block names the module and does not declare a language. `module pack` and
  `module validate` warn when a declared language lacks one of them.
- **`module validate` and `module pack` check `ui/dashboards.json`** the way install does: tile count, type, grid bounds (`h` ≤ 24,
  `y + h` ≤ 240), overlap, `config` shape and text values. A markdown tile with a non-text `body`, or a language map in a
  section-header, is refused at pack instead of installing a module folder that opens as a 500 (#1821, #1825).

### Changed

- The default marketplace URL is `http://_.localhost:5180` (was `http://localhost:5003`); `DFORGE_MARKETPLACE_URL` still overrides it.
- NuGet packages updated within their current major versions; `System.Formats.Cbor` 10.0.16 (a vulnerability fix).

## [0.2.54] — 2026-12-09

`cli-v0.2.54`. The `admin` system module is **1.41.0** (was 1.40.3); `metadata` is unchanged (**1.21.1**).

### Added

- **Flow diagrams and committed module pictures:** `module diagram` draws a diagram file of `kind: "flow"` (lanes of steps, links, boxes
  below) into `assets/<code>.svg`, once per supported locale, and `--check` fails when a committed picture is out of date with its
  source; `--list` and `--stdout` serve editors. `module pack` ships the committed pictures and never draws them. The marketplace shows
  the data model in a tab of its own.
- **A formula column can take its dropdown options from a column domain:** `domain` on an `F` column gives it the domain's control,
  option list and option translations, and it stays computed. It needs a non-blank `formula`; `domain` on `R`, `S`, `Q`, `G`, `A` or
  `L` is still refused.
- **A print template's title can be translated:** `print_templates.<code>.label` in `translations/<locale>.json` is stored at install and
  `print.getTemplates` returns it in the reader's language (`"dForge".print_template.res_id`, admin 1.41.0).
- **The Features tab of a module page** describes views, prints, actions, roles, jobs, settings and numbering instead of listing codes.

### Fixed

- A column path ending on a reference (`contract.contract_type`) reads the referenced entity's display text instead of coming back
  empty (candy #114).
- A formula column that reads a setting has its value on the server, in every read path (#1742).
- A timestamp read by a DSL script no longer depends on the server's time zone (#1722).
- A posting from lines records the state row's key in the journal; a `totals` cache row holds 0, not NULL, on the side nothing moved
  through (rebuild with `dforge register rebuild-totals` before making a cache column NOT NULL); seed data fills a `time` column.
- A repeated Stripe event with a fine-grained period end no longer adds a billing history row.

## [0.2.53] — 2026-12-07

`cli-v0.2.53`. The `admin` system module is **1.40.3** (was 1.40.2); `metadata` is unchanged (**1.21.1**).

### Added

- **`touched('entity')` in actions and function libraries (#664):** after a raw `query()` / `callProc()` write it names the entity
  that changed, so open grids and cards refresh at commit. A module that calls it needs this CLI: an earlier one fails
  `module validate` and `module pack` with "'touched' is not defined".
- **`select()` reads aggregates, `groupBy` and `having` (#664):** `'count(*) as n'`, `sum`, `avg`, `min`, `max` and
  `count(distinct …)`; `query.run` takes `having`, `limit` and `count_distinct`.

### Fixed

- **`ua-accounting` 0.1.6:** the posting actions failed with "relation does not exist" because `query()` named tables
  `ua_accounting.<table>`, while the schema is `ua-accounting` (#664).
- The live event stream is gated by the user's Select rights and recovers after a lost connection (#1432).

## [0.2.52] — 2026-12-06

`cli-v0.2.52`. The `admin` system module is unchanged (**1.40.2**), as is `metadata` (**1.21.1**).

### Added

- **`module pack` / `module validate` warn about a poor module page (#1759):** a module whose page would show too little is
  named in the warnings.
- **`module pack` / `module validate` warn about an untranslated description (#1832):** a view, action, report, setting or
  register whose `desc` is missing or empty in a declared locale is reported with the file and key.
- **A script stores a `printPdf()` file on a record:** `insert()` / `update()` take the result for a file or image column.

### Changed

- **A roll-up over a set named as `module.entity`, or over a hyphenated module, installs or is refused consistently (#1734).**
- **A date, time or timestamp default is seeded as the wall clock, not as a UTC date (#1137).**
- **A datetime parameter's formula default and its `now()` / `today` bounds use the viewer's clock, not UTC (#1766).**
- **A balance register whose state table is not unique over the dimensions is refused at install (#1739).**
- **An installed module shows its README in the interface language (#1773).**

### Fixed

- The "Unsubscribe" link of a notification email opens the page instead of a 404 (#1820).
- Two sets over one entity each list their own rows on a card.

## [0.2.51] — 2026-12-01

`cli-v0.2.51`. The `admin` system module is **1.40.2** (was 1.39.0); `metadata` is unchanged (**1.21.1**).

### Added

- **A module ships its default dashboard (`ui/dashboards.json`):** at most 10 tiles of `kpi`, `chart`, `pivot`, `markdown` and
  `section-header` on the 12-column grid. Pack and install check the file's shape and the entities its tiles name; install
  replaces the module's default tiles and never touches a user's own copy. A file that declares no tiles is accepted.

### Changed

- **A text too long for its column names the field (#1810):** a DSL `insert()` / `update()` or a record write that exceeds
  a `varchar(n)` limit now fails with `VALUE_TOO_LONG` («'Code' can hold at most 10 characters.», in en, de and uk) instead of
  the database's own message.

### Fixed

- **`module test` shows the error of the step that failed (#1763):** when a step fails and no `error` or `refused`
  expects it, the test fails with `A step failed with CODE: message` before any `count` or `record` check reads the data,
  instead of a check failing on what the skipped steps left. `error` and `refused` are checked first.

## [0.2.50] — 2026-11-27

`cli-v0.2.50`. The `admin` and `metadata` system modules are unchanged (**1.39.0**, **1.21.1**).

### Added

- **Color rules on a kanban, a gallery and a file library (#1769):** `viewConfig.colorRules` there is checked at pack and
  install as on a grid and a list; a library rule needs `wholeRow: true`.
- **Kanban `viewConfig` `groupByOptions` and `laneTotals` (#1728):** checked at install against the entity's columns.
- **Entity `color`:** a hex colour for an entity's references and list rows.

### Changed

- **`module validate` checks `"$name.column"` in a module test (#1779):** a name no step or given block has given, a
  record where a column is wanted, and a column the entity lacks are reported before the run; the run's own message names
  the missing record or column instead of blaming `$as`.
- **Install refuses wrong `colorRules` and `viewConfig` keys, as pack does (#1787).**
- **A package file with a value of the wrong type** (an entity colour written as a number) **is refused with a message, not
  HTTP 500 (#1780).**

### Fixed

- A checkbox column added by an extension of another module's entity gets its default (`false`) on old rows and on rows the
  host module inserts (#1578).

## [0.2.49] — 2026-11-24

`cli-v0.2.49`. The `admin` system module is unchanged (**1.39.0**); `metadata` is **1.21.1** (the `checklist` set field type).

### Added

- **`module validate` reads module tests further (#1162):** a `register` check must name an accounting register of
  `registers.json` in full (`gl.ledger`) with a `resource` it declares; a `query` check must name an entity of the module,
  and every column its `columns`, `filter` and `sort` name must be one of that entity's (a `count`'s `where` too); a step's
  `"$as": { "q": "quote" }` must name an entity the module has. An `insert` with an object `$as`, or another step with a
  string one, is reported.
- **Matrix date axis `grain`:** `month`, `quarter` and `year` beside `day`, each with its window (`day`/`week`,
  `month`/`year`, `quarter`/`year`, `year`/`years`). Pack and install refuse an unknown grain or a window that does not go
  with it, naming the view (#1570, #1750).
- **`checklist` set field type and `params.todo`:** a set column shown as a checklist on a card; a yes/no column with
  `params.todo: true` is the one it ticks (#1572).
- **Color rules on a grid and a list:** `viewConfig.colorRules`. Pack and install refuse a column the entity does not
  define, an operator the server cannot translate, a rule with no `when` or with neither `bg` nor `fg`, and `colorRules` on
  another view type.

## [0.2.48] — 2026-11-23

`cli-v0.2.48`. The `admin` and `metadata` system modules are unchanged (**1.39.0**, **1.21.0**).

### Added

- **`module test` checks a report by its code:** `{ "report": "code", "dataset"?, "params"? }` in a test's `expect` runs
  the report as the test's user (another module's as `"crm.sales_funnel"`) and matches the rows of its dataset like a
  `query` check. `dataset` is required when the report has more than one; a result cut at the row cap or run with
  warnings fails the check. `module validate` checks the report and dataset against `ui/reports.json` (#1162).

## [0.2.47] — 2026-11-20

`cli-v0.2.47`. The `admin` and `metadata` system modules are unchanged (**1.39.0**, **1.21.0**).

### Added

- **DSL `fmt(value, fieldType, precision?)`** tags a message value as `currency`, `number`, `percent`, `date`,
  `datetime` or `time`, and the message writes it for the reader as a grid column of that type is shown:
  `info('Paid {amount}.', { amount: fmt(total, 'currency') })` reads `1 300,90` for a uk-UA reader and `1,300.90` for an
  English one. The text and its translations stay a plain `{amount}`. `module validate` knows the built-in.
- **A register query column takes `before`** in place of `asOf`: the balance up to the record's moment, exclusive, so the
  record's own movements are not in it (#1726).

### Changed

- **A date action parameter is written as a date in a message.** ISO text from a `date` or `datetime` parameter, whole
  or with a zone, follows the reader's date format and clock; other text is written as given.

### Fixed

- **`DATE(v)` drops the time of day** and `DATEDIFF(…, 'DAY')` between calendar dates no longer loses a day to daylight
  saving (#1182). A formula that relied on `DATE(v)` keeping the time changes result.

## [0.2.46] — 2026-11-19

`cli-v0.2.46`. The `admin` and `metadata` system modules are unchanged (**1.39.0**, **1.21.0**).

### Added

- **`module pack` draws the module's data model** from its entities and adds it to the package as
  `assets/data-model.svg` (a box per entity, an arrow per reference column; other modules' entities in the accent
  colour). A module's own `assets/data-model.svg` is kept, and a single-entity module gets none. Show it in the README
  with `![Data model](assets/data-model.svg)`. `module diagram <path> [--out file.svg]` prints or writes the same SVG.
- **`module pack` and `module validate` warn about a missing README per language.** A locale in `supportedLocales` with
  no `translations/README.<locale>.md` gives `No README for de-DE: readers in that language get the English page`.
  Never an error: the marketplace page falls back to `README.md`. The files travel in the package, and a publish stores
  them so the marketplace, dforge.io and the in-app dialog show the reader's language.
- **Module tests run SQL** in a `given` block and an expectation (`{ "sql": "…" }`), through `test.sql`, only in the
  test's temporary workspace; with `--shared` the test fails and says so.

### Changed

- **A value in a message is written for the reader.** A date, time or number a module puts into `info()`, `warn()` or
  `error()` follows the reader's date, time and number format (Settings → Date, time & numbers), on top of their
  browser's locale; a placeholder may name a format, `{total:n2}`, `{date:D}`. A whole number keeps its plain digits.
- **A trigger's refusal shows the module's own sentence.** An `error()` raised by a synchronous trigger is shown as
  written, not inside the platform's "Blocked by …" frame; the code stays `TRIGGER_ACTION_FAIL`. A failure the module did
  not word keeps the frame.

## [0.2.45] — 2026-11-18

`cli-v0.2.45`. Installing into a tenant takes its `admin` system module to **1.39.0** and its `metadata` system module
to **1.21.0**.

### Added

- **A module declares its secrets** under `secrets` in the manifest (`label`, optional `description`). Once declared, a
  fixed-string `getSecret('x')`, `fetchMail({ secret })` or webhook `secretCd` naming an undeclared code fails
  `module validate`, pack and install. A secret can also have a value per folder, resolved like a setting.
- **`notify(userId, message, { entity, recordId, caption? })`** links the notification to another record, in a folder
  where each recipient can read that entity.
- **An entity can switch off "+ Create" in the lookups pointing at it** with `"lookupCreate": false`; a Reference
  column's `params.lookupCreate` overrides it for one lookup. A module-wide `lookupCreate` in the manifest is refused.
- **A module opens its own card layout by default for another module's entity** (`isDefault: true` on a layout for that
  entity applies in the module's folders only). A layout can be saved private to its owner.
- **Module tests** (`module test`, `module validate`): checks over rows with `query` and `register`, `$as` to name the
  record a step added, and `test.sql` for SQL in the temporary test workspace. A truncated register, a `precision`
  outside 0 to 28 and a query that returned warnings now fail the test; a test workspace past its expiry is refused.
- **Record watching:** a card toggle to follow a record, a Watched records list and a per-recipient link in each
  notification.

### Changed

- **A library function of another module** reads that module's own settings, secrets and number prefixes.
- **Upgrading a host module keeps the items a bridge merged into its menu.** An upgrade that turns a module into a
  bridge removes its old folders, and a bridge upgrade with no host no longer makes a tenant group a host.

### Fixed

- **A roll-up (`G`) column an extension adds to another module's entity** is kept current by a trigger on the
  extension's child table; a same-row `G` expression on an extension is refused at pack.
- **"Apply to all entities referencing"** on a folder filter saves when an entity references the parent twice.

## [0.2.44] — 2026-11-16

`cli-v0.2.44`. Installing into a tenant takes its `admin` system module to **1.35.1** and keeps its `metadata` system
module at **1.20.0**.

### Added

- **Excel export templates.** A module ships `.xlsx` workbooks under `export_templates/`, bound to an entity in
  `ui/export_templates.json` (`entityCd`, `file`, optional `description`). Install stores them, replaces them on
  upgrade and removes them when the package stops declaring them; a template the tenant uploaded is never touched.
- **`exportXlsx(entity, templateCd, { filter, orderBy, fileName })`** in an action fills a template with the entity's
  rows, under the caller's rights, and hands the workbook over as the download. It returns `{ url, fileName,
  recordCount }`, counts against the download limit and is refused in a scheduled or background run.
- **A report's panel titles can be translated** in a locale file under `reports.<cd>.panels`, keyed by the authored
  title.
- **`$[setting]` in an action's `canExecute`** installs and works; it is resolved for the folder of the call. A setting
  set nowhere reads NULL.
- **A marketplace pack installs in the background**, so a pack with demo data no longer depends on one long request.
- **Marketplace descriptions** hold up to 1000 characters, are cut at a sentence and refresh on every publish; the
  manifest may carry `shortDescription`.

### Changed

- **Upgrading to an entities-only module removes its folder and menu.** A version that stops declaring
  `ui/folders.json` and `ui/menus.json` no longer leaves the old folder in the sidebar. A menu item a user authored is
  kept.
- **Installing grants the installer a module's roles in folders that cut inheritance.**
- **A failed file delete is retried with backoff**, and the sweep of orphaned files skips an object store that another
  workspace's entry shares.
- **Jint 3.1.0 to 4.18.0** (the action DSL engine), MiniExcel 1.47.0, CsvHelper 34.0.0. A CSV import error names the
  line a record starts on.

### Fixed

- **"Is empty" / "is not empty" on a reference with a NOT NULL key** match a key with no target row, in reads and in
  row filters alike.
- **`$[setting]` is not read as a `[field]`** by the DSL parser, so it no longer raises a field-name diagnostic.
- **Validation messages on the card** follow the user's language.

## [0.2.43] — 2026-11-12

`cli-v0.2.43`. Installing into a tenant takes its `admin` system module to **1.33.0** and keeps its `metadata` system
module at **1.20.0**.

### Added

- **A workspace can keep its files in S3** (AWS or an S3-compatible store). The stores are entries under `providers` in
  the workspace's `file_storage_config`; `defaultProvider` picks the store for new files and a file column can choose
  another with `params.storage.provider`. Admin 1.33.0 stores a print archive's file as one `file` value, the shape a
  file column holds, and converts the existing rows.

### Changed

- **`tenant backup` refuses files in any non-local store.** The archive holds the local file root only, so a workspace
  with an S3 store beside a local default, or a default switched back to local, is refused with files included
  instead of producing an archive without its S3 files. `--no-files` still backs up the database alone.

### Fixed

- **`tenant restore` keeps the workspace's file stores.** The restored `file_storage_config` is the archived one with
  only the local `rootPath` repointed; it was replaced by a plain local config, which dropped each store's bucket,
  prefix and credential reference and left the restored rows pointing at nothing, `--no-files` included. Restoring
  beside a workspace that still exists shares its bucket and prefix until repointed, and now warns about it.
- **A large company logo no longer cuts a printed document short.** A single value over 1 MiB, such as a base64 logo,
  was truncated mid-attribute by the template engine.

## [0.2.42] — 2026-11-10

`cli-v0.2.42`. No change to the system modules a tenant install carries.

### Added

- **A report param can be bounded by another.** `"date_to": { "params": { "min": "@date_from" } }` keeps a period's
  end from preceding its start; `max` bounds from above. `module validate`, `pack` and `install` refuse an `@` naming
  no param of the report, or the param itself.
- **A report lookup whose entity another param picks.** `"link": { "entity": "@p_kind1.target_entity" }` lists the rows
  of the entity whose code that column holds on the row picked in `p_kind1`. Install refuses a malformed or unknown
  reference, a source that is not a lookup on a fixed entity, a column that entity lacks, and an `otherKey`.
  Report params only.
- **`ocrExtract([doc], 'platform')`** calls the deployment's own OCR service; the `ocr` gateway module holds one OCR
  setting for every module, and a setting's `label` and `desc` are stored and shown on the settings page.

### Changed

- **Param rules are enforced when a report or an action runs**, not only in the dialog: a missing required param, or a
  value outside `min` / `max` / its `@other` bound, is refused naming the param.
- **A write the database refuses in an action reads as the refusal**, translated into the user's language, without the
  "Script execution error:" prefix.
- **`action.execute` returns `{ "results": [ ... ] }`**, one typed entry per execution (breaking for a caller outside
  this repo that read the flat `messages` / `records` / `downloadUrl`).

### Fixed

- A chart's drill-through filters by the value, not by its label; an empty bucket matches null and `''`.
- A module's own entities in DSL resolve with the module schema, not only the entity name.

## [0.2.41] — 2026-11-09

`cli-v0.2.41`. No change to the system modules a tenant install carries.

### Fixed

- **A local tenant URL works on Windows.** `--url http://acme._.localhost:5179` failed with "No such host is known",
  because the Windows resolver knows only `localhost` itself. The CLI now connects any `*.localhost` host to the loopback
  (`::1`, then `127.0.0.1`) and keeps the Host header, which picks the tenant. A configured proxy
  (`HTTP_PROXY`, system settings) is bypassed for those hosts and still used for every other, credentials included.
- **A bad URL or a dead connection reads the same in every command.** A URL .NET cannot parse reports
  "Malformed URL" instead of a stack trace, and a timeout or failed connection gets one message, in `module install`,
  `data` and the remote module commands alike.

## [0.2.40] — 2026-11-08

`cli-v0.2.40`. Installing into a tenant takes its `admin` system module to **1.32.0** and keeps its
`metadata` system module at **1.20.0**.

### Changed

- **A field rule that cannot work is refused.** A `params.fieldOptions` rule (`canEdit`, `foreColor`, `backColor`) on a
  column or on a column domain that does not parse (not-equal is `!=`, not `<>`) or calls an unknown function fails
  `module validate`, `module pack` and install. Before, only validate and pack looked at a column's rule, and none looked
  at a domain's, so such a rule was stored and then dropped silently in the browser. A module that ships domains and no
  entities is checked too.

## [0.2.39] — 2026-11-04

`cli-v0.2.39`. Installing into a tenant takes its `admin` system module to **1.31.1** and keeps its
`metadata` system module at **1.20.0**.

### Added

- **`module test <path> --url <workspace>`** runs a module's `tests/*.test.json` over the API as the signed-in user:
  `insert` / `update` / `delete` / `action` steps, and `record`, `count`, `error` and `refused` expectations. It runs in
  the module's own folder (`--folder` overrides), reports with `--reporter console|json`, and exits 1 when a test fails.
  A step or expectation it does not support fails the test rather than being skipped. Tests commit and leave their
  records behind, so use a fresh test workspace. `action.getEntityActions` now returns each action's `actionCd`, which
  the runner needs, so the API must be on this release too. Guide: `docs/modules/module-tests.md`.
- **A dependency contract lists print snippets:** `deps/<provider>.json` takes `"snippets"`, the provider's snippets the
  module's templates include as `{% include '<provider>.<snippet>' %}`. It counts as consumption, so a contract with only
  snippets is valid. Validate, pack and install refuse an include of a snippet whose module is not a dependency or that
  the contract does not list, and install refuses a listed snippet the provider does not ship.

### Changed

- **`module validate` refuses `parentField` on a grid or list view.**
- **Writes outside the API follow the entity's audit level:** a scheduled job's `update()`, a synchronous trigger action,
  a background action or raw SQL logs `basic`, `fields` or `full` detail as the entity's `auditHistory` says, and nothing
  for an entity with no level (#1502).

### Fixed

- **Zoneless date-times** are read in the caller's time zone for `timestamptz` and `timetz` columns.

## [0.2.38] — 2026-11-02

`cli-v0.2.38`. Installing into a tenant takes its `admin` system module to **1.31.0** and keeps its
`metadata` system module at **1.20.0**.

### Added

- **Query columns (`columnType: "Q"`):** a read-only list of rows a record reads, shown on the card beside its
  sets and readable by a print form. It reads a balance register as of the record's date, or a query whose
  `@name` filters are filled from the record; `params.viz` shows the rows as a report visualization.
  `data.getQueryColumn` returns them with the reader's rights. Install refuses an unknown register or entity,
  a missing `asOf`, an unfilled or extra `@param` and a `viz` without a `type`; a data view column and a
  report parameter source refuse a Q column (#1584).
- **`SLICE()` follows one reference:** a resource or a dimension may be a path one hop deep
  (`'person_id.name'`, `'employee_id.person_id'`). Install refuses a path through a column that is not a
  reference's key; `module pack` refuses more than one hop (#1585).
- **Print:** a template's `pageSettings.culture` also formats `_fmt.<column>` in browser print and preview;
  `module pack` refuses a name that is no culture name. The math filters take a numeric string, lists answer
  `.first` / `.last`, and `format_date` takes `%-m %-d %-H %-I %-M %-S`, `%y` and `%%`.
- **Workspace settings:** a time zone, and **Require two-step verification**. `auth login` meets the second
  step (authenticator code or recovery code) of an account that has one.

### Changed

- **`canExecute` is enforced in full on `action.execute`:** arithmetic, `IN`, `BETWEEN`, formula functions and
  `[ref].[col]` are computed in SQL, and a condition the server cannot compute refuses the action. Install
  rejects `$[setting]`, `SUM` / `COUNT` / `AVG` and unknown functions in `canExecute`, so a module using them
  stops installing.
- **Posting:** a direct `data.insert` / `data.update` that flips a register's state flag needs `E` on the
  register's `postAction` / `unpostAction`. A binding with neither gets a pack / validate warning.
- **Background actions** run `isTransacted` in one transaction and are re-admitted at run time.
- **Print and queries no longer fail** on a formula PostgreSQL refuses, a loop over 1000 lines or an
  unparseable formula; a set prints its rows in the order of every key column.
- **`idempotencyKey` in `logic/jobs.json` is documented as reserved,** not enforced.

### Fixed

- **`SLICE()`:** `+` concatenates over `IF` / `COALESCE` / `SLICE` text, and a register on a computed column is
  refused.
- **Time zones** resolve `Europe/Kyiv` on Windows 10.
- **Action buttons follow a language switch** without a reload (#1548).

## [0.2.37] — 2026-10-29

`cli-v0.2.37`. Installing into a tenant takes its `admin` system module to **1.30.2** and its
`metadata` system module to **1.20.0**.

### Added

- **`SLICE('module.register', 'resource', date, 'dimension', value, …)`** in `F` column formulas reads an
  information register's value on a date, so a print form prints each line's price on its document's date. Install
  checks the register, resource and dimensions; `G` columns refuse it.
- **Grid and list grouping:** a `grid` or `list` view's `viewConfig` can ship `groupByField`, `groupByOptions` and
  `collapsedGroups`; pack and install check them (each named column is a dropdown, flags, reference or user column).

### Changed

- **Print responses carry `warnings`** for what printed empty, and an upgrade deletes the print templates a package
  no longer declares.
- **DSL `module.entity` takes the module code;** install refuses a taken schema.

## [0.2.36] — 2026-10-25

`cli-v0.2.36`. Installing into a tenant takes its `admin` system module to **1.30.1** and its
`metadata` system module to **1.20.0**.

### Added

- **DSL `attachText(content, fileName, encoding?, mimeType?)` / `attachBase64(base64, fileName, mimeType?)`**
  build a file for `sendEmail()`'s fourth argument and keep its own type (an `.ics` as `text/calendar`).
  Unlike a `printPdf()` file they have no owner, so a scheduled job can attach them. They share the per-run
  file limit with `downloadText()` / `downloadBase64()`; a job whose email exceeds 5 files or 10 MB fails.
- **Sign in with a passkey.** `auth login` can use a passkey, and no longer offers one the account does not
  have.
- **Account reads can leave loaded postings out by document key.** A register that names `importedKeyField`
  lets `getAccountBalance` / `getAccountTurnover` `exclude` one document or an array of them.
- **A user column reads like a reference in actions:** `[owner_id].[email]` and `[owner_id].[full_name]`
  (#1499).
- **Modules ship action param sets**, and the run dialog evaluates saved param values.

### Changed

- **Install warns on a dropdown value outside the list,** and a write is validated against the list. The test-data generator no longer produces such values.
- **`downloadText()` / `downloadBase64()` files are saved through the authenticated API** (#1526).
- **`notify()` record links open in a folder the recipient can access** (#1483).

### Fixed

- **`auth login` answers Esc** when started from the VS Code extension on macOS and Linux; it reads the key
  from the terminal.
- **Import:** an ambiguous reference in one row no longer loses the whole file (#1527).
- **System modules keep a migration ledger,** and the DSL compiler handles indexing after a call.

## [0.2.35] — 2026-10-21

`cli-v0.2.35`. Installing into a tenant takes its `admin` system module to **1.26.0** and keeps its
`metadata` system module at **1.18.3**.

### Added

- **DSL `printPdf(entityCd, key, templateCd)`** renders a print template to a PDF as the current user and
  returns the archived file as a descriptor. `sendEmail()` takes a fourth argument, a `printPdf()` result
  or an array of them, to attach. The compiler checks the entity argument; a scheduled job or a background
  action cannot use `printPdf()`, and a scheduled job's email with attachments fails.
- **DSL `downloadText(content, fileName, encoding?, mimeType?)` / `downloadBase64(base64, fileName,
  mimeType?)`** hand the user a file the script built, in any code page (`windows-1251`, `cp866`, …).
  Both return the signed download URL, so a background run can pass it on in `notify()`.
- **Stored-procedure column headers translate** under `storedProcedures.<sp_cd>.columns.<column_cd>.label`.
  `module pack` and `module validate` require one per declared column for each non-English supported
  locale; install only warns, also when a translation names a column the module lacks. `module export`
  writes them back.
- **A print form reads a set of a document's line** (`{% for a in l.attributes %}`), one level deep.

### Changed

- **A module installs the same from a Windows checkout.** Every file of a package is read with its line
  endings normalised to `\n`, and the DSL compiler, DDL and validation messages end lines with `\n`
  instead of the platform's newline. A `.dsl` template literal no longer keeps a `\r`.
- **A printed set needs Select on its entity**, as `data.get` does. A set the user cannot read prints
  empty. `print.render` and `print.renderPdf` check Select on the printed entity.

### Fixed

- **A request filter with an unknown operator is refused** (`INVALID_REQUEST`, naming the operator, its
  column and the valid set) instead of being dropped with a warning. A script filtering with
  `{o: 'like'}` used to read, and could delete, every row. `mask` is SQL `LIKE`.
- **An action saves a field on a record keyed by a `uuid`.** The write-back bound the key as text and
  failed with `operator does not exist: uuid = text`; a digits-only `varchar` key failed the other way.
- **`update()` posts and unposts through the register engine**, in a trigger action and in a background
  run: a background `update()` that sets a posting state opens its own transaction. A refused posting
  rolls the host's write back. (#1448)
- **Print forms:** dashed `{%- comment -%}` blocks no longer print on the server, and a currency column
  shows its glyph (`€`, `$`, `₴`) instead of the ISO code.

## [0.2.34] — 2026-10-19

`cli-v0.2.34`. Installing into a tenant keeps its `admin` system module at **1.24.0** and its
`metadata` system module at **1.18.3**.

### Changed

- **A local `module install` says that a running API still serves its cache.** A local install writes
  the tenant database directly, so a running API keeps its cached action scripts and entity metadata
  (register bindings included) until those entries expire or it restarts. The CLI now prints a warning
  after every local install that changed something. An install over `--url` invalidates the cache and
  prints nothing.

### Fixed

- **The test-data generator treats `int` as `int4` and `cuid` as `int8`**, like the rest of the core.
  Binary `COPY` needs the exact wire type, so a column declared `int` or `cuid` used to be sent in
  the wrong width and the load failed with "incorrect binary data format".
- **A generator failure names the table and column.** Postgres' own message named neither; the error
  now carries the table, the SQLSTATE and the `COPY … line, column` context.
- **DSL `insert()` / `update()` write a string into a `uuid` column as a uuid.** The string used to
  reach Postgres as text, which does not assign to `uuid`. A string that is not a uuid now fails
  naming the column.
- **A text that looks like a date stays text in a text column.** A `yyyy-MM-dd` string written by a
  script to a `varchar` / `char` / `text` / `citext` column was turned into a timestamp, and a
  `varchar(10)` column then refused its 19-character rendering (#1463).
- **Print forms: Scriban 7.2.5 → 7.5.1**, with the upstream bug fixes since. Shipped forms render
  unchanged. `blank` and `empty` are still not Liquid on the server; test emptiness with
  `{% unless x %}` or `x != nil`.

## [0.2.33] — 2026-10-19

`cli-v0.2.33`. Installing into a tenant keeps its `admin` system module at **1.24.0** and takes its
`metadata` system module to **1.18.3**.

### Added

- **`register rebuild-totals --cache totals|analytic|all`** picks which cache to rebuild (default
  `all`). It prints a line per cache rebuilt and fails when `analytic` was asked for and none was
  rebuilt (the register has no analytic cache, or the API predates it).
- **Analytic totals.** An `accounting` register may declare `analyticTotals`: a second cache keyed by
  the analytic slots too, for the accounts whose chart flag is true. Posting maintains it; a write to
  the journal around posting, or a changed flag, marks it stale until it is rebuilt (a module install
  does that). `getAccountBalance` / `getAccountTurnover` read it for a flagged account when every
  filter and grouping is a cached dimension or an analytic of the account.
- **`lineDateField` on an `A` column** dates each line's movement by a line column instead of
  `dateField`. Needs `lineEntity`; `pack` and `validate` refuse it without `dateField`, with
  `periodDimField`, or when `lockedLineFields` / `groupLinesBy` omit it.
- **`module install --allow-rewrite`** (`allowRewrite=true` on `POST /api/modules/import`) consents to a
  changed column type rewriting a table larger than 1 GB.

### Changed

- **A type change on a large table is cheaper and asks first.** The columns of one table are checked in
  a single scan, a widening that cannot fail (a wider `varchar` or integer, a `numeric` keeping its
  digits) is not read, and the check, the conversion and the `NOT NULL` backfill run under the
  maintenance timeout. A rewrite of a table over 1 GB is refused before any row is read unless
  `--allow-rewrite` is given; the install log names every table a change rewrites, with its size.
  Marketplace and Studio installs cannot consent and are refused.
- **A system-module upgrade re-applies the `"dForge"` functions** from the tenant schema after its
  migrations, and `module upgrade-all` reports "re-applied functions".

### Fixed

- **Reference JOINs honour the target entity's row filter**, in the query builder and in print forms.
- **Print forms** load a child set wherever the template uses it (sorted, counted, `lines.first`), and
  read formula columns from SQL like `data.get`.

## [0.2.32] — 2026-10-15

`cli-v0.2.32`. (0.2.31 reached npm as a wrapper without its platform binaries and is unusable; use 0.2.32.) Installing into a tenant takes its `admin` system module to **1.24.0** and its
`metadata` system module to **1.18.2**.

### Added

- **`module validate --fix`** adds the missing prefix to a `roles.json` rights key. It rewrites a key
  only when it is not an entity of the module and names exactly one action, stored procedure or
  report; a typo, a dependency's object or a code two kinds share stays an error. `--dry-run` prints
  the edits without writing, `--json` lists them as `fixes`. It needs a module directory, not a
  packed archive.
- **`register rebuild-totals --register <module.register> [--from --to]`** rebuilds a register's
  `totals` cache whole or over a range of periods. Every cached journal now marks its cache stale when
  it is written other than by posting (a bulk load, a migration, raw SQL), and until a full rebuild
  every cached read goes to the journal. A module install whose cache is marked rebuilds it.
- **Partial and unique indexes.** An entry in `indexes` takes `"where"` (a SQL condition) and
  `"unique": true`, which together give uniqueness among the rows that are not deleted.
- **`periodGuards` on an entity.** A closed period locks a document that posts to no register: the
  platform fills the document's period column from its date and makes it a foreign key.
- **Accounting reads take `options`.** `getAccountBalance` / `getAccountTurnover` accept `groupBy`,
  `exclude` and (balance) `before`.
- **Audit purge.** `audit.purgeEntity` deletes one entity's audit history so the entity can then be
  deleted; purges and audit-level changes are recorded in `audit.audit_event`.
- **An `ai` module** (`modules/ai`) is a DSL function library other modules import for an LLM call.

### Changed

- **`pack` and `validate` refuse a roles rights key without its prefix** (`action:`, `sp:`,
  `report:`) when it names an action, stored procedure or report. It used to install with the grant
  silently dropped. The install warning says which prefix is missing.
- **An upgrade changes the tables, not only the metadata.** Column types, foreign keys, unique
  constraints, checks and indexes are recreated to what the manifest declares; a value that does not
  fit a new type refuses the upgrade, naming the column and an example, and nothing changes.
- **An upgrade takes away what a module stopped declaring:** a removed register binding's guard
  triggers, a removed `numberSequence` (switched off, its counter kept) and a removed action. A job
  or trigger naming an action the package does not declare fails the install.
- **A period the calendar lacks counts as closed**, and a `periodDateField` of type `timestamptz` is
  refused: use a `date`.
- **Module install and uninstall refuse a tenant whose system schema is ahead of the binary.**

### Fixed

- **A background action that sets a register state flag posts** as an inline one does, instead of
  failing with DF006.
- **A balance register with a `date` dimension** posts a second time instead of failing with
  `dimN of type System.DateOnly cannot be used as a parameter value`.
- **A number-literal formula** (`0.25`, `8`) becomes the column's DB default, and **a setting default**
  (`$[setting]`) fills a column an insert leaves out.
- **`before` and `getSlice`** cut at the document's instant in any time zone.
- **An id generator no longer throws "Clock moved backwards"** when the system clock steps back.

## [0.2.30] — 2026-10-13

`cli-v0.2.30`. Installing into a tenant keeps its `admin` system module at **1.23.0** and its
`metadata` system module at **1.18.1**.

### Added

- **Field-change reactions.** An entity file may declare `reactions`: rules that suggest a stored,
  editable value when the user edits another field, from a formula or from a `logic/functions`
  function (`"call"`). `pack`, `validate` and install check every column, formula and function.
  A bridge module may declare them in an extension file on its host's entity, calling its own
  functions; the host columns a rule names go in `deps/<host>.json` as `reaction:<code>`. A reaction
  `code` can no longer contain `.`.
- **Accounting registers: red storno.** An `L` column binding opts in with
  `"validation": { "storno": true }` to post negative amounts on the same side as the entry it
  reverses. Install refuses `storno` on a column that is not an accounting ledger column.
  `requirePositiveAmounts: false` is deprecated.
- **Dependency contracts accept `function:<library>` provenance.**

### Fixed

- **A document with a register binding over its lines posts when it has no lines.** The binding
  records nothing and the document's other registers post (#1423).
- **DSL:** `Date.now()` and member calls named like a built-in compile untouched (#1420).

## [0.2.29] — 2026-10-12

`cli-v0.2.29`. Installing into a tenant takes its `admin` system module to **1.23.0** and its
`metadata` system module to **1.18.1**.

### Added

- **`module install` says when it installed nothing.** A package whose `version` and
  `dbSchemaVersion` match the installed module used to be skipped without a word and reported as
  success. It now prints `'x' is already at vN — nothing installed (use --force to reinstall)`,
  for a single module, a remote install and a pack, where the members skipped are listed
  (dForge-core #1412).
- **Function libraries.** `logic/functions/*.dsl` holds helpers a module's actions share. A module
  imports another module's functions under `"functions"` in `deps/<module>.json`, and actions and
  libraries call them as `<module>.<fn>()`; `validate` and `install` check the imports.
- **`settings.json` `$constraints`.** Check constraints across a module's settings, enforced by
  `settings.set` / `setMany` / `clear` per folder.

### Fixed

- **A function library that does not compile is reported once**, as its own error, at `pack`,
  `validate` and install. Actions calling into it no longer show undefined names that hid the
  cause. A bare `[name]` in a library is refused with a message saying so.
- **`ref cdy-hr.department` and `domain cdy-hr.x` compile**: a module code may contain `-`. `pack`
  refuses a qualified ref whose module is neither the module, a declared dependency nor a system
  module; install refuses a ref that names no installed entity instead of warning.
- **Upgrade** drops the constraints and reaps the entities a module no longer declares, and
  uninstall drops the schema the manifest names.
- **`query()` in actions** qualifies only the tables of `FROM` / `JOIN` and write targets, and
  leaves CTE names and built-in set functions alone.
- **Declared text action params** reach the script as text.
- **Registers:** unposting honours `allowNegative`; a register column in an `extends` entity is
  refused; a negative-balance refusal says what is available and what was requested.
- **Extension columns** honour period locks, and an extension column's labels can be translated.

## [0.2.28] — 2026-10-07

`cli-v0.2.28`. Installing into a tenant keeps its `admin` system module at **1.21.1** and
takes its `metadata` system module to **1.18.0**.

### Added

- **Register bindings.** `validate` and `install` check the new binding keys:
  - `groupLinesBy`: one movement per distinct value of the named line columns.
  - An `=` expression in `map`, `headerMap` or `dateField`.
  - `dateTrunc` on the binding's date.
  - A quoted constant of any type, in a dimension as well as a resource.
- **Register `label`**, translated under a `registers` section in `translations/*.json`.
- **`recordChangesOnly`** on an `info` register with a `recorder`, and **`absentAs`** on its
  resources.
- **A stored-procedure result column may name a `domain`** (dForge-core#1323) instead of
  restating `fieldTypeCd`, `baseDatatypeCd` and `params`.

### Changed

- **Entity indexes the installer cannot read are refused.** An index is `fields` plus an
  optional `using` (`btree`, `hash`, `gin`, `gist`, `brin`). One written with `columns`, or
  with any other key, was skipped without a word; `validate`, `pack` and `install` now
  refuse it.
- **Register attributes are checked at install.** A binding's `movementMapping` is checked
  against the journal entity, and every NOT NULL journal column without a default must be
  written by every binding.

### Fixed

- A reinstall keeps the module's menu instead of creating a new one and leaving the old one
  empty.
- A summed plain column can become a `G` column on upgrade (dForge-core#1381).
- The first posting for a new dimension combination is refused when it would leave a
  negative balance (dForge-core#1379).
- `addDays()` moves a date taken from a date field (dForge-core#1382). Any value that is
  not a date, a `Date` or an ISO string is now an error.
- DSL: a uuid read from a field is a single key in `getRecord`, `update` and `delete`.

## [0.2.27] — 2026-10-06

Platform 1.28.0 (`cli-v0.2.27`). Installing into a tenant keeps its `admin` system module
at **1.21.1** and its `metadata` system module at **1.17.0**.

### Added

- **Demo data.** `module install --with-demo-data` also loads a module's `demo-data/`
  (sample records), its dependencies' first; without it only `seed-data/` loads.
  `data demo add --module <code>` adds an installed module's demo data later.
  `tenant create --type <production|staging|dev|test>` sets the workspace type: production
  refuses demo and generated data, and an untyped or staging workspace needs `--yes`.
- **`register mark-imported` / `register unmark-imported`** mark documents posted in
  another system, their movements loaded beside them (`--entity`, `--state-column`,
  `--where`, `--source`). A marked document stays unposted and freezes like a posted one.
- **Module upgrade migrations.** `migrations/{version}.sql` in a package runs on an
  upgrade from below that version, inside the install transaction; `validate` and `pack`
  check the file names.
- **Report `label`.** `validate`, `pack` and `install` warn about a report with no
  `label` (its description names it). `validate --json` lists it under `warnings`.
- `init module` binds `registers.json`, `domains.json`, `traits.json`,
  `ui/card_layouts.json`, `logic/stored_procedures.json` and `demo-data/*.json` to their
  schemas.

### Changed

- **A dependency contract against a system module may declare `"entities": {}`**, a pure
  platform-version gate for a feature that introduced no entity.
- **Registers are declared once, in `registers.json`,** and `validate` / `install` check
  the bindings against them (metadata 1.16.0 / 1.17.0).

## [0.2.26] — 2026-09-29

### Changed

- **`isView` / `viewSql` on an entity are refused** by `validate`, `pack` and `install`.
  SQL-view entities were never implemented.

## [0.2.25] — 2026-09-28

Action messages are translatable (dForge-core#1299, platform 1.26.0), and the checks
that say which ones are not yet translated run at `validate`, `pack` and `install`.

Installing into a tenant keeps its `admin` system module at **1.19.1** and upgrades its
`metadata` system module to **1.14.0**, which stores the translated messages.

### Added

- **`module validate`, `module pack` and `module install` warn about action messages.**
  With `supportedLocales` in the manifest: a message a declared locale leaves
  untranslated, and one joined from text and values, which cannot be translated. Always:
  a `messages` entry no script uses, and a `{placeholder}` the call gives no value. The
  warnings never fail the command. `validate --json` lists them under `warnings`.
- **Install stores the `messages` block of `translations/<locale>.json`**, so `info()`,
  `warn()`, `error()` and `exit()` show in the user's language.
- `init module` binds `translations/*.json` to the new translations schema in the
  generated `.vscode/settings.json` and `.zed/settings.json`. The schema is served from
  `@dforge-core/dforge-mcp`, so it resolves once an MCP release carries it.

### Fixed

- **The DSL compiler no longer rewrites text inside strings.** `'via insert()'` compiled
  to `'via __ctx.insert()'`, and `[field]`, `params[x]`, `now()` and `NULL` were rewritten
  inside quotes, template literals and comments too. The compiled output of every script
  without such text is unchanged.
- **An unknown `auditHistory` level fails at load**, on the manifest and on each entity.
  The accepted levels are `basic`, `fields` and `full`; the old schema listed
  `none` / `minimal`, which install rejected with a database error.

## [0.2.24] — 2026-09-27

A check constraint written in formula syntax now fails at `pack` / `validate` time
instead of at install.

Installing into a tenant keeps its `admin` system module at **1.19.1**.

### Changed

- **`pack` and `validate` reject formula syntax in a check constraint `expression`**
  (dForge-core#1263). The expression is copied into a PostgreSQL `CHECK (...)` as is,
  so it must be plain SQL over real column names. Two formula habits are now errors:
  - A `[field]` reference. Install failed with `syntax error at or near "["`. The error
    prints the expression rewritten without brackets:

    ```
    row.constraints.CK_Dates: expression "[end_date] >= [start_date]" uses formula
    bracket syntax. A check constraint is raw PostgreSQL over real column names —
    write "end_date >= start_date".
    ```

  - `= null`, `!= null` or `<> null`. In SQL that is never true, so the CHECK installed
    and always passed. Use `IS NULL` / `IS NOT NULL`.

  Text inside string literals (`'...'`, `E'...'`, `$tag$...$tag$`), quoted identifiers
  and comments is ignored. Array subscripts, `ARRAY[...]` and nested sub-arrays are
  allowed. Install runs the same check.

## [0.2.23] — 2026-09-27

A role that can edit a record but cannot read a lookup's target now gets a warning
at `pack` / `validate` time, and `init` wires up the schema for the new diagram files.

Installing into a tenant keeps its `admin` system module at **1.19.1**.

### Added

- **A warning when a role edits a lookup whose target it cannot read.** A role with
  `I` or `U` on an entity but no `S` on the target of one of its Reference columns
  does not see that lookup on the create/edit form. If the lookup is required, the
  record cannot be saved, and nothing says why. `validate` (text and `--json`), `pack`
  and the local install log now report it and suggest the fix:

  ```
  role 'clerk' can insert/update 'invoice' but has no 'S' on 'crm.customer', the target
  of required lookup 'customer_id'. The lookup is hidden from its forms and the record
  cannot be saved unless the user also holds a role granting it.
  Set "crm.customer": "S" in the role
  ```

  The target is resolved the same way the installer resolves it. A dependency's entity
  is keyed `module.entity`, and the warning also names aliases for the same entity that
  the installer would overwrite. The check never fails the command.

- **`init` binds `docs/diagrams/*.json` to the `diagram` schema** in the generated
  editor settings. A diagram file holds one named entity diagram: which entities it
  draws, where they sit, a `detail` level (`conceptual`, `keys` or `full`), planned
  entities that do not exist yet, and hand-drawn `relations`. Diagrams exist only at
  design time. The installer never reads them.

### Fixed

- **Reinstalling a module with a new version now updates its description** from the
  manifest. Before, the tenant kept the description from the first install.

## [0.2.22] — 2026-09-23

Two things that used to fail only at install time now fail at `pack` / `validate`
time, and `validate` can print JSON.

Installing into a tenant keeps its `admin` system module at **1.19.1**.

### Added

- **`module validate --json`** prints the static checks as one JSON object:
  `module`, `version`, `ok`, `error` (set only when the package did not load),
  `checks` (`name`, `ok`, `message`) and `warnings` (`where`, `message`). The exit
  code is the same as without `--json`. `dforge_module_validate` in dforge-mcp runs
  this command, so the MCP checks exactly the same rules as `pack`.

### Changed

- **`pack` and `validate` reject a column code that starts with `_`.** The platform
  reserves the prefix for URL parameters and print-context keys. Install already
  refused such a column, so authors found out only when an install failed. Every
  offending column is listed in one error.

### Fixed

- **`IF` and `CASE` in a generated (`G`) column formula work.** Before, the formula
  was passed to Postgres unchanged and the install failed. Formulas are now translated
  to SQL, both same-row ones and set aggregates. A formula that cannot be translated
  fails `pack` and `install` with the same message. Before, it was silently installed
  as a plain column. A bare `[field]` inside a set aggregate, functions that read the
  clock or the current user, and (in a stored column) any non-immutable function are
  rejected. Fractional literals keep their source text, so `1.0` stays numeric.

## [0.2.21] — 2026-09-23

An entity's `toString` — the caption its records show in every lookup, picker,
breadcrumb and notification — is now checked at `pack` / `validate` time, and
generated at install time when the entity declares none.

Installing into a tenant brings its `admin` system module to **1.19.1**.

### Added

- **A missing `toString` is generated at install**, and `pack`, `validate` and
  `install` all say which one will be used:

  ```
    ⚠️  2 entities declare no "toString":
       for entity invoice, toString format "{invoice_number} {invoice_date}" will be used
       for entity invoice_line, toString format "{description}" will be used
  ```

  Before, such an entity's records captioned as their raw primary key — a snowflake id
  or a GUID. The generated caption is stored in the tenant; the package is never
  changed. The rules match exact field names (case-insensitive, keeping the field's
  own casing), first match wins:

  1. a number — the `numberSequence` column, `number`, `<entity>_number`,
     `<entity>_no` — with `date` or `<entity>_date` when there is one;
  2. a code (`code`, `<entity>_code`, `<entity>_cd`) with a name;
  3. a name (`display_name`, `name`, `full_name`, `title`, `subject`, `*_name`,
     `*_title`, `label`, `description`);
  4. the code alone;
  5. for a line, its parent reference and line number (`{order} #{LineNumber}`).

  Only visible physical columns are used, never a GUID or surrogate key. When nothing
  matches, the warning says so and records keep showing their key.

  The caption is regenerated on every install, so a later rule change can change it.
  Declare `toString` to pin it.

- **A warning when a declared `toString` names an id no user can read** — a `uuid` or
  `cuid` column, or an `int8` surrogate key.

### Changed

- **A `toString` placeholder that names no field fails `pack`, `validate` and
  `install`.** It used to install clean and render as empty text in every lookup. A
  placeholder that differs from its field only in case, or names a set column, fails
  the same way:

  ```
  ✗ toString placeholders: toString check failed. 1 unresolvable placeholder(s):
  - payment_term: toString "{nmae}" names {nmae}, which is not a field of the entity.
  ```

- **A `user` field in a `toString` renders the user's full name** in lookups, and
  import matches a cell by that name as well as by the id.

### Fixed

- **`admin.webhook_delivery`** captioned as ` #123`: its `toString` named a `{module}`
  field the entity does not have. It is `{event_type} #{delivery_id}` now (admin
  1.19.1).

## [0.2.20] — 2026-09-22

The first release since 0.2.17 that **does** change how modules are packed, validated
and installed. Two authoring surfaces are new (card layouts, record comments), the
stored-procedure declaration file finally has a schema behind it, and several things
that used to install clean and fail at run time now fail at `pack` / `validate` time
instead.

Corresponds to platform **1.24.2**. Installing into a tenant brings its system modules
to **metadata 1.12.0** and **admin 1.19.0**; the platform applies those migrations on
the tenant's first connect after deploy and fails the request if it cannot.

### Added

- **A module ships the form its records open in** — `ui/card_layouts.json`, optional,
  one entry per layout. Without one, every entity's card is an ungrouped dump of its
  columns in `orderNum` order, which is what every module shipped until now.

  ```json
  {
      "employee_profile": {
          "entity": "employee",
          "isDefault": true,
          "layout": {
              "sections": [
                  { "type": "columnGroup", "code": "identity", "label": "Identity",
                    "cols": 3, "columns": ["employee_code", "first_name", "email"] },
                  { "type": "tabGroup", "code": "detail_tabs",
                    "tabs": [ { "type": "set", "code": "leave_requests" } ] }
              ]
          }
      }
  }
  ```

  `entity` is required; `view` defaults to `"default"`. Section headings are
  localizable through `translations/<locale>.json` like every other authored label.

  - **A tenant-drawn layout is still untouchable.** `entity_view_layout` gained a
    `module_id`: `NULL` means the tenant drew it and the installer may not touch it,
    non-NULL means the package declares it and it is recreated on every install. Both
    contracts hold at once — a reinstall cannot destroy a form someone drew by hand.
  - **A layout may lay out another module's entity**, which is why uninstall scopes its
    delete by what the module *wrote* rather than by the entities it owns.

- **`comments: true` on an entity** grows a composer and a thread on the record card —
  markdown body, one level of replies, `@` mentions, author-only editing, soft delete.
  Authored on the entity or in the manifest; the installer flattens both into one
  stored `entity.comments`, exactly as `auditHistory` already worked. A tenant admin
  can override the module's say at run time with the `admin.comments_mode` setting
  (`module` / `on` / `off`), which is folder-scoped like any other module setting.

  The read gate is the same **entity-level** Select check `audit.getHistory` runs, so a
  comment is visible to whoever can read the entity — stated rather than papered over.

- **`logic/stored_procedures.json` is a documented file.** It was the one module-package
  file with no schema, no type and no example: the dataset validator demanded it by name
  and nothing said what went in it ([#1191]). There is a `stored_procedures.schema.json`
  now, and `docs/business-logic/stored-procedures.md` describes the file in full.

- **A procedure's result columns are read off its signature** when the manifest declares
  no `columns` block — the named `RETURNS TABLE (…)` / OUT columns from `pg_proc`, in
  order, each mapped to the field type its PostgreSQL type implies. A declared block
  still wins outright, since it carries labels, widths and `refEntityCd` links a
  signature cannot know. Existing modules pick this up on their next install; no manifest
  change needed.

- **A column can carry its own format rule.** `pattern` / `patternFlags` on a column, or
  `pattern` in a field type's `def_params`, as an **ECMAScript** regex source — the
  browser compiles it too. The `email` / `phone` / `url` rules were regex literals in two
  codebases and are now seeded metadata, so a tenant with its own idea of a valid phone
  number can say so without a release.

### Changed

- **Format and min/max are enforced server-side**, not in the browser alone.
  `data.insert` / `data.update` now run `ValidateFieldFormat` and `ValidateMinMax`
  alongside the required and maxLen checks they already ran — so REST, a DSL `update()`
  and the grid's Bulk Update no longer write straight past both. Both mirror the client
  validator case for case, deliberately: a value the browser accepts and the server
  rejects is unfixable from the UI.

  Still client-only, and worth knowing when you author one: **`params.fieldOptions.canEdit`**.
  Generated posted-document and closed-period locks are DDL triggers and hold wherever
  the write comes from; an authored rule is a formula nothing on the server evaluates at
  write time. It decides whether a control renders read-only and nothing more.

- **Closed-period and posted-document locks are enforced in triggers only.** The C#
  period check is gone; the generated triggers cover actions too, so a lock now holds
  against every write path rather than the ones that happened to route through the API.

- **An SP report param binds as its declared type.** `numeric`, `date`, `uuid`,
  `timestamptz` and the rest of the scalar set now bind as themselves instead of going
  over as text — which did not coerce, so the whole call failed to resolve the function
  (`42883: function … does not exist`). Two consequences at install: a `pgType` outside
  the supported set now **fails the install** naming the supported types, where it used
  to install clean and produce a broken report; and a value that cannot be parsed as its
  declared type is an error naming the param, where a bad number used to bind as `null`
  and run as if the filter had been left empty. `paramCd` (≤ 50 chars) and `fieldTypeCd`
  are checked at install too.

- **`viewType: "master-detail"` is retired.** It sat in the enum with no component behind
  it and rendered a grid. Master/detail belongs in a card layout — `set` sections under a
  `tabGroup` — and level-1 `dataSources` on a data view are documented for what they are:
  **nothing renders them today**, only level 0 is drawn.

- **`tenant restore` names the role the restore will actually create**, not the one in the
  archive. A renamed restore creates a different role, and printing the archived name read
  as "this will rotate the live workspace's credential". It now prints
  `role <planned> (archived: <original>)` when the two differ.

### Fixed

- **A package that passes `validate` can no longer fail the install** on its stored
  procedures. `functionName` and `schemaName` are checked at package load, where every
  install path converges, so `pack`, `validate`, the CLI and the marketplace import all
  report an absent one identically — with the fix spelled out for that procedure. The
  rest of the file (param codes and `pgType`, column codes and duplicates) moved into a
  `StoredProcedureValidator` that both sides call. Previously a guessed-at shape was
  accepted whole by `validate` — it only checked that the *key* existed — and install
  then rejected it as `Invalid SQL identifier for SP 'rpt_item_total' function name: ''`,
  naming neither the property nor the file ([#1191]).

- **`reports.schema.json` declared a field the platform has never read.** Under
  `additionalProperties: false` it had `procedureName`, so editor validation rejected the
  real `spCd` and accepted a name nothing reads. Both the canonical schema and the
  `@dforge-core/metadata` type say `spCd` now.

- **An SP-backed report nobody can open now fails the build.** `report.run` enforces `E`
  on the report *and* `E` on the stored procedure's own sec_object; a module granting
  `"report:x": "E"` and nothing else installed clean and then answered `PERMISSION_DENIED`
  for every user ([#1146]). `ReportSpRightsValidator` fails `module validate` / `module pack`
  when a role in the package grants a report whose `"S"` dataset binds an SP no role grants,
  naming the key to add. This is a hard failure rather than a warning because there is no
  recovery after install: the role-rights admin API lists `object_type IN ('E','A','R')`,
  so a tenant admin cannot grant on a stored procedure by hand. Cross-package directions
  are deferred to install, where every role in the tenant is visible, and warn instead.

- **A report parameter must be spelled exactly as the procedure's `paramCd`.** `report.run`
  resolves each argument by that code alone and neither adds nor strips a prefix, so a
  report offering `customer_id` against a procedure declaring `p_customer_id` binds NULL —
  the filter disappears with no error, which on a customer-scoped report means showing
  every customer's rows. The documented examples used the prefixed form on one side and
  the bare form on the other; they now agree, and the rule is written down beside them.

- **Uninstalling a module whose records anyone had watched failed** on `23503`.
  `uninstall_module` never deleted `record_subscription`, whose FK to `entity` is
  NO ACTION — a bug since admin 1.13.0 added the table. Both cleanup functions are
  restated in metadata 1.12.0.

[#1146]: https://github.com/iash44/dForge-core/issues/1146
[#1191]: https://github.com/iash44/dForge-core/issues/1191

## [0.2.19] — 2026-09-14

Operator tooling only — nothing in this release changes how modules are packed,
validated or installed.

Requires the auth database at migration **`0023`** (`db_server.admin_username` /
`admin_password`), and `Secrets:EncryptionKey` configured, since the stored password
is encrypted with it.

### Added

- **A cell can carry its own provisioning credential**, on the registry row rather
  than only in `TenantProvisioning:Servers`.

  ```bash
  dforge-cli cell add --code eu-cell-02 --host pg-02.internal \
      --admin-username dforge_admin --admin-password '…'
  dforge-cli cell update --code eu-cell-02 --admin-username ''   # clears both halves
  ```

  Adding a cell used to be two systems: a live registry write plus a static config
  change. .NET binds configuration once at startup, so that second half meant
  recreating every service that provisions — a deliberate outage blip to add a cell
  no existing workspace uses yet. Routing never needed it: a tenant carries its own
  role in `db_username` / `db_password`, and `credential_ref` only serves cells that
  genuinely share one.

  - **Stored the same way as the per-tenant credential** — AES-256-GCM under
    `Secrets:EncryptionKey`, never plaintext — and the same precedence rule: the more
    specific source wins, config stays the fallback. `TenantProvisioning:Servers` is
    **not** retired; a deployment projecting secrets from a vault into configuration
    keeps working untouched.
  - **Clearing is one gesture.** Emptying `--admin-username` drops the password with
    it, so a cleared cell cannot keep a ciphertext no code path will read again.
  - **An update that does not mention the password leaves it untouched** in the
    database, rather than reading it out and writing it back — the stored secret never
    enters the process at all.
  - Half a credential is treated as none, and the password is kept out of the general
    cell read path so it cannot reach the fleet API, a log or a diagnostic by accident.

- **`cell show` names the source of admin access**, not just whether it exists: the
  credential stored on the cell, a matching `TenantProvisioning:Servers` entry, or
  neither. Where both are present it says which wins; where neither is, it prints the
  `cell update` line that fixes it. A cell can look perfect in the registry and still
  be unusable, and this is the difference between "add a cell" being one CLI call and
  being a CLI call plus a redeploy.

### Changed

- **`tenant move`, `tenant restore` and `tenant revoke-connect` resolve the admin
  credential through one shared path**, so a cell carrying its own credential is
  usable everywhere the configured kind already was.
  - **`tenant revoke-connect` read configuration alone and *skipped* such a cell with
    a warning** — on a registry-driven fleet that meant hardening nothing at all.
  - **`tenant move` now refuses up front when the *source* cell has no credential.**
    The dump comes off the source, so a move that only checked the target failed
    partway through instead of before it started.
  - **`tenant restore` resolves once** and reuses it for the preflight, the
    database-existence probe and the restore itself.
- **`tenant clear-overrides` shares its SQL with the console's `fleet.clearOverrides`**,
  so the two agree on which workspaces are clearable and which are blocked, and why.
  The placement caveat is unchanged and cannot be closed here: the CLI's own
  `TenantPool:Placement` mode is not the mode the API and the scheduler are running, so
  it warns and makes you type the count where the console can refuse outright.
- Backup output counts **`table(s)`** rather than `relation(s)`.

### Removed

- **`init seed` is retired.** The demo tenant and admin user came from
  `auth-schema-seed.sql`, which no longer exists. The command is kept, and says so,
  because it is what muscle memory and old runbooks reach for — it points at
  `tenant create` + `user register` instead. The reference rows a fresh auth database
  needs (providers, cultures, email templates) are unaffected and still applied by
  `init database`.

## [0.2.18] — 2026-09-08

Operator tooling only — nothing in this release changes how modules are packed,
validated or installed.

All three command groups below talk to the **auth database directly**
(`ConnectionStrings:AuthDatabase`), not to the API over HTTP. They are control-plane
commands: they read and write the tenant registry, so `auth login` does not apply and
`--url` is not involved. The backup commands additionally shell out to `pg_dump` /
`pg_restore`, so the host running them needs a Postgres client at least as new as the
server, and the auth DB must be at migration `0022` or later (`tenant_backup`).

### Added

- **`cell` — CRUD over the `db_server` placement registry.** The cells tenant
  databases live on were previously editable only by hand-written SQL, which is a poor
  place for the dozen refusals that keep the registry honest.

  ```bash
  dforge-cli cell list
  dforge-cli cell add --code eu-cell-02 --host pg-02.internal \
      --credential-ref DbServers:eu02 --region eu-central-1 --max-databases 500
  dforge-cli cell set-state --code eu-cell-02 --to draining
  ```

  `list` `show` `add` `update` `set-state` `remove`. `update` alters only the options
  you pass, and an option given as an empty string clears it; `add` and `update` both
  take `--dry-run`.

  - **`list` ends with placement readiness, not just occupancy.** Per cell: how many
    tenants still carry a `connection_string` override, and how many sit in the
    un-placeable `Incomplete` credential half-state — the two counts that decide whether
    a cell can move to `TenantPool:Placement = Prefer`. Tenants with no cell at all are
    listed separately.
  - **`show` reports whether *this process* has an admin credential for the endpoint.**
    A cell can look perfect in the registry and still be unusable, and the registry
    cannot know that — only the running configuration can.
  - **Refuses:** an invalid or duplicate code; an endpoint another cell already owns;
    half a pooler endpoint, or one equal to the direct endpoint; a `--max-databases` of
    0 (the placement policy reads a non-positive ceiling as *uncapped*, so 0 would mean
    the opposite of what it looks like); a relative `--file-root`; renaming a cell;
    retiring or removing a cell that still holds tenants.
  - **Warns** where the change is legal but wider than it looks: a host/port change
    repoints every tenant on the cell and copies nothing (`tenant move` is what
    relocates data); a ceiling below the current count; a tier or region change under
    existing tenants; no `TenantProvisioning:Servers` entry matching the endpoint.
  - `draining` and `readonly` only stop the placement policy from choosing a cell for
    **new** tenants. Nothing else in the runtime reads the state, so existing tenants
    keep reading *and writing*.

  The refusals live in `CellRegistryPolicy` and the read half is shared with the
  operator app's fleet page through `CellRegistry`, so the CLI and the UI cannot drift
  into disagreeing about what a cell is.

- **`tenant backup` / `restore` / `backups` / `prune-backups` — per-workspace archives.**
  Dump, files and a manifest into `${BACKUP_ROOT}/{code}/{timestamp}Z/`, with every run
  recorded in the new `tenant_backup` ledger.

  ```bash
  dforge-cli tenant backup --code acme --out /backup/dforge
  dforge-cli tenant backup --all --cell eu-cell-01 --kind scheduled   # the nightly cron
  dforge-cli tenant restore --from /backup/dforge/acme/20260908T102739Z
  dforge-cli tenant backups --failed
  dforge-cli tenant prune-backups --dry-run
  ```

  **This is not disaster recovery.** It restores ONE workspace with an RPO of "the last
  run"; cluster PITR is a separate and more urgent thing, and neither substitutes for
  the other.

  - **Online is the default, and the skew is bounded in the safe direction.** `pg_dump`
    takes its own snapshot, so the database half is fully consistent; files are archived
    *after* it, so the worst case is an orphan file — never a row pointing at a file the
    archive lacks. `--consistent` (with `--settle-seconds`) locks and settles first, for
    a migration or a hand-over.
  - **The password is always regenerated on restore.** The archive carries none, which
    is what lets it restore into a rebuilt control plane or a customer's own instance.
    A renamed restore (`--as`) also gets its **own** Postgres role, with ownership
    reassigned inside the restored database only — reusing the archived role would let
    two live workspaces read each other's data.
  - **`--replace` never destroys.** It creates a new database and prints the `DROP` for
    the old one for you to run.
  - **The ledger records failures, not just successes.** A failed backup that leaves no
    trace is indistinguishable from one that was never scheduled — so `backups` can end
    on the question that actually matters: which active workspaces have no successful
    backup in 48h, *including those that have never had one*, which no listing of runs
    can show.
  - **`prune-backups` is grandfather-father-son**: `--keep-daily 7`, `--keep-weekly 4`,
    `--keep-monthly 6` by default, `--dry-run` shows every decision.
  - **Refuses** anything that would produce an archive that cannot be restored: an
    unplaced workspace; no configured server for its cell; no `db_username` (the dump
    preserves ownership, so a restore needs the role name); a non-local file provider
    without `--no-files`; free space below the last archive × 1.2; an archive already at
    that timestamp. On the way back in: a manifest newer than the binary understands;
    a missing dump; promised files with no `files.tar.gz`; a retired target cell; a
    taken database name; an existing code without `--as`/`--replace`; `--replace` on a
    workspace that is not locked or inactive; no `Secrets:EncryptionKey`.

- **`tenant clear-overrides` — the second half of `auth-migrations/0015`.** That
  migration made `tenant.connection_string` nullable and deliberately nulled nothing,
  leaving the data change as a documented SQL procedure in its own comments: an audit
  query that must return zero, a backup of the column, then a guarded `UPDATE`. Three
  steps that must happen in that order with no reverse if they don't — which is the
  shape that belongs in a command rather than in a comment an operator retypes at 2am.

  ```bash
  dforge-cli tenant clear-overrides --dry-run
  ```

  - **Only run this once every process is on `TenantPool:Placement = Prefer`.** Under
    `Off` or `Verify` the stored override is what actually routes the workspace, so
    clearing it is an outage rather than a cleanup.
  - **Refuses to clear anything** while any active workspace would lose its only route
    to a database, and names each one with the reason: no cell, no `db_name`, a cell
    with no usable port, a half-written credential, or no credential at all.
  - **Saves the column to `tenant_connection_string_backup` first.** The override held
    the only plaintext copy of the password; there is no automatic reverse.
  - **Skips workspaces composing through a cell's shared `credential_ref`** even though
    they compose: their override holds the only copy of a secret the application config
    must otherwise supply, which is a bigger decision than this command should make on
    an operator's behalf.

## [0.2.17] — 2026-09-08

### Fixed

- **`init module` produced a module that could not validate or pack.** Every preset was
  affected, on three independent counts:

  - **A default dependency on `admin` and `metadata`.** The scaffolder wrote both into
    `manifest.json`, and the interactive prompt offered them labelled "required for most
    modules". Every manifest dependency needs a matching `deps/<module>.json` contract, so
    the scaffolder's own default failed the dependency-contract check on the first
    `module validate`. It is also advice that was never true: system modules are
    provisioned into every tenant before any other module installs, so depending on one
    buys nothing. The default is now no dependencies, and the prompt is gone.
  - **Entities had no fields.** `traits` only contribute a primary key and audit stamps, so
    a scaffolded entity had no renderable scalar: its grid view failed the data-view column
    check, and `toString` interpolated `{id}`, a column the identity trait never creates.
    Each entity now gets a visible, editable, mandatory `name` column, and `toString` is
    `{name}`.
  - **`--preset full` crashed the validator.** Seed files were written as a bare `[]`, but a
    seed file is an object — `{ entityCode, records }`. Deserialization threw before any
    check ran. They are now written in the right shape, with no records: seeding needs
    explicit primary keys only the author can choose.

  A freshly scaffolded module now passes `module validate` and `module pack` on `minimal`,
  `minimal-plus` and `full`, with one entity or several, with either trait set.

- **Zed never applied the bundled JSON schemas.** `.zed/settings.json` was written with a
  `languages.JSON` block, which Zed silently ignores — `languages.*` accepts editor
  settings like `tab_size`, not schema bindings. The mappings now go where the JSON
  language server reads them, under `lsp.json-language-server.settings.json.schemas`.

### Changed

- **`--dependencies` now names the entities you consume:** `--dependencies fin:invoice`, or
  `fin:invoice+invoice_line` for several. `init module` writes the required
  `deps/<module>.json` contract alongside the manifest entry, which it cannot do without
  knowing at least one consumed entity — and a dependency you cannot name an entity for is
  one you should not declare. A bare `--dependencies fin` and a system module
  (`--dependencies admin:user`) are both rejected, each explaining why. The contract ships
  with a guessed `pk` and a placeholder provenance token, and the post-scaffold note says
  to correct both before packing.

### Added

- **More schemas bound for editors, and Zed gets the dForge MCP server and a task set.**
  `logic/triggers.json`, `logic/webhooks.json`, `ui/print_templates.json` and `deps/*.json`
  now resolve to their schemas in VS Code and Zed alike. `.zed/settings.json` also registers
  `@dforge-core/dforge-mcp` as a context server for Zed's agent panel, the same wiring
  `.mcp.json` gives Claude Code, and a new `.zed/tasks.json` carries the pack / install /
  auth dev loop — Zed has no extension command API, so the commands ship as tasks.

## [0.2.16] — 2026-08-28

### Added

- **Roll-up (`G`) columns are maintained by the database, on every write path.** A
  Generated column whose formula is a set aggregate installs as a trigger on the
  child table:

  ```jsonc
  "reserved_qty": {
      "columnType": "G",
      "dbDatatype": "numeric(18,2)",
      "fieldTypeCd": "number",
      "flags": "V",
      "formula": "SUM([reservations].[active_qty])"
  }
  ```

  The generator was already emitting these; this release makes them correct under
  everything that actually happens to a parent row:

  - **Composite keys.** The parent side used to be addressed by the first PK column,
    so a two-column key updated every row sharing the first component. Both sides now
    pair column for column off the set link's declared keys, and a composite key whose
    link does not name `thisKey` is skipped with a warning instead of being paired
    against the parent's field-declaration order — two independently authored sequences
    that emit a silently wrong tuple comparison when they disagree. A link whose halves
    do not pair column for column is skipped and named too.
  - **One trigger per link, not per table pair.** Two FKs from one child into the same
    parent (`task.creator_id`, `task.approver_id` → `employee`) produced one trigger
    name: the second `CREATE OR REPLACE` took over the first's body and one roll-up went
    permanently stale, silently. Colliding names now fall back to a hash of the full link
    identity, names a previous install may have created are dropped, and a name that is
    already unique is left alone so an upgrade doesn't orphan a working trigger.
  - **Concurrency.** The recompute locks its parents `FOR NO KEY UPDATE` in a separate,
    ordered statement before the `UPDATE` — under READ COMMITTED a lone
    `SET col = (SELECT SUM(…))` re-reads only the row it updates and stores a partial sum
    when a sibling child commits underneath it. `FOR NO KEY UPDATE` rather than
    `FOR UPDATE`, because the child's own FK holds `KEY SHARE` on the parent and would
    deadlock against the insert that fired the trigger.
  - **A parent that loses its last child is corrected too** (correlated subquery, not a
    `GROUP BY` join), and a child moved between parents recomputes both.
  - **Install re-derives every parent row**, once per parent rather than once per link, so
    a roll-up introduced on an existing tenant starts correct instead of starting at
    whatever the module's logic had last written.

  Together with a check constraint over the roll-up, an invariant the module's actions
  used to have to remember — "reserved never exceeds on hand" — is enforced by the
  database on the UI, API, DSL and raw-SQL paths alike.

- **`constraints` has a schema, and a check constraint can name the fields to
  highlight.**

  ```jsonc
  "chk_reserved_within_quantity": {
      "type": "check",
      "expression": "reserved_qty <= quantity",
      "fields": ["reserved_qty", "quantity"],
      "message": "Reservations cannot exceed the on-hand quantity"
  }
  ```

  `fields` on a `check` does not build the constraint — it travels with the violation so
  the client can point at the right inputs. The expression is never parsed for this: an
  identifier inside a string literal is indistinguishable from a column name. On a
  `unique` constraint `fields` **is** the key, and `expression` has no meaning.
  `@dforge-core/metadata` 0.0.22 ships the matching schema.

  Authoring note: a module's check constraint is added **without** `NOT VALID`, so an
  upgrade fails outright on a tenant that already holds rows violating it. Clean the data
  first — the install is a transaction, so nothing lands until it can.

- **`install` warns when a constraint spells its key columns `columns`.** `columns` is a
  deprecated alias for `fields`, read only on a `unique` constraint and only as a
  fallback; a `check` never reads it. The install still succeeds and the warning names
  the file to edit:

  ```
  ⚠ 1 constraint(s) declare key columns as "columns"; rename to "fields":
     entities/warehouse.json  →  constraints.UQ_warehouse_code.columns
  ```

- **`studio export` writes entity views.** Both exporters wrote fields and constraints
  and no `views`, while the folder export kept emitting `entities.<code>.viewName` — so
  an exported package named a view it did not contain, and reinstalling it dropped the
  folder back to the entity's **full** column set. Export now round-trips `entity_view`
  and `entity_v_column`, preserves empty overrides (`flags: ""` deliberately suppresses
  the entity-level value; only SQL NULL means "inherit"), and runs the installer's own
  validators over what it is about to write.

### Changed

- **A folder entity binding an entity view the entity does not declare now fails at
  `pack` / `validate`** (`FolderViewBindingValidator`, in the shared static phase), not
  only against a live tenant. Every published `parties` package was un-installable for
  exactly this reason.
- **New fail-loud rejections at `install`:**
  - a column code starting with `_` — the prefix is reserved for app URL parameters
    (`_layout`) and print-context keys (`_fmt`, `_raw`, `_color`, `_link`, `_today`,
    `_settings`);
  - an entity view that cannot be resolved, which used to fall back to the entity's full
    column set. Every entity-view failure now fails closed.
- **`M` works on an entity-view column override**, and view-name matching is
  case-insensitive. Installed views are wired into `folder_entity`.
- **Numeric field types no longer carry `min`/`max` defaults** (`metadata` 1.6.0).
  `field_type.def_params` shipped `{min: 0, max: 10000}` for `number`,
  `{min: 0, max: 1000000}` for `currency` and `{min: 0, max: 100}` for `percent`, and the
  client merges those *under* the column's own params before validating on save — so
  every plain `number` column in every module silently refused negatives and anything
  over 10000, with nothing in the column's own spec to explain it. A numeric column is
  bounded only when its own `params` say so. Fixes #947.
- **The developer capability is granted per user** — `"dForge"."user".is_dev`, set by a
  tenant admin, combined with tenant-admin status by the server.

### Fixed

- **A menu's `folders` array silently created zero folders**, leaving the module's menu
  attached nowhere.
- **A report dataset could bind to another module's entity of the same code.**
  `entity_cd` is not unique per tenant — three shipped modules declare `invoice` — so a
  dataset resolved by bare code could land on a stranger's table. Install resolves an
  entity code against the module that owns it; the same resolution now applies to
  reference columns.
- **A bridge module's Formula column installed with no AST.** The parse pass walked the
  module's own entities only, so a Formula contributed through the extension pattern was
  stored with its formula *text* and no `formula_parsed` — and every consumer reads the
  AST, so the column rendered blank everywhere with no install warning. Existing tenants
  need the bridge module reinstalled; there is nothing to migrate, the formula has to be
  parsed by the installer.
- **An action's params could not shrink to zero on upgrade.** Dropped param sets are now
  swept once per install pass and param-set ids deduped on insert.
- **Extension-column defaults are reconciled on upgrade** and no-op `DEFAULT` ALTERs are
  skipped — the "Script execution error: method is required." seen after an upgrade
  install.
- **A folder-owning module's installer roles are granted at its host folders**, not only
  at its own.
- **The "folder entity binds a view the entity does not declare" error names who can
  declare it**, so the fix is in the message.
- **A dependency contract no longer rejects a self-provided extension column** — a module
  extending its own entity was being asked to import from itself.

### System modules

Installing or upgrading with this CLI moves a tenant to:

| Module | manifest | dbSchemaVersion |
|---|---|---|
| `admin` | 1.16.1 | 1.16.1 |
| `metadata` | 1.6.0 | 1.6.0 |

`admin` 1.15.0 adds `"dForge"."user".is_dev` on tenants provisioned before it reached the
baseline; 1.16.0 drops the `ON DELETE SET NULL` FK on `audit.change_log.folder_id`
(deleting a folder erased the folder from its own audit rows, which is what decides who
may read them); 1.16.1 admits `source = 'S'` so module seed and demo-data loads stop
being labelled "direct SQL". `metadata` 1.5.1 corrects the in-database description of
`entity_column.flags` to the live vocabulary — `V`/`I`/`E`/`M`; the `O`/`G`/`S`/`F`/`X`/`W`
letters it used to list were never implemented and have no reader on either side of the
wire. `metadata` 1.6.0 drops the numeric `def_params` described above.

## [0.2.15] — 2026-08-17

Maintenance build; no authoring-surface change. Changelog entry added retroactively with
0.2.16.

### Fixed

- **A report param that reaches the write with no resolved `fieldTypeCd` fails the
  install** instead of storing a param with no control. `param.field_type_cd` is
  nullable, so the defaulting loop being reordered would have written NULL silently.
- Wording in the unrecognized-`manifest.features` rejection.

## [0.2.14] — 2026-08-13

### Added

- **`module validate` / `module pack` check record-report attachments.** A report
  in `ui/reports.json` can attach itself to an entity so it opens from a record,
  with the record's values feeding its parameters:

  ```jsonc
  "credit_check": {
      "entities": [
          { "entityCd": "parties.party", "params": { "customer_id": "party_id" }, "orderNum": 45 }
      ]
  }
  ```

  The installer has always rejected a malformed attachment, but only against a
  live tenant — so the loop was pack → publish → install → read the error. These
  checks need nothing but the package, and now run in the shared static-validation
  phase (`ReportAttachmentValidator`), which `validate`, `pack` and install's own
  static phase all go through:

  - a mapped parameter code that neither the report-level `parameters` block nor
    any dataset declares;
  - a source column the entity doesn't have, or one that is a set / formula /
    free-text / json column;
  - a source and target whose types aren't compatible (only `lookup`↔`number` and
    `date`↔`datetime` widen), so `{ "customer_id": "created_date" }` is an error
    rather than an empty result set at runtime;
  - two attachments to the same entity in one report — the unique key is
    `(entity, report)`, so the second silently overwrites the first's mapping;
  - a cross-module `entityCd` whose module isn't a declared dependency.

  Column-level checks run where the package owns the target entity; a
  cross-module target still falls through to install, which can resolve it. The
  allowlist and type rules are shared with the installer rather than restated, so
  a source `validate` accepts is never one `install` rejects.

- **Report parameters have a report-level home.** A parameter is report-scoped in
  the platform — the declaration is stored once per report
  (`report.param_set_id` → `param_set`), and `report.get` flattens per-dataset
  defaults report-wide before use — but the module loader had only ever read the
  per-dataset shorthand. A report-level `parameters` block was therefore dropped
  by the deserializer and the report installed with **no parameters at all**, its
  `@param` filters comparing against nothing.

  Both declaration sites are now legal and mean the same thing; the loader merges
  them into the report's single parameter set, **report level winning** on a code
  collision:

  ```jsonc
  "customer_statement": {
      "parameters": {
          "customer_id": { "label": "Customer", "fieldTypeCd": "lookup",
                           "params": { "link": { "entity": "parties.party" } }, "required": true }
      },
      "datasets": { "statement_invoices": { }, "statement_payments": { } }
  }
  ```

  Declare at report level when several datasets use the parameter — there is no
  meaningful dataset to attribute it to, which is why `module export` previously
  had to dump the whole set onto "the first dataset that had params".
  `datasets.<cd>.params` stays fully supported for a single-dataset parameter, and
  every module written before this keeps installing unchanged.

- **`reloadInterval`** (a report's auto-refresh, in seconds) is in the schema. It
  has always worked, but the report object is `additionalProperties: false`, so
  setting it was a validation error.

### Fixed

- **`module export` produced an unimportable `reports.json` when two datasets had
  parameter defaults.** Parameters were written onto one arbitrarily chosen
  dataset; the others kept `report_ds.params`' raw `{code: value}` map under
  `params`, where re-import expects a parameter *definition* per code. Parameters
  now export at report level, with each default folded into its definition, so a
  round-trip through export → install is faithful.

- **Two report-parameter spellings that were accepted and then ignored.** Unlike
  `parameters` these are simply misspellings of keys that already exist, so they
  are gone from the schema rather than implemented:

  - **`isRequired`** — the key is `required`; the parameter installed as optional.
  - **top-level `link`** on a lookup parameter — it belongs under `params`; the
    parameter installed with no autocomplete.

  Both are now flagged by `module validate` at either declaration site. Two shipped
  platform modules (`crm-fin`, `wms-fin`) were affected and have been corrected.

- **Report-level parameter labels are translation-checked.** The completeness
  validator collected parameter codes from datasets only, so a report-level
  parameter's `reports.<cd>.params.<cd>.label` would have gone unenforced. It now
  reads the same merged set the loader builds.

### System modules

Installing or upgrading with this CLI moves a tenant to:

| Module | manifest | dbSchemaVersion |
|---|---|---|
| `admin` | 1.13.0 | 1.13.0 |
| `metadata` | 1.5.0 | 1.4.0 |

`metadata` 1.4.0 adds `dForge.entity_report` (the record-report attachment table)
plus its `entity_report.json` metadata entity.

**A module attaching a report declares `"metadata": ">=1.5.0"`** — the *manifest*
column. Dependency ranges are checked against a module's `version`, never its
`dbSchemaVersion`, so quoting the migration's number (`>=1.4.0`) would be
satisfied by metadata 1.4.x, which has no `entity_report` table.

## [0.2.13] — 2026-08-10

### Added

- **Dropdown param options carry labels.** A `dropdown` action or report
  parameter had nowhere to put a per-choice label: `options=` deserialized to a
  `string[]`, so a code was the only thing that could be stored, and the
  translation reader only ever looked at `params.<cd>.label`. Every locale —
  English included — showed raw codes (`bank_transfer`, `cash`) in the parameter
  dialog, even though the same values read correctly once written onto the
  record. `options=` now takes the same `{value, label, icon, color}` shape an
  entity column stores:

  ```
  params:
      payment_method: dropdown options=[bank_transfer:Bank transfer, cash:Cash]
  ```

  The JSON object form works too. Bare `options=a,b,c` still yields plain
  strings, so nothing already installed changes. Per-locale overrides live under
  `actions.<cd>.params.<param_cd>.options` in the module's translation files (and
  the reports equivalent), merged at load.

- **A param can borrow a column domain.** `payment_method: domain payment_method`
  in the action DSL, or `"domain": "payment_method"` on a report param, points
  the parameter at a column domain instead of restating its list. A list shared
  with the column the value is eventually written to is now authored and
  translated once rather than twice and left to drift. Both bare (`payment_method`)
  and module-qualified (`fin.payment_method`) codes resolve. Install materializes
  only the domain's `fieldTypeCd` — a param has no storage — and the options plus
  their translations resolve through the FK, never copied onto the param.

### Changed

- **New fail-loud rejections at `pack` / `install`**, all naming the action or
  report param they came from:
  - a param declaring both `domain` and `fieldTypeCd` (the domain supplies the
    control, so the installer would otherwise have to pick a winner silently);
  - a `domain` that doesn't resolve, or resolves to a domain declaring no
    `fieldTypeCd`;
  - trailing constraints on a domain param, and a malformed
    `paramCd: domain <domainCd>` line;
  - an entry in `options=` that is neither a string nor an object with a
    non-empty `value` — an option that could never round-trip.
- **The domain reap guard names params too.** Removing a column domain that a
  param still references now fails the upgrade with the referencing param
  listed, the same way a referencing column already did.
- **A report param may omit `fieldTypeCd` entirely** — it installs as `text`
  (`ReportRegistrar.DefaultParamFieldTypeCd`). Only declaring *both* keys is
  rejected. `@dforge-core/metadata` 0.0.14 ships the matching schema and types.

### Fixed

- **`uninstall` left param rows behind.** `ModuleUninstaller` never deleted them,
  so a leftover param holding a domain blocked that domain's `DELETE` later in
  the same uninstall. Params, presets, sets and per-param resources are now
  cleaned up, guarded against implementations shared with another module.
- **Identity primary keys installed as nullable when a module used the `M` flag.**
  `M` is folded into `isNullable` by `MandatoryFlagNormalizer`, which deliberately
  skips identity columns — the user is never asked for one. So a definition that
  dropped its explicit `"isNullable": false` in favour of the flag installed its
  identity PK with `is_nullable` NULL, `EntityMetadata.IdentityColumns` (which
  required an explicit `false`) dropped it, and `data.insert` omitted the PK,
  killing the row on the `NOT NULL` a primary key implies. An omitted nullability
  now counts as required; only an explicit `isNullable: true` opts out.
- **`install-system` / `upgrade-system` now create `record_subscription`.** The
  table landed in `tenant-schema.sql` (fresh provisioning) and in the legacy
  `server/database/migrations/` directory, which has no runtime consumer — so
  every tenant provisioned before it was added had no table and
  `RecordWatchService` failed with `42P01` on every write. The admin
  system-module migration that was never written now exists (admin `1.13.0`).
- **Cyclic-hierarchy errors name the column that closed the loop.** The
  acyclic-guard trigger raises with PG's SCHEMA/TABLE/COLUMN fields alongside a
  dedicated SQLSTATE, so the failing reference column reaches the client instead
  of an entity-only "cannot be its own parent". The depth cap got its own
  SQLSTATE (`DF002`) so an over-deep-but-valid tree is no longer reported as a
  record parenting itself. Already-provisioned tenants get the new messages
  without a module bump.

### System modules

Installing or upgrading with this CLI moves a tenant to:

| Module | manifest | dbSchemaVersion |
|---|---|---|
| `admin` | 1.13.0 | 1.13.0 |
| `metadata` | 1.4.0 | 1.3.0 |

`metadata` 1.3.0 adds `dForge.param.domain_id` (FK → `column_domain`, partial
index); `admin` 1.13.0 adds `record_subscription`.

## [0.2.12] — 2026-08-07

### Changed

- **`install` now rejects a filter that uses an operator the runtime can't
  translate.** It used to accept one and the damage showed up later, silently:
  `FilterBuilder` drops a condition it can't translate and logs it, so the
  surviving query runs **wider** than what the module author wrote. For a data
  view that means rows the view was meant to hide; for a folder's `rowFilter` it
  means the row-level security that filter exists to enforce isn't being
  enforced. Nothing failed, so nothing prompted a second look. Install is the
  last point where this is still cheap to fix, so it is now fatal there.

  The operator set was never documented anywhere authoritative — the `o` field in
  the `data_views` / `reports` / `folders` schemas had no `enum`, and its
  description listed operators that **do not exist**: `isNull`, `isNotNull`,
  `neq`, `gt`, `gte`, `lt`, `lte`, `like`. Modules were written against that list.
  The real spellings for the ones most often invented:

  | Invented | Actual |
  |---|---|
  | `isNull` / `isNotNull` | `null` / `!null` |
  | `like` | `contains` (or `mask`) |
  | `neq`, `gt`, `gte`, `lt`, `lte` | `!=`, `>`, `>=`, `<`, `<=` |

  The rejection names the offending path, and for the common misspellings above
  it suggests the correct operator rather than only listing all valid ones.
  Checked everywhere a module can declare a filter: folder `rowFilter`, a data
  view's global `filter` and each `dataSources[].filter`, and both report query
  filter paths.

- **Group combinators (`g`) are validated the same way**, for the same reason: an
  unrecognized combinator fell back to AND at query time, quietly turning an OR
  group into an AND one. Valid: `and`, `or`, `!and`/`nAnd`, `!or`/`nOr`.

### Fixed

- **A dropped filter condition is now attributable.** The old warning named
  neither the entity nor which filter the condition came from, so it could mean a
  user typed something odd in a grid, a module ships a broken data view, or a
  folder's row-level-security filter isn't being applied — three very different
  problems, one unactionable line. Warnings now carry the entity and the filter's
  origin (`request`, `rowFilter`, or `filter` for DSL `select()` and internal
  queries). Diagnostics only — no change to the emitted SQL.

### Known gap

- `pack` and `validate` do **not** run the operator check — it lives in the
  install-time package validator, so a module with a bad operator packs and
  validates clean and only fails at `install`. The check needs no database, so it
  could move earlier; until it does, don't treat a green `validate` as proof the
  filters are sound. Editors are the earlier net in the meantime: the `o` `enum`
  shipped in `@dforge-core/metadata` 0.0.13, so a schema-aware editor flags an
  invented operator as you type it.

## [0.2.11] — 2026-08-06

### Added

- **`currentUserId()`** — a call-shaped way to read the acting user's id in
  `execute:`. `pack` / `validate` / `install` accept it alongside the bare
  `userId` identifier, which is unchanged and still works. It exists because
  `userId` was effectively undiscoverable: a bare identifier with no
  parentheses, documented in a single table row and absent from the reference
  an author actually reads, so reaching for a function was the natural move and
  every guess (`current_user_id()`, `CURRENT_USER_ID()`, `userId()`) failed.
  - `CURRENT_USER_ID()` is a **formula** function — valid in `canExecute:`,
    formula columns, filters and reports, and undefined in `execute:`, exactly
    like `TODAY()`/`NOW()` versus `now()`. That split is now documented rather
    than discovered.

### Changed

- **`userId()` — the value spelled as a call — is now a hard error at `pack`.**
  It previously passed `pack` *and* `install`: the compiler's bare-identifier
  rewrite fires with or without parentheses, so it became `__ctx.userId()`,
  which is syntactically valid JavaScript whose root identifier is a known
  global. Nothing rejected it and the action only failed the first time it ran,
  with `Property 'userId' of object is not a function` — a message naming
  neither the DSL line nor the fix. The error now names both working spellings:

  ```
  line 1: 'userId' is a value, not a function — write 'userId' without
  parentheses, or 'currentUserId()'
  ```

  Actions already installed from an older CLI are not recompiled, so the API
  translates the same failure at run time until they are re-packed.

### Fixed

- **System-module upgrades no longer print ~22 bogus orphan-column warnings.**
  Every `admin` / `metadata` version bump emitted ready-to-paste
  `ALTER TABLE ... DROP COLUMN` statements against columns the platform reads on
  every request — `entity_column.storage_table`, `user.is_dev`,
  `user.auth_user_id`, `sec_object.max_rights`,
  `webhook_subscription.condition_parsed`. The install itself succeeded, so the
  noise *was* the defect: 22 standing false positives that would bury a real
  orphan, and whose suggested DDL would have broken the tenant. The scan is now
  scoped to tables the running install actually generated, because a schema is
  not an ownership boundary for system modules — `admin` and `metadata` share
  the `dForge` schema.

### Note

The 64-bit id precision work in this release cycle (ids reach `execute:` as JS
BigInt and stay exact) lives in the **runtime engine**, not in the CLI's
dependency closure. It ships with the API, not with `pack` / `validate` /
`install`, and needs no CLI update.

## [0.2.10] — 2026-08-04

### Changed

- **The `M` (mandatory) column flag now means required.** It was documented as
  "mandatory" but read by nothing, so a column declared `"flags": "VEM"` installed
  nullable and saved empty. `pack` / `validate` / `install` now fold it into
  `isNullable: false` after trait expansion, and **declaring `M` alongside
  `"isNullable": true` is a hard error** naming the entity and every offending field
  — a contradiction only the author can resolve. `M` stays inert on virtual
  (`R`/`S`/`F`) and identity columns: a Reference is required when its hidden FK is,
  so the flag belongs on the FK.
- **`install` reconciles column nullability in both directions on upgrade.**
  Previously neither direction reached an existing table — `ADD COLUMN IF NOT EXISTS`
  no-ops on a column that is already there, and the only nullability statement emitted
  was `DROP NOT NULL`, and that only for an explicit `isNullable: true`. So adding `M`
  to a shipped field did nothing on tenants that already had the module (it worked on
  a fresh install, which goes through `CREATE TABLE`), and merely deleting `M` left
  the constraint standing, failing later inserts with a raw Postgres 23502.
  - **An upgrade now aborts when existing rows contradict a newly required column**,
    rolled back inside the install transaction, naming each column and its NULL row
    count — rather than committing a tenant whose API enforces a rule its data already
    breaks. Give the column a `params.serverDefault` and the install backfills it
    instead; where there are no NULL rows, which is the common case, the constraint
    lands silently.
  - Relaxing is unconditional and never fails, so removing `M` is always safe.
- **A required column with a `params.serverDefault` is no longer demanded of the
  caller** on insert, alongside `formula` and `numberSequence`. An `on: "update"`
  default still is — it does not fire on insert.

### Added

- **`server defaults` static check** at `pack` / `validate` — rejects a
  `params.serverDefault` whose `value` isn't `now()` / `currentUser()` or whose `on`
  isn't `insert` / `update` / `save`. The runtime reads that phase in two places (does
  the INSERT supply the value; must the caller), and both mapped an unrecognised phase
  to `insert`, so a typo silently picked a behaviour instead of failing the build.

### Fixed

- **`M` and `serverDefault` on a bridge module's extension columns were skipped
  entirely** — both passes walked only the schema's own entities, so an extension
  column never resolved its `M`, and a module consisting solely of extensions was not
  checked at all.
- **Column defaults no longer pass author-supplied `formula` text through to SQL.**
  A `bool` default returned the formula verbatim, and the string branch tested only
  that it started and ended with a quote — so `'a'; DROP TABLE t; --'` reached
  `CREATE`/`ALTER TABLE ... DEFAULT` intact. Both now emit a proven literal or no
  default at all.
- **`install-system` / `upgrade-system` carry the `metadata` system module at 1.3.2**,
  correcting three entity definitions that claimed `isNullable: false` on columns the
  physical schema deliberately leaves nullable (`print_template.entity_id` — a snippet
  has no entity; `saved_query.user_id` — module-owned queries have no user;
  `module_install_log.module_id` — `ON DELETE SET NULL`). They made the generic data
  API reject legitimate writes.

_Corresponds to `cli-v0.2.10` in `dForge-core`. Previous release: 0.2.9 (2026-07-30)._

## [0.2.9] — 2026-07-30

### Added

- **`old[field]` in event-trigger actions** — the triggering record's pre-mutation
  values. The trigger dispatcher already computed them for its `status_change`
  comparison and then dropped them before the action could look. Read-only, `null` on
  insert, checked against the entity's columns, and rejected for scheduled jobs (which
  have no triggering row). Async triggers persist the snapshot, so a queued action
  still sees pre-change values even though the worker runs after the row changed.
- **Two static checks at `pack` / `validate`** — `action DSL columns` validates every
  `[field]` an action reads or writes against its entity's columns (the treatment
  `params[x]` always had), covering reads, writes, ref-nav bases, `canExecute` and
  batch `x[field]`. `event triggers` rejects a trigger whose action isn't in the
  module, is bound to a different entity than the trigger watches, uses
  `executionMode: batch`, or carries a condition that won't parse or names a missing
  column. Both run after trait expansion, so a trait-contributed column like
  `[status]` isn't reported as a typo.
- **Bracketed ref navigation** — `[ref].[target]` is accepted alongside `[ref].target`.
  The bracketed form is what the DSL reference has always documented, but the compiler
  matched only the bare target, so it fell through and emitted valid-looking JS that
  died at run time. Multi-hop `[a].[b].[c]` is now a clear compile error (single-hop
  only, unlike formulas).
- **Formula functions** `ISNULL`, `NULLIF`, `MOD`, `LTRIM`, `RTRIM`, and the
  `CEILING` / `LENGTH` / `IIF` aliases the SQL translator already accepted — now
  implemented in both engines. `ISNULL` was documented but implemented in neither: it
  parsed, installed, and then threw once per record with the error swallowed, so a
  bool column read as empty on every row with nothing in any log.
- **Operator commands** (instance admins, not module authors): `tenant move` relocates
  a tenant's database to another cell, `tenant revoke-public-connect` backfills the
  removal of PUBLIC's implicit `CONNECT` on existing tenant databases, and a new
  `schema` command drives fleet-wide system-module rollout.

### Changed

- **Trigger install failures are errors, not warnings.** Previously a typo'd action
  code installed "successfully" with automation that never fired, and an unparseable
  condition installed as `NULL` — which makes the trigger fire on *every* matching
  event. Cross-module `module.action` references now resolve, too: the dotted string
  used to be matched against bare action codes and so never matched, and the fallback
  could bind to a same-named action in an unrelated module. Qualified references
  resolve within the named module, unqualified ones within the owner only.
- **Unsupported trigger conditions are rejected at `pack` and `install`.** The trigger
  evaluator is a small fail-closed AST walker with no DB connection, so
  `[status] IN ('ready')` — a perfectly valid formula — used to install and then
  evaluate false forever. The supported set (`AND` / `OR` / `NOT` plus the six scalar
  comparisons) is now a single authority both the evaluator and install read from, so
  the two can't drift; navigation inside a condition is rejected with its own message
  pointing at the fix.
- **The DSL targets physical tables.** `insert()`, `update()`, `delete()`,
  `getRecord()`, `[ref].target` navigation and the extraction-profile
  `lookupRef` / `matchCatalog` mappers all interpolated the entity code as the table
  name, so an entity with a `dbObject` override was unreachable. They resolve
  `db_object` now, and install writes `schema_name` / `db_object` for every entity.
- **Queued actions carry a resolved entity id.** `entity_cd` is unique only within a
  module, but the background worker matched queued jobs by bare code and rebuilt the
  table name from `module_cd` + `entity_cd` — so a job could read and write another
  module's table. Jobs now resolve by id alone, with no by-code branch to fall back to.
- **Unknown formula function names fail at install**, with a did-you-mean suggestion,
  rather than throwing once per record at render time.
- **Folder-scoped settings resolve in background actions.** The worker never set
  `FolderId`, so `getSetting()` in an async action skipped folder inheritance and used
  the module default. Note this is a behaviour change: folder-scoped settings now
  resolve differently in background actions than they did before.

### Fixed

- **Async delete triggers fire at all.** The row was already gone when the worker ran,
  so the load failed and the job was skipped; a delete now runs against the
  queue-time snapshot of the old values.
- **Formula parity between the client runtime and SQL** on the edge cases where one
  engine answered and the other raised: comparison no longer coerces via `Number()`
  (which read `''` as `0`, making `0 = ''` true); date comparisons work in `F` columns,
  where `TODAY() > [due_date]` used to compare `"Sat Jul 25 2026…"` against
  `"2026-01-15"` and was true for every row; bare `YYYY-MM-DD` parses as a local
  calendar date rather than UTC midnight, which had made `YEAR('2020-01-01')` return
  2019 west of Greenwich; `NUMBER()` accepts only what `::numeric` would; `POW` and
  `FROUND` guard float overflow; `ATANH`'s domain is open at ±1; `SUBSTRING` / `MID`
  swap reversed bounds; and `BOOLEAN` branches on `pg_typeof`, so the string `'0'` is
  true and the number `0` is false.
- **`CURRENT_USER_ID()`** resolves in ad-hoc query formulas.
- **Trigger documentation was wrong in two ways.** `dforge://schema/triggers` promised
  a runtime-injected `record_id` param that has never existed — declaring it compiled
  and was then never populated, trading a build error for a silent runtime failure —
  and carried an inverted "must NOT use `[field]`" note. Both copies now describe what
  the action actually receives, and the documented `async` default matches the
  registrar's behaviour (true).

_Corresponds to `cli-v0.2.9` in `dForge-core`. Previous release: 0.2.8 (2026-07-24)._

## [0.2.8] — 2026-07-24

### Added

- **Column domains** — modules may ship a `domains.json` declaring reusable, named
  field types (base datatype + control + sizing + shared option list). A column
  references one via `"domain": "module_cd.domain_cd"` instead of restating its type.
  `pack` / `validate` / `install` understand the new file and the `domain` field;
  install materializes the domain's structural fields onto each column and rejects a
  column that both names a `domain` and restates a field the domain owns. Unknown or
  cross-module-undeclared domains fail with an actionable message.
- **Document extraction built-ins** compiled by the install compiler:
  - `ocrExtract(fileField, endpointBaseUrl, schema, { mode: 'extract' })` — v2
    schema-driven extraction (v1 raw-bundle call still supported when `schema` is
    omitted); and the profile form `ocrExtract(..., null, { profile: 'module_cd.profile_cd' })`.
  - `detectDocument(rawText)` — scores a module's `logic/extraction_profiles.json`
    `detect` rules and returns `{ profile, docType, score }` or `null`.
  - Modules may ship `logic/extraction_profiles.json`; `pack`/`install` register the
    profiles, and removed profiles are reaped on upgrade.
- **`select()` DSL built-in** — structured multi-row reads for actions
  (`select(entity, { columns, filter, orderBy, limit })`), compiled and validated at
  install alongside the existing `insert`/`update`/`delete`/`query`.

### Changed

- **Dropdown option localization compiles through** — per-option labels (and domain
  option labels) authored under `translations/<locale>.json` (`fields.<col>.options`
  / `domains.<code>.options`) are carried through pack/install; the shared list on a
  column domain is translated once for every consuming column.
- **`getRecord()`** now returns dot-accessible rows and throws a localized not-found
  error (use `getRecordOrNull` for the nullable form); DSL constraint violations
  (insert/update) are localized.
- **Login UX** — `auth login` now shows the workspace name when prompting to grant
  access and confirms the granted workspace on success.

### Fixed

- **Stricter install validation** (fail at pack/validate/install rather than at
  runtime): set-aggregates (`SUM([set].[col])`) are rejected in Formula (`F`) columns
  — use a Generated (`G`) column; data views over an entity with no visible column are
  rejected; non-object folder/view/report/query filters are rejected.
- **Module scaffolding** emits nested `translations/<locale>.json` matching the
  runtime format and supports check-constraint messages.

_Corresponds to `cli-v0.2.8` in `dForge-core`. Previous release: 0.2.7 (2026-07-14)._
