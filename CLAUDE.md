# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Stdio MCP server for Synology DSM 7 (Python ≥ 3.12), built on the official `mcp` SDK **v2** and `synology-api` 0.9.4. The library is pinned because client.py relies on its internals (`BaseApi.shared_session`, `Authentication._get/_post`): re-check those on any bump. README.md is the end-user guide (setup, settings, tools); developer facts belong here. The PyPI name `mcp-synology` belongs to another project (cmeans/mcp-synology), so publishing would need a rename.

## Commands

```sh
uv sync                                   # create .venv with deps
.venv/bin/mcp-synology                    # run the server (stdio); needs SYNOLOGY_HOST/USER/PASSWORD
uv build                                  # wheel; must include src/mcp_synology/dsm_timezones.json
```

There is no test suite or linter configured; changes are verified against a real NAS. `.mcp.json` is gitignored (local connection details); credentials come from env vars only. Testing so far used an account in `administrators`; behaviour for a non-admin user is untested. Call tools in-process:

```python
import asyncio
from mcp import Client
from mcp_synology.client import Nas
from mcp_synology.config import Settings
from mcp_synology.server import build

async def main():
    s = Settings.from_env()
    async with Client(build(s, Nas(s))) as c:
        print((await c.call_tool("cloudsync_status", {})).structured_content)

asyncio.run(main())
```

Only make read-only DSM calls when testing against a real NAS. Don't call any tool above the read tier, or any library `set_*`/`create_*`/`task_run`/delete method, unless the NAS owner has explicitly asked: they change live state.

## Architecture

- **config.py**: `Settings.from_env()`, plus the `Tier` enum (read < write < destructive). Destructive also requires `SYNOLOGY_ALLOW_DESTRUCTIVE=1`.
- **client.py**: `Nas` owns the single DSM login.
  - synology-api shares one session across all API objects via the class attribute `BaseApi.shared_session`. `Apis` constructs them all; the first logs in.
  - `Nas.call(fn)` serialises every DSM call under a lock (MCP v2 runs sync tools in worker threads). On session errors 106/107/119 or a connection error it resets the session and retries once.
  - Raises `DsmError`, a `ToolError`. Only `ToolError` messages reach the client; other exceptions are masked as "Error executing tool".
  - Patches `Authentication._get/_post` to add HTTP timeouts, because the library sets none.
- **server.py**: `build()` registers tools through `tool(tier, annotations)`.
  - Tools above the configured tier are not registered at all.
  - Pydantic `title` keys are stripped from input schemas.
  - Each tool is a closure `run(a: Apis)` passed to `nas.call`.
  - Inside `run`, catch `SynoBaseException` only for expected DSM errors, and re-raise when `_must_propagate(e)`; otherwise re-login breaks.

### Result conventions (agent-facing; keep them consistent)

Output is shaped to minimise LLM context; the conventions are explained once in the `INSTRUCTIONS` constant in server.py (the server instructions sent to the client).
- Lists go through `_table()`: `{columns, rows}`, with values shared by every row hoisted to `all`, a common path prefix to `base`, and a shared date to `date`.
- `_compact()` drops null/false/0 values: absent means normal.
- `_page()` adds `next_offset`.

New tools should reuse these helpers rather than return raw DSM dicts.

### Adding a tool

Pick a `Tier` and annotations (`READ`/`WRITE`), register it in `build()` with `@tool(...)`, make DSM calls inside `run(a: Apis)` passed to `nas.call`, and shape output with `_table`/`_compact`/`_page` (pass `tz=clock.name` when it has times). Verify it read-only against a NAS, then add it to the README's "What it can see" table (the user-facing contract).

### Time handling

All times are shown in the NAS's own zone via `NasClock` (from `_clock(a)`, cached on the `Apis` object):
- DSM returns some times as epoch seconds (format with `clock.fmt`) and some as NAS-local strings (pass through with `clock.local`; DSM already applied DST). Never convert those strings with a fixed offset.
- The zone id comes from `SYNO.Core.Region.NTP` `get` and is mapped to an IANA name with `dsm_timezones.json`. That file was generated once, by hand, from DSM's `/usr/share/zoneinfo/Timezone/synotztable.json` (each id's `nameInTZDB`); regenerate it the same way if a DSM release changes its zone list.
- Pass `tz=clock.name` to `_table` for any table with times.

## DSM / library facts verified on DSM 7.3.2 (don't re-derive)

