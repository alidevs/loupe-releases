<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/icon-dark.png">
    <img src=".github/assets/icon.png" width="112" alt="Loupe app icon">
  </picture>
</p>

<h1 align="center">Loupe</h1>

<p align="center">
  <strong>A closer look at PostgreSQL and MySQL.</strong><br>
  A native macOS database client for exploring data, writing SQL, building live dashboards,<br>
  and giving coding agents access you control.
</p>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/hero-dark.webp">
  <img src=".github/assets/hero-light.webp" alt="Loupe browsing a PostgreSQL table, with column profiles and a record inspector open">
</picture>

<br>
## Install

Loupe runs on macOS 13 Ventura or later, on Apple Silicon and Intel Macs.

```sh
brew install --cask alidevs/tap/loupe
```

Update with `brew upgrade --cask loupe`. Or download `Loupe-X.Y.Z.zip` from [Releases](https://github.com/alidevs/loupe-releases/releases), unzip it and move Loupe to Applications. Every release is signed with Developer ID and notarized by Apple; check a download against the `.sha256` file published with it:

```sh
shasum -a 256 -c Loupe-X.Y.Z.zip.sha256
```

Uninstalling (`brew uninstall --cask loupe`) removes only the app. Connections, history and settings stay in `~/Library/Application Support/dev.loupe.prototype`, and passwords in your login keychain; `brew uninstall --zap --cask loupe` also removes the settings and history, never the Keychain passwords.


## Every connection, at a glance

Connections are grouped by environment, so Production always looks like Production. Open one and browse with column profiles, filters checked as you type, references you can follow from row to row, and a JSON inspector that reads nested documents as a tree. Values come back exactly as the server renders them, timestamps and decimals included. Passwords stay in the macOS Keychain.

<p align="center"><img src=".github/assets/gallery.webp" width="640" alt="The Connection Gallery, grouped into connected, Production, Staging and Local"></p>

## SQL with a safety catch

The editor completes tables and columns, formats PostgreSQL and MySQL, and runs one statement or a whole script. A new query page is all editor; results open below once something runs, at a split you can drag. Drop a `.sql` file on the editor to open it: into an empty page, otherwise into a new one, never run. Reads run read-only, enforced by the server. A change runs in a transaction that waits for you: a bar above the workspace, wherever you go, says what is uncommitted and offers Commit or Roll Back, and closing the page, disconnecting or quitting asks first. Paste a script and Run: Production asks once before the change runs and once before it commits; elsewhere it runs straight away unless something in it needs saying (a change to every row of a table, a change outside the script's own transaction). Anything Loupe cannot run safely is refused before anything is sent, each statement with its reason: a table or database that does not exist (or that the account cannot see), metadata the server hides from the account (MySQL triggers without the TRIGGER privilege), or a change Roll Back could not undo, such as MySQL statements that commit on their own. A script with its own `BEGIN … COMMIT` runs as it is: Loupe's transaction takes the place of both, so its COMMIT still waits for yours. Statements before its BEGIN or after its COMMIT run in the same transaction: session statements and reads need no confirmation, and a read after COMMIT is marked as seeing pending changes (it runs before your Commit). A change outside the block, which would commit on its own, is held for your Commit too, after one confirmation saying so. Several blocks, a COMMIT before the BEGIN, ROLLBACK and savepoints stay refused. Session statements run on the transaction's own connection, so the statements after them see their effect and no other query does; they end with the transaction. On MySQL: `USE db` (unqualified names that follow resolve in that database, cross-database statements work as written), `SET @name = …` with any value and `SELECT … INTO @name` (what a value calls is checked like any statement; a string's character-set introducer and `COLLATE` are checked against the server's catalog), `SET NAMES` and session settings that leave the transaction alone (`foreign_key_checks`, `sql_mode`, `time_zone` and the like); `autocommit`, isolation, `sql_select_limit`, `sql_log_bin`, global and unknown settings stay refused, and so do character sets other than UTF-8 (`SET NAMES latin1`: Loupe sends and reads UTF-8, so the server would misread and store non-ASCII text wrongly). A setting that relaxes the database's own checks (`foreign_key_checks = 0`, `unique_checks = 0`, a `sql_mode` without `STRICT_TRANS_TABLES`; PostgreSQL's `session_replication_role = replica`) runs, after a confirmation that says what it does, and the transaction bar and Commit review keep saying it: the rows written meanwhile are kept unchecked. Roll Back undoes the table changes, not the assignments. On PostgreSQL: `SET` / `RESET` (`search_path`, a role, `SET CONSTRAINTS` …, not the transaction's own settings), and schema changes (`CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `COMMENT`, `GRANT`, `REVOKE`, `SELECT … INTO`), which PostgreSQL runs inside the transaction, so Roll Back undoes them; on Production the confirmation says that their tables stay locked until Commit or Roll Back. On PostgreSQL, `CREATE TEMP TABLE name (column type …) [ON COMMIT DROP]` runs in the transaction, so the statements after it can fill, read and join the table; Commit or Roll Back removes it. Only a column list of plain types with `NOT NULL`, `NULL`, literal `DEFAULT`s, `PRIMARY KEY`, `UNIQUE` and `COLLATE` is accepted (no `AS SELECT`, `LIKE`, foreign keys, `CHECK` or other options), and a name that a table, view or type on the search path already has is refused, so a temporary table never stands in for a permanent one. Rows written to temporary tables are counted apart: each result says whose rows it changed, as the server resolves the target in the transaction, and the transaction bar and Commit show persistent and temporary rows separately. A write whose target cannot be told (a `WITH`) counts as persistent, and one that may change rows it does not report (a trigger, rule, foreign-key cascade, view or a function from outside `pg_catalog`) makes the persistent count a minimum, with the statements listed. On MySQL, a DELETE, REPLACE, UPDATE or upsert whose target is referenced by a foreign key with `ON DELETE` / `ON UPDATE` `CASCADE`, `SET NULL` or `SET DEFAULT` reports "N rows affected or more" with the foreign keys that cause it; an UPDATE that assigns no indexed column, and a plain INSERT, never warns. MySQL shows a foreign key only to accounts with a privilege on its table, so for an account without a global privilege a cascade from a table it cannot see is reported as possible rather than ruled out. Cascades are never counted or estimated; triggers stay refused. Other MySQL schema changes go to migration review (below) or stay refused. Reads share connections, so nothing a read runs may stay behind on its session after the read's ROLLBACK: a MySQL read that would change its session (`SELECT @x := …`, `SELECT … INTO @x`, any `SET`), a statement that is not a read (`FLUSH TABLES WITH READ LOCK`, `KILL`, `PREPARE`, `DEALLOCATE`, `LOAD`, `LISTEN` …) and a session lock (`GET_LOCK`, `pg_advisory_lock`; `pg_advisory_xact_lock` is released with the read and runs) are refused before they are sent, in the editor, exports, dashboards and for agents alike; so is a PostgreSQL `CREATE TEMP TABLE` outside a query page's transaction. A COMMIT whose answer never arrives, whether it reached the server or not, is reported as of unknown outcome, never as committed or rolled back, in query pages, cell edits and agents' writes alike.

What a read runs that its text does not show, a stored function called directly or through a view, is checked on the server after the read's ROLLBACK, in the same round trip: a connection left holding a session lock (MySQL `GET_LOCK`, PostgreSQL advisory locks), a statement prepared by SQL, or a changed MySQL setting (`time_zone`, `sql_mode`, `sql_select_limit` and others) is closed instead of reused, and its locks go with it. Reads that leave nothing keep their connection. When a write's outcome cannot be established (a COMMIT without an answer, or a MySQL error that can follow part of a commit; a MySQL schema change sent by an agent or the Migration Runner that got no answer of the server's own), Loupe says it may have been applied and offers no way to send it again: a cell edit locks its Confirm and offers Reload row, AI Activity marks it "Outcome unknown", the history records "Outcome unknown", and the Migration Runner, which watches a running statement from a second connection, stops waiting when the server has finished with it or cannot be reached.

Cancel and time limits reach a statement even when every connection of the session is running one: the stop request goes over a connection of its own, opened for it when first needed and kept a few minutes. A stop that arrives as its statement ends can never stop the next statement on that connection, which is not reused until the request has arrived or given up. Every change Loupe sends (Smart Run transactions, agents' writes, cell edits, migrations) runs on a connection opened for it and closed after; shared connections only ever run reads. A transaction stopped, refused or lost says it was rolled back only when the server answered ROLLBACK; otherwise it says it was not committed and that the server discards it when it notices the connection closed. What remains possible on a shared connection: a value a stored function stores in a MySQL user variable (`@x`), which no account can see without performance_schema access, stays for later reads on that connection that read the same variable; MySQL session settings outside the ones compared (about 25, those that change what Loupe's statements read or do) and PostgreSQL `dblink` connections are not detected either. None of these reach a change, which never runs on a shared connection.

On MySQL, a migration script that Write Mode refuses because it changes the schema — `ALTER TABLE … ADD COLUMN` or `ADD INDEX`, `CREATE TABLE`, `CREATE INDEX` and `INSERT [IGNORE] … VALUES`, such as an EF Core migration with its `__EFMigrationsHistory` record — can be sent to migration review instead: the refusal sheet offers **Run as Migration**. Conditional DDL written the usual MySQL way runs as written too: `USE`, user variables set from reads (`SET @x = (SELECT … FROM information_schema …)`, `SELECT … INTO @x`) with built-in functions only, `PREPARE` / `EXECUTE` / `DEALLOCATE` of the SQL the script builds (a change above, or a no-op such as `DO 0`), and `SELECT`s that check the result. Loupe first reads the schema, the account's privileges, triggers and the migration history without running anything; SQL a script builds is worked out on a separate read-only connection and shown with the statement that runs it, judged like a written one, and read again just before its `PREPARE` at the run: if it changed since the review, it is not sent and the run stops there. The review leads with what the script changes, then anything that stops it and the risks to acknowledge; the statements sit in a collapsed execution plan. After an explicit approval (on Production, the name of the database the script changes typed) the statements run one by one, in order, on a connection of their own, each committed as it completes, and the run stops at the first failure: nothing is retried, resumed or repaired. Each run's outcome per statement — applied, failed, skipped, not sent, or unknown when the connection was lost mid-change — is kept in a local journal, without values or credentials, with the rows a check returned and the warnings an `INSERT IGNORE` left. A script wrapped in one `START TRANSACTION` (or `BEGIN`) … `COMMIT`, as `dotnet ef migrations script` writes it, is accepted: the wrapper is never sent, and the review asks you to acknowledge that it can't make the migration atomic, since MySQL commits around every schema change. Anything else (procedures, `DELIMITER`, `EXECUTE … USING`, stored or side-effecting functions, other transaction statements or several transaction blocks, other DDL) is refused before anything runs, with the reasons.

<p align="center"><img src=".github/assets/sql.webp" width="760" alt="The SQL editor with a join over orders and customers and its results"></p>

## Dashboards from plain SQL

Each chart is a query. Pick from KPIs, lines, bars, donuts, heatmaps, funnels, calendars and more, add typed variables, and refresh on a schedule. Widget queries run read-only and bounded, and Production never polls faster than once a minute.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/dashboard-dark.webp">
  <img src=".github/assets/dashboard-light.webp" alt="A dashboard with revenue KPIs, a weekly revenue chart, orders by status, revenue by brand and a traffic heatmap">
</picture>

## Loupe MCP

Claude Code, OpenCode and OMP can query your databases through Loupe instead of holding credentials of their own. Set each one up from **Settings → AI Access**; Loupe writes its entry into the agent's own configuration and keeps the agent's identity in the Keychain.

<p align="center"><img src=".github/assets/mcp-access.webp" width="720" alt="Settings, AI Access: the service switch and per-connection permissions"></p>

- **Opt-in.** The service is off and every connection is Disabled until you enable it. Agents only reach Loupe while it is open, over a local socket.
- **Read-only by default.** Statements are checked before they run and executed in read-only transactions, with time, row and size limits.
- **Writes on request.** Read & write asks for Touch ID or your password and lasts until Loupe quits.
- **Dashboards, if you allow it.** With “Allow agents to manage dashboards” on, agents build and edit dashboards (queries, charts, variables, layout) on the connections they can read; open dashboards update as they work. It never lets a query write.
- **Everything recorded.** AI Activity lists each operation, its SQL and its outcome, separate from your own query history.

These are guard rails, not a sandbox. A database function can still have side effects, so a database user that can only read is the strongest protection; Loupe cannot control what an agent does with a terminal or with credentials found elsewhere.

<p align="center"><img src=".github/assets/mcp-activity.webp" width="860" alt="AI Activity: every agent operation, with a blocked write selected"></p>

## See how your data fits together

**Query Plans** read EXPLAIN in plain English and point at what may be slow.

<p align="center"><img src=".github/assets/plan.webp" width="760" alt="A PostgreSQL query plan explained in plain English, with an index insight"></p>

**Entity Timeline** rebuilds a record's history from the rows that point at it.

<p align="center"><img src=".github/assets/timeline.webp" width="760" alt="Entity Timeline: one user's journey rebuilt from related rows"></p>

**Schema Drift** compares two databases and explains what each difference means for a migration.

<p align="center"><img src=".github/assets/drift.webp" width="860" alt="Schema Drift findings between a staging and a production schema"></p>

**Relationships** maps a table's keys in both directions.

<p align="center"><img src=".github/assets/relationships.webp" width="760" alt="Relationships: the tables that reference attempts, and its columns"></p>

## When the database is slow

**Activity** (<kbd>⌘7</kbd>) shows what the server is doing now: every session with its state, how long its statement and transaction have run, and what it waits for. Blocking chains lead from each waiting session to the one holding it up, including a session sitting idle inside an open transaction. It reads only the server's monitoring views with your own account, says when that account sees less than the whole server, and never kills or cancels anything.

**Slow and unreliable networks.** A session signs in once and reuses its connections: on a link with 2.5 s round trips a table's first rows arrive in about 35 s instead of 55–60. How long a new connection may take to sign in follows the link as it is now, not as it was when the session opened, so a network that slows down keeps working; a pool whose connections are all running statements still says so after 10 s, and an unreachable server is said at once. A network that goes silent without closing anything never leaves Loupe waiting forever: an unanswered connection is replaced, a statement ends at its time limit, the health check says "Not responding", and a COMMIT whose answer never came is reported as unknown, never as committed or rolled back. Nothing you ran is ever sent twice.

## Made for the Mac

Loupe's own Rosewood palette in light and dark, plus Rosé Pine, Catppuccin, Vesper and Cyberdream, all set in Geist. Native window chrome, optional Liquid Glass (every surface a translucent tint of the theme over the Mac's glass, with its own Increase Contrast), a command palette on <kbd>⌘P</kbd>, a connection switcher on <kbd>⌘K</kbd>, and keyboard shortcuts for almost everything.

<p align="center"><img src=".github/assets/themes.webp" width="720" alt="Settings, Appearance: theme previews for Default, Rosé Pine, Catppuccin and Vesper"></p>

<br>

## Third-party software

Loupe includes open-source software; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