- Cloud Sync action codes: 0 = delete remote, 1 = download, 2 = upload, 3 = delete local.
- `connection_pause`/`connection_resume` with a negative conn_id act on **every** connection; `ConnId` is `ge=0`.
- `CoreStorage` (`SYNO.Core.Storage.*`) returns error 101; storage comes from `SysInfo.get_volume_info()`.
- `SYNO.Core.SyslogClient.Log` `list`:
  - String parameters must be JSON-quoted (`logtype='"system"'`). Log types are `system`, `connection` and `cifs` (SMB).
  - `offset`/`limit` paginate, and `date_from`/`date_to` are true epoch seconds.
  - No working level parameter found (DSM's own Log Center JS uses `level` = `info`/`warning`/`err`, unverified); level is filtered client-side over a bounded scan.
- Task Scheduler: `get_task_config` fails with 4800 for event tasks, and `get_history_log` doesn't exist (103), so run output is unavailable.
- `SYNO.Core.DSMNotify` `notify action="load"` lists notifications; parameters are JSON in `msg` regardless of `isEncoded`.
- Package updates: no "update available" field exists. Compare installed versions with `SYNO.Core.Package.Server` `list` (the library's `list_installable()`) numerically (`_version_key`); string inequality misfires on manually installed newer versions. `is_security_version` flags security releases. `list_installable()` (`blloadothers=false`) returns only Synology's catalogue; `blloadothers=true` returns only third-party feeds (fetched live, ~3 s), so `packages` calls both. Packages in neither are reported as "not in catalogue".
- Hibernation: idle times are minutes (0 = never). `enable_log` is DSM's "HDD wake-up log" (wake entries in the system log); "system hibernation debugging mode" is `hibernation_debug_en`/`_level` in `SYNO.Core.SupportForm.Service` `get`. Its log isn't served by any API. No API reports a disk's current spin state.
- `SYNO.Core.ExternalDevice.Storage.USB` `list` needs `additional=["all"]` for product and share details.
- Cloud Sync: in-flight items' `bit_rate` is that file's rate in bytes/s (UI formats it as B/s). Summing them is **not** a connection throughput: sampled every 3 s the sum swung 0–19 Mbit/s while eth0 tx held 6–13 Mbit/s. DSM exposes no per-connection byte counter. Connection `max_upload_speed`/`max_download_speed` are bytes/s (UI shows /1024 as KB/s), 0 = unlimited. `schedule_info` is 168 chars, index `24*day + hour`, Sunday first, `'0'` = no sync (from `SYNO.ux.ScheduleTable` in `ext-3.4/ux/ux-all.js`). `pull_event_period` is seconds (UI label).
- Security Advisor: use `SysInfo.get_security_scan_status()` (summary, `lastScanTime`) and `get_security_scan_rules()` (`items` is a dict keyed by rule id). The `SecurityAdvisor` class's `general_info()` returns error 401 here.
- Certificates: `SYNO.Core.Certificate.CRT` `list`; `valid_from`/`valid_till` are OpenSSL-style GMT strings.
- File Station background tasks (`SYNO.FileStation.DirSize`, `.MD5`, `.Search`) are run by `_bg_task` through `_raw`, not the library: the task id must be JSON-quoted in `status`/`list`/`stop`/`clean` (the library's `get_dir_status` passes it bare and gets "No such task"), and its search helpers mangle `additional`. Each poll is a separate `Nas.call`, so the lock isn't held while waiting, and the task is always stopped (Search also cleaned) afterwards.
- DirSize given several paths returns one combined total, so `filestation_dir_size` starts one task per path. A missing path finishes with zero files instead of failing, so paths are checked with `getinfo` first (missing = code 408; a trailing or double slash = 418). `getinfo` echoes each requested path in order.
- Search on an unindexed folder walks the tree (`has_not_index_share` in the start reply). Results come back unordered unless `sort_by` is passed to `list`.
- `SYNO.Core.Share` `list` sizes (`share_quota_used`, `quota_value`) are MiB: the shares' total matched the volume's used bytes. `enable_share_cow` is taken to be the share's data checksum setting (not yet checked against DSM's UI) and `enable_share_compress` its compression.
- Cloud Sync per-task settings: `SYNO.CloudSync` `get_session_setting` (`sync_direction`, `no_delete`, `sync_attr_check_option`, ...) and `get_selective_sync_config` (filters; `filtered_max_upload_size` in bytes, 0 = none), both with `session_id`. An unknown `session_id` returns error 401. Files still to sync are counted per connection only.
- Recycle bin retention isn't a share setting: DSM keeps it in Task Scheduler tasks of type `recycle`. Their config `extra.clean_share_policy` (`clean_all`, `shares`) says which shares, `extra.clean_file_policy` (`policy` "time" with `time` in days) how old a file must be. Only `clean_all: true` with `policy: "time"` has been seen live. The `shares` list format and other policies are handled defensively but unverified.
- Data scrubbing per storage pool is in `SYNO.Storage.CGI.Storage` `load_info` → `storagePools[]`: `scrubbingStatus` (e.g. "schedule_done"), `is_scheduled`, `last_done_time`, `next_schedule_time` (epochs), and `progress` while running. Reading those two times as the last and next scrub is inferred from `scrubbingStatus` and the 3-month gap between them on the test NAS. `SYNO.Storage.CGI.Scrubbing` has no read methods (103 for get/list/status).
- Storage Analyzer (`SYNO.Core.Report*`, verified on DSM 7.4.1): the APIs accept GET only (POST returns 101; `_raw` sends GET). `SYNO.Core.Report` `list` gives the profiles (`id`, `profile_name`, schedule, `max_reports` rotation). `SYNO.Core.Report.History` `get` with `id` (JSON-quoted) lists runs as `histories[].time`, a NAS-local string like `2026-12-18_04-00-02`. `SYNO.Core.Report.Analyzer.Share` `usage` with JSON-quoted `profile` and `time` and `filter={}` returns `analyses[]` per share: `size` and `count` include the share's `#recycle`, reported again as `recycle_size`/`recycle_count`. Subfolders: the same call with `filter={"path": <path_id>, "folder_id": <path_id>}`; rows are folders only (plus a `..` row and rows without `count`, both skipped), so files directly in a folder are the parent minus its subfolders. `path_id`s differ between runs, so paths are walked by name. An empty recycle bin still reports 74 bytes, so bins of 4 KB or less are shown as empty.
- `SYNO.CloudSync` `list_log` honours `date_from`/`date_to` (epochs).
- `SYNO.Core.CurrentConnection` `list` (verified on DSM 7.4.1; the library's wrapper uses `get`, untested) returns `items[]`, `total` and `systime`. `type` is `HTTP/HTTPS`, `SMB3` or `NFS`; SSH sessions are not listed. `time` and `first_login_time` are NAS-local strings. `time` is last activity: a DSM session signed in on 23 Nov showed `time` 17:04:47, then 17:28:30 after the session made a request. For SMB, `descr` is the shared folder. NFS rows have no `who` and `time` is the request time. DSM sign-ins stay listed until their session expires, so entries over a year old appear.
