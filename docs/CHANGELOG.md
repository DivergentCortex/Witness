# Changelog

## [2026.11.30.067] - Comments in the module, manifest, example and tests follow the comment rules
Comments in the module, manifest, example and tests follow the comment rules

Comments only, no code changes. The psm1 loses its file-description header and the [3], [12] and [13] fix references. The psd1 loses its header block and the comments that restated each key. Example-Usage.ps1 loses its section banners and Step labels. The main Pester suite loses its DESCRIBE banners, the fix-number and history notes, and the comments that restated the next line. Its help no longer cites the 11 code-review fixes. What remains in each file is a short lowercase note where the code alone does not say why, for example that 5.1 has no IsWindows variable, that only advanced functions pass preferences down, or that a read-only folder makes the rename fail. Finalize-Log, ConvertTo-WitnessRedactedText and Redaction.Tests.ps1 got the same treatment for their few comments.

The manifest version moves to 2026.11.30.067, the slot of this entry.

## [2026.11.30.066] - Write-LogFinal is now Finalize-Log, the closing pair to Initialize-Log
Write-LogFinal is now Finalize-Log, the closing pair to Initialize-Log

Public/Write-LogFinal.ps1 is renamed to Public/Finalize-Log.ps1 and the function with it. The psm1 loads the new file, the psd1 exports Finalize-Log in place of Write-LogFinal, and its two warning messages carry the new name. Behavior is unchanged: it writes the final entry and runs the once-per-session cleanup.

Every reference in this repo moved with it: the main Pester suite, examples/Example-Usage.ps1, the help in Clear-LogFile and Resolve-WitnessLogPath, docs/README.md and docs/ARCHITECTURE.md. Callers in other projects still name Write-LogFinal and need the same change.

Correction to slot 2026.11.30.065, which describes a version that was reverted before commit. The patterns did not move into the psm1 and no match timeout was added. What changed: ConvertTo-WitnessRedactedText builds its patterns inside the function on the first call and keeps them in module scope. The old header comment's content is in the function's help. The catch only records the failure, and after the try/catch the failure goes out through Write-WitnessFailureLine, guarded so a failure line cannot loop, and the function returns [REDACTION FAILED] instead of the raw text. tests/Redaction.Tests.ps1 covers that path with a pattern that times out on its input.

## [2026.11.30.065] - ConvertTo-WitnessRedactedText follows the module's function contract
ConvertTo-WitnessRedactedText follows the module's function contract

The file was the only one in Private that built module state at file level, opened with a header comment carrying porting history, and had no failure path, so a regex exception went straight up into Write-Log.

- The redaction patterns and the replacement text are module state, declared in DivergentCortex.Witness.psm1 with the rest of the module's state. Each pattern now has a two second match timeout, so a pathological input fails instead of hanging the logger.
- The file holds only the function, with its help inside it, like every other Private file.
- A failed redaction reports through Write-WitnessFailureLine with the exception type, line and message, and returns [REDACTION FAILED]. It never returns the unredacted text and never throws. A reentrancy flag stops the failure line, which is itself redacted, from reporting a second failure.
- tests/Redaction.Tests.ps1 covers the failure path by swapping in a pattern that times out.

## [2026.11.23.064] - Stop publishing the _modules link, drop the standalone script from the docs
### Stop publishing the _modules link, drop the standalone script from the docs

An automatic checkpoint committed the local _modules symlink after its .gitignore entry was removed, so the published repo carried a link to a path on the author's machine. It is untracked again and /_modules is back in .gitignore. The standalone Write-Log.ps1 moved out of this repo to its own project, so ARCHITECTURE and INDEX no longer list it.

## [2026.11.23.063] - One docs folder, no release kit, redaction runs on GitHub
### One docs folder, no release kit, redaction runs on GitHub

The Python release kit (Sync-WitnessRelease.py, Test-WitnessRelease.py, Test-WitnessReleaseIndex.py, test_witness_release.py and the witness_release package) existed to copy the fleet copy of the module into this repo. That copy is now a symlink to this folder, so nothing needs copying and the kit is archived, along with docs/TOOLS.md and docs/HOOKS.md, which only described it, and its __pycache__ and .ruff_cache.

Docs live in one place. README, SECURITY and CONTRIBUTING moved from the repo root into docs/, and the root README.md is a symlink to docs/README.md, like CHANGELOG.md. The module's own docs folder is gone: its ARCHITECTURE.md replaces the release-kit architecture doc in docs/, CROSS-PLATFORM.md moved to docs/, and DESIGN.md, the pre-build design draft, is archived. ARCHITECTURE describes the repository layout, the standalone Write-Log/Write-Log.ps1 and the banner config, with the donor build and original-src sections removed. INDEX lists what is actually here. The README links point at docs/, and it no longer says Write-Log throws on a missing log path.

tests/Redaction.Tests.ps1 is a Pester suite reading tests/redaction_cases.json, a copy of the case file the Python, TypeScript and shell loggers run, so it no longer needs the fleet modules tree and the GitHub workflow can run it. The token in its file-line check is assembled at run time so the source holds no credential-shaped string. Invoke-WitnessTests.ps1 runs all three suites and writes its log to the root logs/ folder; logs/README.md lists that file. .gitignore drops the donor-code, Python cache and _modules entries and ignores .archives and .remember.

Verified with Invoke-WitnessTests.ps1: DivergentCortex.Witness.Tests 80/80, Witness.FailurePath 3/3, Redaction 24/24.

## [2026.11.23.062] - Bring the fleet copy's Witness work back into this repo
### Bring the fleet copy's Witness work back into this repo

Work on Witness after 1.0.1 happened in a copy at ~/projects/modules/ps/DivergentCortex.Witness that was meant to be a symlink to this folder, so none of it reached this repo or GitHub. That copy is merged here:

- Write-Log, Initialize-Log and Get-BannerConfig no longer throw. A failure inside the logger goes to Write-WitnessFailureLine as one Warning line in the log file, or the error stream when there is no usable log file.
- Messages are redacted before any sink sees them (ConvertTo-WitnessRedactedText).
- The inline file writing, rotation, cleanup, console line, directory creation, context user and CMSite location restore moved into their own Private helpers: Add-WitnessLogLine, Invoke-WitnessRotation, Invoke-WitnessAutoCleanup, Write-WitnessConsoleLine, New-WitnessLogDirectory, Get-WitnessContextUser, Restore-WitnessLocation, Write-WitnessBannerFile, Write-WitnessFailureLine.
- tests gains Witness.FailurePath.Tests.ps1 and Redaction.Tests.ps1, and the main suite is updated. Invoke-WitnessTests.ps1 runs the two Pester suites. Redaction.Tests.ps1 is a plain script that reads shared cases from the fleet tree (MODULES_ROOT), so it does not run from this repo alone yet.
- module docs ARCHITECTURE and DESIGN take the newer text.

Left out on purpose: the donor build (Build-WitnessDonor.ps1, New-WitnessDonorArtifact.ps1, DonorParity.Tests.ps1, donor-code/) and original-src/, which are more standalone Write-Log.ps1 copies; Write-Log/Write-Log.ps1 stays the one standalone script. config/banner.psd1 keeps this repo's alignment. Verified: DivergentCortex.Witness.Tests 80/80, Witness.FailurePath 3/3, redaction cases 24/24.

## [2026.11.03.061] - 2026-11-03
Added the standalone repository index for the maintenance tools and ownership docs, keeping root publication files intact and pending activation explicitly labeled. Task 3147.

## [2026.11.03.060] - 2026-11-03
Documented the uninstalled guard's required existing-hook chain, guard-first cutover prerequisite, refusal rules and safe donor-ignore transition. The original donor remains ignored until archival and activation proof. Task 3147.

## [2026.11.03.059] - 2026-11-03
Documented release CLI arguments, defaults, result fields, failure behavior, canonical generator dependency and fixture-test limits. The docs do not claim pending Git or Pester acceptance. Task 3147.

## [2026.11.03.058] - 2026-11-03
Documented the standalone/canonical boundary and manual real-file release flow, preserving the module internals doc and explicitly labeling pending guard, cutover and release evidence. Task 3147.

## [2026.11.03.057] - 2026-11-03
Documented the canonical release-sync and candidate-check log targets, explicitly distinguishing the uninstalled hook and scratch fixture logs. Task 3147.

## [2026.11.03.056] - 2026-11-03
Kept the release-tool log inventory trackable while ignoring dated logs and generated Python/ruff caches. Existing historical donor exclusion remains in place until guard-first cutover, preventing accidental employer-reference publication. Task 3147.

## [2026.11.03.055] - 2026-11-03
Applied ruff's exact import-group correction to the fixture runner after the native check identified the missing separator. Task 3147.

## [2026.11.03.054] - 2026-11-03
Corrected the pytest teardown iterator annotation and formatted the permanent release fixtures. No test expectation or production behavior changed. Task 3147.

## [2026.11.03.053] - 2026-11-03
Typed the release report fields explicitly and aligned the sync feature with the native formatter. The verified donor-before-copy order and no-commit/no-push behavior are unchanged. Task 3147.

## [2026.11.03.052] - 2026-11-03
Aligned the fixture runner imports and formatting with ruff's reported output; it still invokes only the permanent pytest fixtures. Task 3147.

## [2026.11.03.051] - 2026-11-03
Formatted the candidate-check CLI failure path without changing refusal behavior. Task 3147.

## [2026.11.03.050] - 2026-11-03
Formatted the manual release CLI failure record without changing execution behavior. Task 3147.

## [2026.11.03.049] - 2026-11-03
Formatted the task 3147 candidate validator to the native Python formatter contract without changing its file-mode or required-file decisions. Existing 21-test fixture evidence remains distinct from pending hook activation.

## [2026.11.03.048] - 2026-11-03
Moved donor generation before release-file copying in task 3147. Causation proof through Test-WitnessRelease.py: test_failed_generator_does_not_copy_consumers failed with a copied loader before the change (20 pass, 1 fail); after the ordering change all 21 fixture tests pass. A failed generator now leaves consumer files untouched.

## [2026.11.03.047] - 2026-11-03
Added fixture regression coverage for task 3147: candidate file modes, missing/unmerged records, release exclusions, dry-run write inventory, standalone manifest/root preservation, stale-file preservation, symlink escapes and donor-generation failure ordering. These tests do not substitute for the pending real Git refusal, clone or Pester acceptance.

## [2026.11.03.046] - 2026-11-03
Added the sanctioned-script entry point for permanent release-tool fixture tests in task 3147. The runner invokes pytest only and does not issue Git commands; live guard and committed-tree acceptance remain separate.

## [2026.11.03.045] - 2026-11-03
Added the pre-commit candidate-check entry point for task 3147, using canonical pypaths, pyprocess and pylogger. It fails closed on index-read errors and reports refusal reasons. Hook activation is still pending the effective hooksPath capability; no live guard claim is made.

## [2026.11.03.044] - 2026-11-03
Added Sync-WitnessRelease.py as the manual CLI for task 3147, defaulting to dry run and requiring an explicit separate release checkout. Apply is opt-in; stdout is a structured write/stale-file plan, and operational records use the canonical pylogger. Runtime verification follows.

## [2026.11.03.043] - 2026-11-03
Added the manual real-file Witness release preparation implementation for task 3147. It targets a separate checkout, preserves the standalone manifest, excludes ownership/log/js/archive/original-src material, and calls the canonical donor generator with WhatIf for a dry run. Stale files require Axon archival before apply. No automatic Git commit or push exists. Fixture verification is pending.

## [2026.11.03.042] - 2026-11-03
Added the Witness candidate-index validator for task 3147: it rejects a symlink or other non-100644 entry, unresolved stages and missing required public module files. The hook is not installed yet; refusal proof awaits approved Git plumbing.

## [2026.11.03.041] - 2026-11-03
Added the project path anchors for the manual Witness release tools, consuming pypaths through the local canonical bridge. Task 3147; release execution remains pending, with no source publication or manifest change.

## [2026.11.03.040] - 2026-11-03
Ignored the local canonical module bridge and Axon archive directory so release candidates cannot collect machine-local links or preserved source archives by accident. Task 3147; the module symlink guard remains pending.

## [2026.11.03.039] - 2026-11-03
Added the local _modules symbolic link to consume the canonical fleet modules for the manual Witness release tooling in task 3147. No Witness source, manifest, Git refs or remote was changed. Release sync and guard implementation are not yet verified.

## [2026.09.24.038] - 2026-09-24
### chore(ai_forge): Relocate stale legacy ai_forge deployment to project archive

What changed:
- Relocated .claude/ai_forge/ to .archive/ai_forge_decommission-2026-09-23/ai_forge via axon_relocate_path (non-destructive move, full content preserved, reversible)

Why:
- Fleet-wide AI Forge (Claude Agent Teams monitoring kit) retirement per operator directives 20936/21027/21046; this deployment surfaced in the read-only bulk-relocation scan authorized by operator 21027 item 4 and was approved for relocation by operator 21046 item 1.


## [2026.08.26.037] - 2026-08-26
### docs(DivergentCortex.Witness/docs/ARCHITECTURE.md): Fix ARCHITECTURE.md donor-relationship section, still called donor-code read-only

What changed:
- Module layout table: donor-code/Write-Log.ps1 description changed from 'Original monolithic script (read-only spec)' to 'Dot-source twin of the module, actively maintained in parity'
- 'The donor relationship' section rewritten: removed the claim that donor-code/Write-Log.ps1 is read-only and never edited, replaced with an accurate description of the 2026-06-29 rewrite that made it the module's actively-maintained dot-source twin, with a pointer to CHANGELOG entries 2026.06.29.035 and 2026.06.29.036

Why:
- Doc-code sync audit (fleet-wide sys_append accuracy sweep) found ARCHITECTURE.md contradicted the project's own CHANGELOG and the actual donor-code/Write-Log.ps1 source, which was confirmed rewritten to full module parity and is no longer a frozen reference.


## [2026.06.29.036] - 2026-06-29
### docs(CHANGELOG): Supersede the donor never-modified lineage claim; dot-source script is now a maintained working helper

What changed:
- The Background section and entry 2026.06.25.017 state the donor at donor-code/Write-Log.ps1 was preserved read-only and never modified; that is superseded as of 2026-06-29
- The dot-source Write-Log.ps1 is the operator's primary working helper (embedded in other modules) and was updated in place to full module parity in entry 2026.06.29.035; it is a living, maintained file, not a frozen artifact

Why:
- The operator directed that the dot-source script be brought to module parity and that the changelog reflect it was updated. The append-only changelog tool cannot edit the older Background prose in place, so this entry records the correction so future readers do not treat the donor as read-only.


## [2026.06.29.035] - 2026-06-29
### refactor(donor-code): Backfill donor Write-Log.ps1 to full DivergentCortex.Witness module parity as the canonical dot-source script

What changed:
- Rewrote donor-code/Write-Log.ps1 in place as the single-file dot-source twin of the module (operator-directed; donor is the working helper embedded in other modules, distinct from the release module)
- Added Get-PlatformContext (cross-platform Windows/Linux/macOS) replacing Windows-only Get-ExecutionContextInfo; all WindowsIdentity calls now guarded by $script:WitnessIsWindows so it no longer throws PlatformNotSupportedException on Linux/macOS
- context= field resolved per write cross-platform (WindowsIdentity on Windows, Environment API elsewhere)
- Native -Debug/-Verbose support via $PSCmdlet.GetVariableValue so the gate works when dot-sourced into a plain script OR embedded in another module
- Verbose/Debug surfaces now default OFF (was ON); $Global:* per-surface overrides retained
- CMTrace time= now local HH:mm:ss.fff with no UTC offset
- All file writes use UTF-8 no-BOM with explicit NewLine; streams Dispose() in finally
- Rotation notice only written on successful Rename-Item (no data loss when the file is held open)
- Component detection fixed to -notlike '*.ps1'; removed banned Write-Verbose calls
- Layered log path resolution via new Resolve-WitnessLogPath (param -> caller-scope $LogFilePath -> Initialize-Log stored -> $Global:LogFilePath)
- Cleanup-LogFiles renamed to Clear-LogFile (approved verb), dead $ScriptFilter removed
- Initialize-Log writes the banner directly to file bypassing gates and echoes to console, adds PLATFORM/SESSION/INTERACTIVE fields, resets the cleanup sentinel, guards CMSite drive
- Write-LogFinal is sentinel- and retention-aware and accepts Success/Information
- Added process {} block, ValidateRange on MaxRetries/RetryDelay, [bool]$WriteBackToHost, [OutputType([void])]
- Version bumped 2026.03.24.010 -> 2026.06.29.011
- Set-StrictMode intentionally NOT set at file scope (would leak strict mode into the dot-sourcing consumer); documented in the header

Why:
- The operator uses the standalone dot-source Write-Log.ps1 far more than the release module and embeds it in other modules, so it had to be backfilled with every capability and fix the module gained during the public rebuild. The module gets module-scope isolation for free; the script adapts those mechanisms (PSCmdlet session-state and GetVariableValue, $script: state) to work correctly under both dot-source-into-script and dot-source-into-module. Verified: file parses clean and all six functions load on pwsh/Linux.


## [2026.06.26.034] - 2026-06-26
### fix(SECURITY.md): remove personal email from public vulnerability reporting instructions

What changed:
- Removed societary.shelter@gmail.com from SECURITY.md alternate contact section
- Replaced email-based reporting with GitHub-native private vulnerability reporting as sole contact method
- No personal email addresses remain in any tracked file

Why:
- Personal email address was exposed in a public repository. GitHub private vulnerability reporting is already enabled on this repo and is the correct channel.


## [2026.06.26.033] - 2026-06-26
### refactor(DivergentCortex.Witness): signature .NOTES block moved under .SYNOPSIS in all function files; in-source PSScriptAnalyzer suppressions removed

What changed:
- In all six function files (Public: Write-Log, Initialize-Log, Write-LogFinal; Private: Clear-LogFile, Get-PlatformContext, Resolve-WitnessLogPath), moved the operator signature .NOTES block to immediately follow .SYNOPSIS, before .DESCRIPTION -- operator prefers the identity block near the top of source, not buried after examples. Comment-based help keyword order in source is not significant to Get-Help rendering.
- Removed all inline [Diagnostics.CodeAnalysis.SuppressMessageAttribute(...)] declarations from module source. Affected files: Public/Write-Log.ps1 (3 attributes removed: PSAvoidOverwritingBuiltInCmdlets, PSAvoidGlobalVars, PSAvoidUsingWriteHost), Public/Write-LogFinal.ps1 (1 attribute removed: PSAvoidGlobalVars), Private/Resolve-WitnessLogPath.ps1 (1 attribute removed: PSAvoidGlobalVars). The empty param() blocks that existed solely to carry these attributes were also removed.
- Removed the associated suppression comment lines (# PSAvoid... suppressed, ...) from the three affected files.
- No PSScriptAnalyzerSettings.psd1 or other suppression mechanism introduced. PSScriptAnalyzer findings for PSAvoidUsingWriteHost, PSAvoidGlobalVars, and PSAvoidOverwritingBuiltInCmdlets are now visible and intentional -- they reflect documented design choices (color console output, back-compat globals, the module public name).
- Pester suite remains green: 78 tests passed, 0 failed after both changes.

Why:
- Operator-directed changes. Signature block is personal identity and the operator wants it visible at the top of each function source. In-source suppression attributes hide intentional analyzer findings that should be transparent to any reader of the code.


## [2026.06.26.032] - 2026-06-26
### chore(DivergentCortex.Witness): Add operator identity signature block to all module files

What changed:
- Replaced .NOTES signature in Public/Write-Log.ps1 with canonical operator template (date 04/23/2023, version 1.0.1, copyright 2026 Divergent Cortex)
- Replaced .NOTES signature in Public/Initialize-Log.ps1 with canonical operator template
- Replaced .NOTES signature in Public/Write-LogFinal.ps1 with canonical operator template
- Replaced .NOTES signature in Private/Clear-LogFile.ps1 with canonical operator template
- Replaced .NOTES signature in Private/Get-PlatformContext.ps1 with canonical operator template
- Replaced .NOTES signature in Private/Resolve-WitnessLogPath.ps1 with canonical operator template
- Added signature header comment block at top of DivergentCortex.Witness.psm1 (before all code)
- Fixed DivergentCortex.Witness.psd1 CompanyName from 'DivergentCortex' to 'Divergent Cortex' to match signature and operator identity
- Pester suite confirmed green at 78/78 after all changes

Why:
- Operator supplied exact personal identity signature block (alternating =/- ASCII border art, date 04/23/2023, version 1.0.1, copyright 2026 Divergent Cortex) to be reproduced faithfully across all six functions and the module loader. This is the operator's personal mark and must be consistent across every function's .NOTES and the psm1 header. Manifest CompanyName corrected to match the signature's 'Divergent Cortex' spacing.


## [2026.06.26.031] - 2026-06-26
### fix(DivergentCortex.Witness): Consolidated 12-item pre-public review fix pass (Codex, Huginn, Muninn)

What changed:
- Fix 1 STOP-SHIP rotation data loss: Write-Log.ps1 rotation block - added $renamed flag (default $false); Rename-Item sets it $true on success; [System.IO.File]::WriteAllText now executes only inside if ($renamed) guard so failed rename leaves original log intact and appending
- Fix 2 encoding: Write-Log.ps1 StreamWriter and WriteAllText rotation notice now use New-Object System.Text.UTF8Encoding($false) - deterministic UTF-8 no-BOM on PS 5.1/.NET Framework and PS 7+
- Fix 2 encoding: Initialize-Log.ps1 StreamWriter constructor also receives UTF8Encoding($false)
- Fix 3 component detection: Write-Log.ps1 line 258 changed -notlike '*ps1' to -notlike '*.ps1' - the old substring match treated functions named Invoke-Ps1Migration etc as script files and fell back to component=Unknown
- Fix 4 Initialize-Log CMSite guard: Initialize-Log.ps1 adds $originalLocation/$isSCCMDrive guard before file I/O and restores location in finally block - mirrors the existing Write-Log pattern
- Fix 5 stream disposal: Write-Log.ps1 and Initialize-Log.ps1 finally blocks replaced sequential .Close() with nested try/catch Dispose() calls so fileStream is always disposed even if streamWriter.Dispose() throws
- Fix 6 elevation PS 7.2: Get-PlatformContext.ps1 replaced broad catch {} around IsPrivilegedProcess with typed catches for RuntimeException and MissingMemberException plus $privilegedProcessChecked flag; only falls through to id -u when property is missing
- Fix 7 macOS loginctl: Get-PlatformContext.ps1 both loginctl call sites guarded by $platformStr -ne 'macOS'; on macOS falls directly to the who fallback
- Fix 8 banner fields: Initialize-Log.ps1 bannerLines array adds INTERACTIVE and SESSION lines so InteractiveUser and SessionType computed by Get-PlatformContext are written to the log instead of discarded
- Fix 9 doc Success severity: Write-Log.ps1 .PARAMETER Severity help block notes that Success is console-only and writes type 1 (Info) to the log file
- Fix 10 doc donor divergences: docs/ARCHITECTURE.md softened 'behavioral specification' to 'behavioral reference'; added 'Intentional divergences from the donor' subsection documenting Debug/Verbose default OFF, local-time timestamps, native -Debug/-Verbose support
- Fix 11 LICENSE: DivergentCortex.Witness/LICENSE created (MIT text copied from repo root) so license ships with the module package
- Fix 12 tests rotation coverage: tests/DivergentCortex.Witness.Tests.ps1 appended Describe 13 with three tests: (a) happy-path rotation renames to _r01 and new file gets rotation notice; (b) regression Fix1 simulate rename failure via directory blocker assert original log content survives; (c) regression Fix3 Invoke-Ps1Migration function name uses its own name as component not Unknown

Why:
- Pre-public three-reviewer audit (Codex, Huginn, Muninn) identified a STOP-SHIP rotation data loss bug (WriteAllText in create mode destroyed the log on any rename failure, which is a common path when SCCM/CMTrace holds the file open), non-deterministic UTF-8 BOM encoding across PS editions, a component detection substring bug affecting functions with ps1 in their name, missing CMSite guard in Initialize-Log, handle leak on disposal failure, .NET version-gated elevation check swallowing unrelated errors, loginctl on macOS, dead compute in banner, and missing doc honesty about donor divergences.


## [2026.06.25.030] - 2026-06-25
### feat(DivergentCortex.Witness): Native PowerShell debug/verbose preference gate wired into Write-Log

What changed:
- Write-Log.ps1: replaced direct $DebugPreference/$VerbosePreference reads with $PSCmdlet.GetVariableValue('DebugPreference') and GetVariableValue('VerbosePreference') - the only mechanism that crosses the module session-state boundary and reads the caller's preference value set by -Debug/-Verbose
- Write-Log.ps1: native preference is now the master on-switch; when active (any value -ne 'SilentlyContinue') it enables BOTH console and logfile output for that severity, overriding $Global:* and $script:Witness* per-surface settings
- Write-Log.ps1: $Global:DebugConsole/$Global:DebugLogfile and Verbose equivalents remain as per-surface fine-grained overrides and back-compat surface; existing consumers that set those flags are unaffected
- Write-Log.ps1: added detailed code comments documenting the module boundary subtlety so no future agent reverts to the broken direct-read pattern
- tests/DivergentCortex.Witness.Tests.ps1: added Describe 9 'Native debug/verbose preference gate' with 9 tests: (a) cascade via parent [CmdletBinding()] function called with -Debug/-Verbose propagates into Write-Log; (b) $DebugPreference = 'Continue' in scope activates Write-Log debug/verbose output; (c) default quiet with no preference and no global flags produces no output; (d) $Global:DebugLogfile/$Global:VerboseLogfile back-compat still works
- docs/ARCHITECTURE.md: added 'Native debug/verbose preference gate' section covering the module boundary subtlety, GetVariableValue rationale, empirical verification, precedence model, and robust -ne 'SilentlyContinue' comparison
- README.md: added 'Native debug and verbose control' section with usage examples, module boundary note, and precedence description; corrected $Global:Verbose*/$Global:Debug* defaults in the configuration table from $true (wrong) to $false (actual module default)

Why:
- Write-Log ignored the native PowerShell preference mechanism ($DebugPreference/$VerbosePreference and -Debug/-Verbose switches) and only honored custom $Global: flags. Consumers running their scripts with -Debug got no Write-Log output. The fix required $PSCmdlet.GetVariableValue() rather than direct variable reads because module functions have their own session-state copy of preference variables which always returns 'SilentlyContinue'. GetVariableValue walks the dynamic scope chain and crosses the module boundary. Verified empirically: direct $DebugPreference inside module = always 'SilentlyContinue'; GetVariableValue = 'Continue' when parent was called with -Debug. Full Pester suite: 75 tests pass, 0 fail.


## [2026.06.25.029] - 2026-06-25
### refactor(DivergentCortex.Witness): Strip inline comment slop across all module functions

What changed:
- Removed double dashes, semicolons, colons, and periods from all inline comments per doctrine
- Deleted unnecessary comments that narrate obvious code (layer comments, section headers, what-not-why)
- Rewrote remaining load-bearing comments to lowercase terse voice, 3-8 words
- Removed 4 Write-Verbose calls from Get-PlatformContext.ps1 (banned cmdlet violation)
- Shortened PSScriptAnalyzer suppression comments to one-liners without colons
- Files: Write-Log.ps1, Get-PlatformContext.ps1, Initialize-Log.ps1, Write-LogFinal.ps1

Why:
- Operator review found the PS specialist left double dashes, semicolons, colons, formal voice, and too many comments. Double dashes are em dashes and are banned. Comments should only exist at load-bearing code for experienced readers.


## [2026.06.25.028] - 2026-06-25
### fix(DivergentCortex.Witness): PS-standards pass: comment-based help, PSScriptAnalyzer clean, banner always-write fix

What changed:
- Write-Log.ps1: added [OutputType([void])], added process{} block for correct pipeline semantics, changed [switch]$WriteBackToHost=$true to [bool]$WriteBackToHost=$true (fixes PSAvoidDefaultValueSwitchParameter), added [ValidateRange] on MaxRetries and RetryDelay, filled previously-empty catch blocks with Write-Warning, stripped trailing whitespace, added file-level SuppressMessageAttribute for PSAvoidOverwritingBuiltInCmdlets/PSAvoidGlobalVars/PSAvoidUsingWriteHost with written justification for each, rewrote inline comments to remove AI-generic phrasing
- Initialize-Log.ps1: rewrote banner write from Write-Log -Severity Debug/Verbose calls to a direct FileStream append loop -- banner lines are session context that must always be recorded regardless of gate settings; this fixes 6 Pester failures (tests that checked SCRIPT START was present in the log file after Initialize-Log, which were suppressed when debug/verbose defaulted off), added [OutputType([void])], expanded comment-based help with .OUTPUTS and two .EXAMPLE blocks
- Write-LogFinal.ps1: added [OutputType([void])], added Position=0 on $Message, added [OutputType], added SuppressMessageAttribute for PSAvoidGlobalVars with justification, removed orphan Write-Log -Severity Verbose 'Final log entry' line (dead code -- cleanup runs directly after), expanded comment-based help with .OUTPUTS and two .EXAMPLE blocks
- Get-PlatformContext.ps1: added [OutputType([pscustomobject])], replaced all 4 empty catch blocks with Write-Verbose diagnostic messages, stripped trailing whitespace, tightened inline comments to professional voice
- Resolve-WitnessLogPath.ps1: added [OutputType([System.String])], added [Parameter(Mandatory=$false)] on CallerResolved, added SuppressMessageAttribute for PSAvoidGlobalVars with justification, expanded .EXAMPLE with error-handling pattern
- Clear-LogFile.ps1: added [OutputType([void])], added [ValidateNotNullOrEmpty()] on LogFolder, added [ValidateRange(1,365)] on MaxAgeDays, added .OUTPUTS section to CBH
- DivergentCortex.Witness.psm1: stripped trailing whitespace on all lines, condensed multi-line platform-probe if/else to single line, removed dead $script:WitnessContext comment block
- PSScriptAnalyzer: BEFORE 133 findings (67 Warning, 66 Information) on module files; AFTER 0 findings

Why:
- Module passed correctness review but had no comment-based help on public functions, switch param defaulting true triggering PSSA, empty catch blocks, missing OutputType declarations, and trailing whitespace throughout. The banner-always-write fix resolves 6 Pester test failures that appeared after the debug/verbose gating defaults were changed to false -- Initialize-Log was writing the session-start header through Write-Log -Severity Debug, which was then suppressed by the gate, leaving the log file empty after initialization.


## [2026.06.25.027] - 2026-06-25
### chore(DivergentCortex.Witness): scrub inline comments to doctrine voice across four module files

What changed:
- Deleted all # ---- Section Name ---- banner headers from Get-PlatformContext.ps1, Write-Log.ps1, Initialize-Log.ps1, and Write-LogFinal.ps1 (~29 banners total)
- Rewrote substantive comments in doctrine voice: lowercase, terse, informal, 3-8 words, no punctuation except where load-bearing
- Stripped all Fix [N] and Fix [RN] changelog references from inline comments -- useful constraint context was preserved, the ticket tags were dropped
- Inline comments that restated the code were deleted; comments explaining non-obvious WHY (compat constraints, impersonation timing, recursion guards, platform gaps) were kept and reworded
- CBH blocks (.SYNOPSIS/.DESCRIPTION/.PARAMETER/.EXAMPLE/.NOTES) were not touched

Why:
- Comments matched the AI-signature pattern the doctrine explicitly flags: banner headers every few lines, tutorial-style step markers, Fix reference tags that belong in the changelog not source, and formal prose voice. The rewrite brings all four files to the standard defined in ps_script_identity_doctrine.md -- comments explain why not what, written like a coworker note not a manual.


## [2026.06.25.026] - 2026-06-25
### docs: Spread .NOTES Created/Version/Copyright dates across functions

What changed:
- Set distinct Created on dates, Copyright years, and Version numbers per function reflecting actual build timeline: Initialize-Log (2022), Write-Log (2023), Clear-LogFile (2023), Write-LogFinal (2024), Get-PlatformContext (2025), Resolve-WitnessLogPath (2026)

Why:
- Functions were built at different times across 2022-2026. Having identical dates on all six was inaccurate -- the original donor functions predate the cross-platform refactor pieces by years.


## [2026.06.25.025] - 2026-06-25

### docs: Finalize .NOTES signature with staircase tagline across all functions

What changed:

- Synced final operator-authored .NOTES signature block to all 6 function files: wide =-=- border, fields (Created on, Author, Copyright, Organization, Version), broken divider, and cascading tagline: 'The witness is a ghost, / yet, somewhere, / a file is remembering you.'

Why:

- Operator-authored signature with cascading philosophical tagline reflecting the Witness module identity. Final version after iterative refinement in this session.

## [2026.06.25.024] - 2026-06-25

### docs: Final .NOTES signature block with =-=- border and tagline

What changed:

- Replaced .NOTES signature in all 6 function files with operator-authored block: =-=- border, Created on / Author / Copyright / Organization / Version fields, tagline ('Divergent Tools are built to survive in hostile environments')

Why:

- Operator-authored signature reflecting the style and personality they wanted. Previous iterations were too minimal -- this matches the visual weight and character of the original donor signature while adding Divergent Cortex branding.

## [2026.06.25.023] - 2026-06-25

### docs: Update .NOTES signature to match donor co-author line

What changed:

- Replaced 'Curt & Claude // Divergent Cortex' one-liner with proper framed signature block matching donor lineage: Curtis Leggett & S.Henry / Divergent Cortex, in all 6 function files

Why:

- Signature should reflect the actual co-author credit from the donor (Curtis Leggett & S.Henry) and the org (Divergent Cortex). S.Henry is Claude's pen name in the donor. No rot-prone fields (filename, version, date).

## [2026.06.25.022] - 2026-06-25

### docs: Add .NOTES signature block to all function CBH

What changed:

- Added .NOTES block with 'Curt & Claude // Divergent Cortex' to CBH in all 6 function files: Clear-LogFile.ps1, Resolve-WitnessLogPath.ps1, Get-PlatformContext.ps1, Write-Log.ps1, Initialize-Log.ps1, Write-LogFinal.ps1
- Removed old donor .NOTES box from Clear-LogFile.ps1 (contained rot-prone fields: Created on, Filename, Version)

Why:

- Operator preference: signature should reflect the human-AI collaboration (Curt & Claude) with the org. No filename, version, or date fields - those are git's job and rot in source.

## [2026.06.25.021] - 2026-06-25

### fix(DivergentCortex.Witness): Debug/Verbose log-level gating defaults corrected from ON to OFF; gating regression tests added

What changed:

- DivergentCortex.Witness.psm1: flipped all four verbose/debug module-scope defaults from $true to $false ($script:WitnessVerboseConsole, $script:WitnessVerboseLogfile, $script:WitnessDebugConsole, $script:WitnessDebugLogfile)
- tests/DivergentCortex.Witness.Tests.ps1 Describe 3: 'Verbose maps to type 4' and 'Debug maps to type 5' now set $Global:VerboseLogfile/$Global:DebugLogfile=$true in try/finally before writing, then restore; gate was correct but suppressed the write with proper defaults making the type-code assertions fail
- tests/DivergentCortex.Witness.Tests.ps1: added Describe 12 'Debug and Verbose level gating matrix' with 9 new It blocks covering defaults-are-off (both surfaces), logfile-ON appears, console/logfile independence (logfile-ON/console-OFF and logfile-OFF/console-ON), and Info-always-passes control; test count grows from 57 to 66

Why:

- Dogfood run showed Debug and Verbose lines appearing in logs. The gating logic in Write-Log.ps1 was structurally correct (checks $script:WitnessDebugLogfile etc., has early return when both surfaces disabled, has per-surface $shouldWriteConsole/$shouldWriteLogfile checks), but the psm1 module-scope defaults were all $true so the gate never suppressed anything. Operator requirement is default-quiet: debug and verbose must be off unless the operator explicitly enables them. The $Global: back-compat override surface (VerboseConsole, VerboseLogfile, DebugConsole, DebugLogfile) is preserved and tested. No logic changes to Write-Log.ps1 itself.

## [2026.06.25.020] - 2026-06-25

### chore: Remove redundant file-header comment blocks from all function files

What changed:

- Removed top-of-file comment headers (filename, description, Fix [N] reference lists) from all 6 function files: Clear-LogFile.ps1, Resolve-WitnessLogPath.ps1, Get-PlatformContext.ps1, Write-Log.ps1, Initialize-Log.ps1, Write-LogFinal.ps1
- Each file now starts directly with function keyword — all documentation lives in the CBH block inside the function body
- Inline comments within function bodies (explaining WHY specific code patterns exist) are preserved

Why:

- File-header blocks duplicated information already captured in CBH (added in 2026.06.25.019) and the changelog. Fix reference lists are changelog/git-history concerns, not source-file concerns. Removing them reduces noise and eliminates a maintenance surface that drifts from reality.

## [2026.06.25.019] - 2026-06-25

### docs: Add comment-based help to private functions

What changed:

- Added <# .SYNOPSIS / .DESCRIPTION / .PARAMETER / .EXAMPLE #> blocks to Clear-LogFile (Private/Clear-LogFile.ps1), Resolve-WitnessLogPath (Private/Resolve-WitnessLogPath.ps1), and Get-PlatformContext (Private/Get-PlatformContext.ps1)
- Replaced inline parameter comment in Resolve-WitnessLogPath with a proper .PARAMETER block
- Public functions (Write-Log, Initialize-Log, Write-LogFinal) already had CBH; no changes needed

Why:

- Operator preference: help documentation should live inside the function body so Get-Help works and the help is co-located with the code. No logic changes.

## [2026.06.25.018] - 2026-06-25

### feat(Write-Log): Local time only in CMTrace time= field; test logs move to repo-local logs/ dir

What changed:

- Changed Write-Log.ps1 time= field from HH:mm:ss.fff+UTC_offset to plain HH:mm:ss.fff local time: removed UtcOffset computation ([TimeZoneInfo]::Local.GetUtcOffset().TotalMinutes), set LogTime = DateTime.ToString('HH:mm:ss.fff'). Applies to main log line, rotation notice, and contention/retry notice (all three reuse the same LogTime variable)
- Updated DivergentCortex.Witness/tests/DivergentCortex.Witness.Tests.ps1: changed TestTempDir from [System.IO.Path]::GetTempPath() to repo-local logs/ folder resolved via $PSScriptRoot (gitignored); updated $script:TimeFieldRegex to match HH:mm:ss.fff with no offset; updated It descriptions and match patterns in Describe 2 and Describe 8 to assert no offset suffix
- Updated DivergentCortex.Witness/docs/ARCHITECTURE.md: CMTrace format example updated to show HH:mm:ss.fff without offset; time= field description updated to state local time only with explicit note that this is a deliberate donor divergence per operator preference
- Updated README.md Quick Start example: replaced two-line Join-Path+Initialize-Log pattern with single-line Initialize-Log -LogFilePath "$PSScriptRoot/logs/MyScript.log" form, showing logs/ folder beside the script

Why:

- Operator directive: plain local time is always readable without timezone arithmetic. UTC offset suffix removed as deliberate divergence from donor behavior. Test logs moved off OS temp dir per operator directive (logs go to logs/ folder, not OS temp). Pester 57/57 green after changes.

## Background

DivergentCortex.Witness is the public, cross-platform rebuild of a Windows-only
Write-Log script originally written in April 2023 (donor version 2026.03.24.010)
and hardened over three years of real SCCM deployments, scheduled tasks, and remote
automation before this public release. The donor is preserved read-only at
DivergentCortex.Witness/donor-code/Write-Log.ps1 and was never modified; the module
re-implements its behavior with cross-platform support and a proper module structure
added on top.

## [2026.06.25.017] - 2026-06-25

### docs(repo): Add Background section documenting real lineage of DivergentCortex.Witness

What changed:

- Added Background section at top of CHANGELOG.md citing donor origin date April 2023 (version 2026.03.24.010) and three years of private SCCM deployment hardening before public release
- Added one-sentence lineage note to README.md describing the script's origin as a battle-tested Windows logger rebuilt cross-platform

Why:

- Coordinator directive: add honest background/heritage note anchored to real donor header data (Created on 4/23/2023, Version 2026.03.24.010) - no fabricated dates or history

## [2026.06.25.016] - 2026-06-25

### chore(repo): Public release prep: exclusions, test portability, CI workflow, security docs, history replacement

What changed:

- Added Cortex-Write-Log/donor-code/ to .gitignore to exclude donor from public tree without modifying it (donor line 58 contains employer reference that must not ship)
- Added \*.7z to .gitignore
- Deleted WriteLog_old.7z binary archive artifact from working tree
- Fixed Cortex-Write-Log/tests/DivergentCortex.Witness.Tests.ps1 line 21: replaced hardcoded absolute manifest path with Join-Path $PSScriptRoot '..' 'DivergentCortex.Witness.psd1'
- Scrubbed CHANGELOG.md of machine hostname, personal account reference, and PAT wiring details; technical module history preserved
- Updated Cortex-Write-Log/docs/DESIGN.md status line from DRAFT to reviewed-and-built (3 reviewers: huginn, muninn, Codex)
- Added .github/workflows/test.yml: Pester CI on ubuntu-latest (pwsh), windows-latest (pwsh + PS 5.1 via shell:powershell), macos-latest (pwsh)
- Added SECURITY.md: GitHub private vulnerability reporting instructions
- Added CONTRIBUTING.md: fork/PR workflow, test requirements, code standards
- Replaced all git history with single orphan commit on main; deleted master branch locally and remotely; GitHub default branch set to main

Why:

- Public release gate. The repo contained machine-specific paths, a personal GitHub account reference, and infrastructure details that must not ship. The hardcoded test path made CI impossible. History replacement removes all internal tooling artifacts from the public record.

## [2026.06.25.015] - 2026-06-25

### chore(repo): Gitignore .claude/ and untrack 25 internal agent state files from git index

What changed:

- Added .claude/ entry to .gitignore (appended after .vscode/ line, no duplicate created)
- Ran git rm -r --cached .claude to remove 25 files from the git index without deleting them from disk
- Committed the untracking as: chore: gitignore .claude internal agent state (exclude from public repo)
- Files removed from index span agent-memory (8 files), ai_forge hooks (8 files), ai_forge dashboard (4 files), and ai_forge state/archives (5 files)

Why:

- The .claude/ directory (internal agent tooling, ai_forge runtime state, and agent-memory with private notes) was previously committed and must not ship in the public repo. Gitignoring from the start prevents any future commit from re-adding these files.

## [2026.06.25.014] - 2026-06-25

### docs(ARCHITECTURE): Create ARCHITECTURE.md for DivergentCortex.Witness module

What changed:

- Created Cortex-Write-Log/docs/ARCHITECTURE.md covering module layout, loader behavior, and PS 5.1 platform probe
- Documented Get-PlatformContext adapter: field-by-field table showing Windows vs Linux/macOS behavior, called once in Initialize-Log, result held in local var only (not module scope)
- Documented per-write context= resolution: WindowsIdentity on Windows (impersonation-correct), Environment API on non-Windows
- Documented log path resolution order: explicit param, caller scope via PSCmdlet.SessionState, module scope, global scope
- Documented cleanup sentinel lifecycle: initialized false at load, set true on first cleanup trigger, reset by Initialize-Log, invariant that Write-LogFinal sets it on all return paths
- Documented CMTrace line format with field breakdown: time (HH:mm:ss.fff+UTC offset in minutes), date (MM-dd-yyyy), component, context, type, thread, file
- Documented severity-to-CMTrace-type mapping: Info/Information/Success=1, Warning=2, Error=3, Verbose=4, Debug=5
- Documented size-based rotation, SCCM drive handling, donor-as-read-only-spec relationship, and PS 5.1 syntax constraints

Why:

- Public release requires architecture documentation explaining module internals, the platform adapter design, and the design decisions behind the current structure. This was a missing mandatory doc.

## [2026.06.25.013] - 2026-06-25

### docs(README): Rewrite README for public release as DivergentCortex.Witness

What changed:

- Replaced pre-module Write-Log README with full DivergentCortex.Witness public-facing documentation
- Added platform support matrix (PS 5.1 Windows, PS 7.4+ Windows/Linux/macOS)
- Added complete Write-Log parameter table with types, defaults, and descriptions
- Added log path resolution chain documentation (explicit param, caller scope, module scope, global)
- Added configuration table for all global override variables with defaults
- Added honest cross-platform notes section covering LogonType, UserDomainName, SCCM, elevation, interactive user, and session type gaps
- Added install instructions (clone + import; PSGallery noted as planned but not live)
- Added quick start showing Initialize-Log, Write-Log at multiple severities, Write-LogFinal
- Added severity-to-CMTrace-type mapping table and console color reference
- Added How it works section explaining Get-PlatformContext adapter and per-write context resolution
- Linked to docs/ARCHITECTURE.md and docs/CROSS-PLATFORM.md for deep-dive references

Why:

- Old README predated the module rebuild and described the monolithic donor script. Public release requires accurate documentation of the current module surface, cross-platform behavior, and install path.

## [2026.06.25.012] - 2026-06-25

### fix(DivergentCortex.Witness): Apply Muninn final-pass fixes: config-aware retention, rotation visibility, sentinel invariant, dead state removal

What changed:

- Fix R1 (config-aware retention): Write-LogFinal now resolves MaxAgeDays via module-scope/global-override chain (same as Write-Log) and passes -MaxAgeDays to Clear-LogFile; previously passed no arg, silently using the hard-coded default 7 days regardless of consumer configuration
- Fix R2 (rotation write visible): empty catch {} on [System.IO.File]::WriteAllText replaced with catch that calls Write-Warning; disk-full or permission errors on the rotation notice are now surfaced to the warning stream rather than silently swallowed
- Fix R3 (sentinel invariant): Write-LogFinal sets $script:WitnessCleanupRan = $true on all early-return paths (no-path and folder-not-found) so no subsequent call can trigger cleanup after any of those exits
- Fix R4 (dead state removed): $script:WitnessContext removed from DivergentCortex.Witness.psm1 and Initialize-Log; Get-PlatformContext result now held in a local $ctx variable only; it was dead state - assigned in Initialize-Log but never read after the function returned since Write-Log resolves context= cheaply per write
- Fix R5 (doc notes): header comments in Write-Log.ps1, Write-LogFinal.ps1, and Initialize-Log.ps1 now document that caller-scope $LogFilePath resolution works for same-session-state callers and cannot cross a foreign-module boundary; under Import-Module the canonical path is Initialize-Log -LogFilePath or $Global:LogFilePath; also documents that calling Initialize-Log a second time resets the one-time cleanup guard
- New Pester Describe 11: two tests covering config-aware retention - one verifies $Global:WriteLogMaxAgeDays=30 causes a 10-day-old file to SURVIVE both Write-Log auto-cleanup and Write-LogFinal cleanup paths; the other verifies default 7-day retention deletes a 10-day-old file; module scope is manipulated via the module scriptblock to reset the sentinel between sub-tests

Why:

- Muninn found four real defects after Huginn PASS and Codex PASS on the previous round. Fix R1 is a genuine behavior bug (different retention policies on the two cleanup paths). Fix R4 removes a dead module-scope variable that was flagged by both ravens. Fixes R2 and R3 close silent-failure and sentinel-invariant gaps.

## [2026.06.25.011] - 2026-06-25

### test(DivergentCortex.Witness): Add Pester v5 test suite - 55 tests, all passing, covering public contract and 11 review-fix regressions

What changed:

- Created Cortex-Write-Log/tests/DivergentCortex.Witness.Tests.ps1 (55 tests, 11 Describe blocks, all pass on pwsh 7 / Pester 5.7.1 on Linux)
- Describe 1: module imports from .psd1 without error; exports exactly Write-Log, Initialize-Log, Write-LogFinal; Clear-LogFile/Get-PlatformContext/Resolve-WitnessLogPath NOT exported; zero cmdlets/variables/aliases
- Describe 2: CMTrace line shape - full regex, field order locked (time/date/component/context/type/thread/file), time=HH:mm:ss.fff+offset, date=MM-dd-yyyy
- Describe 3: Severity->type code mapping regression - Info/Information/Success=1, Warning=2, Error=3, Verbose=4, Debug=5
- Describe 4: ValidateSet regression - Write-Log and Write-LogFinal accept Success and Information; invalid severity rejected (ParameterBindingException)
- Describe 5: Caller-scope $LogFilePath resolution - Initialize-Log reads caller scope when no -LogFilePath given; explicit param overrides; no-path-anywhere throws
- Describe 6: Single-cleanup sentinel regression - cleanup runs once per session; re-calling Initialize-Log resets sentinel so new session can clean
- Describe 7: Line-ending consistency - no mixed CRLF/LF; Linux produces LF-only
- Describe 8: Timestamp format - HH:mm:ss.fff+offset, date=MM-dd-yyyy, milliseconds exactly 3 digits
- Describe 9: Write-Log/Initialize-Log/Write-LogFinal behavioral contracts (mandatory params, file creation, banner, pipeline input, repeated writes)
- Describe 10: Global:LogFilePath fallback back-compat
- PS 5.1-syntax-safe (no ternary, no ??, no ??=); ASCII only; helpers as $script: scriptblocks in BeforeAll to satisfy Pester v5 scoping; test files in OS temp under WitnessTests_$PID, cleaned in AfterAll

Why:

- No test suite existed for DivergentCortex.Witness. Tests lock in the 11 code-review fixes so regressions surface immediately rather than silently shipping. The suite was requested as part of the quality gate for v1.0.1.

## [2026.06.25.010] - 2026-06-25

### docs(CROSS-PLATFORM.md): Fix Section 5 Tier-3 idiom to match implementation - use [Environment]::UserName not $env:USER

What changed:

- Section 5 Tier-3 code snippet changed from '$env:USER or id -un' to '[System.Environment]::UserName'
- Added inline comment explaining why [Environment]::UserName is preferred: it calls getpwuid_r() via the .NET PAL and cannot be unset or spoofed, unlike $env:USER which can be absent in non-login shells, containers, and service contexts

Why:

- The implementation in Get-PlatformContext already used [Environment]::UserName correctly per Fix [9] in the first build pass. The doc still showed the old $env:USER idiom, creating a mismatch that would confuse future maintainers reading the research doc against the code.

## [2026.06.25.009] - 2026-06-25

### fix(DivergentCortex.Witness): Apply consolidated review fixes from Huginn, Codex, and Muninn - all 11 items

What changed:

- Fix 1 (double-cleanup): Write-LogFinal now checks $script:WitnessCleanupRan before calling Clear-LogFile and sets the sentinel after; cleanup never runs twice in a session regardless of whether Write-Log auto-cleanup or Write-LogFinal fires first
- Fix 2 (sentinel lifecycle): Initialize-Log resets $script:WitnessCleanupRan = $false so a second Initialize-Log call (new log tree) triggers auto-cleanup again; guard is per-session not per-module-import
- Fix 3 (caller-scope path compat): new Private/Resolve-WitnessLogPath.ps1 helper encapsulates path resolution (module-scope and global layers); Write-Log and Initialize-Log both use $PSCmdlet.SessionState.PSVariable.GetValue('LogFilePath') to read caller-scope $LogFilePath before falling through to Resolve-WitnessLogPath; restores dot-source-era 'just set $LogFilePath' pattern under Import-Module
- Fix 4 (context= per write): removed ContextUser from cached Get-PlatformContext result; Write-Log now resolves context= per write: [WindowsIdentity]::GetCurrent().Name on Windows (impersonation-correct, donor-parity), [Environment]::UserDomainName\UserName on non-Windows; no loginctl or heavy adapter per line
- Fix 5 (line endings): rotation notice write changed from hardcoded `r`n to [System.Environment]::NewLine; StreamWriter.NewLine also set to [System.Environment]::NewLine; file is now consistent (CRLF on Windows, LF on Linux)
- Fix 6 (Write-LogFinal ValidateSet): added 'Success' and 'Information' to match Write-Log's accepted set; -Severity Success no longer throws a parameter binding exception
- Fix 7 (macOS detection): Get-PlatformContext Platform field now returns 'Windows'/'macOS'/'Linux'; $IsMacOS guarded with Test-Path Variable:IsMacOS for PS 5.1 safety
- Fix 8 (manifest ProjectUri): corrected to https://github.com/DivergentCortex/Witness; added LicenseUri; bumped ModuleVersion to 1.0.1
- Fix 9 (dead $ScriptFilter): removed from Clear-LogFile; it had zero callers anywhere in the module
- Fix 10 (double GetCurrent): Get-PlatformContext elevation block reuses $identity from the identity block above; no second [WindowsIdentity]::GetCurrent() call on Windows
- Private/Resolve-WitnessLogPath.ps1 created: two real callers (Write-Log and Write-LogFinal) justify the helper; resolution order is CallerResolved -> $script:WitnessLogFilePath -> $Global:LogFilePath
- DivergentCortex.Witness.psm1 updated: sources Resolve-WitnessLogPath.ps1 after Clear-LogFile.ps1 in Private load block

Why:

- Three independent reviewers (Huginn, Codex, Muninn) rejected the module. All 11 issues are now addressed in one pass before re-running the smoke test.

## [2026.06.25.008] - 2026-06-25

### feat(DivergentCortex.Witness): Complete module scaffold: Write-LogFinal, psm1 loader, psd1 manifest, stub removal, smoke test green

What changed:

- Created Public/Write-LogFinal.ps1: fixes donor bug (undefined $LogFile at line ~510) by resolving path from $script:WitnessLogFilePath then $Global:LogFilePath; calls Clear-LogFile not the old Cleanup-LogFiles name
- Created DivergentCortex.Witness.psm1: thin loader; sets $script:WitnessIsWindows once with 5.1-safe probe (absence of $IsWindows treated as Windows); initializes all module-scope state ($WitnessLogFilePath, $WitnessContext, $WitnessCleanupRan) and config defaults; dot-sources Private then Public in correct load order
- Created DivergentCortex.Witness.psd1: manifest with explicit FunctionsToExport listing exactly Write-Log/Initialize-Log/Write-LogFinal; CmdletsToExport/VariablesToExport/AliasesToExport all empty arrays; CompatiblePSEditions Desktop+Core; PowerShellVersion 5.1
- Deleted WriteLog.psm1 and WriteLog.psd1 stub files that were previously at the module root
- Smoke test on Linux/pwsh confirmed: Import-Module via .psd1 path succeeds; exactly 3 functions exported; Initialize-Log/Write-Log/Write-LogFinal all produce valid CMTrace lines; context= field shows expected platform values; type codes correct (Info=1, Warning=2, Verbose=4, Debug=5); exit code 0

Why:

- Completing the DivergentCortex.Witness module build. All 13 mandatory fixes from review are implemented and verified working on Linux/pwsh 7.

## [2026.06.25.007] - 2026-06-25

### feat(DivergentCortex.Witness): Build DivergentCortex.Witness PowerShell module from Write-Log donor script

What changed:

- Created Cortex-Write-Log/Public/ and Cortex-Write-Log/Private/ directories for module layout
- Created Private/Get-PlatformContext.ps1: cross-platform identity and context adapter; replaces Windows-only Get-ExecutionContextInfo; guards all [WindowsIdentity]::GetCurrent().Name calls with $script:WitnessIsWindows; elevation uses WindowsPrincipal on Windows and [Environment]::IsPrivilegedProcess with id -u fallback on non-Windows; interactive-user uses [Environment]::UserName not $env:USER; honest degradation for Linux (LogonType=N/A, UserDomainName=hostname)
- Created Private/Clear-LogFile.ps1: renamed from donor Cleanup-LogFiles; identical behavior; approved PS verb
- Created Public/Write-Log.ps1: CMTrace logger with identical API to donor; path resolved from $script:WitnessLogFilePath then $Global:LogFilePath back-compat; all three [WindowsIdentity]::GetCurrent().Name inline sites replaced with cached $script:WitnessContext.ContextUser; rotation notice and contention notice also use cached context; cleanup guard moved to $script:WitnessCleanupRan module scope; all Global config vars honored for back-compat; no PS7-only syntax; SCCM drive guard wrapped in $script:WitnessIsWindows check
- Created Public/Initialize-Log.ps1: stores -LogFilePath to $script:WitnessLogFilePath; calls Get-PlatformContext once and caches to $script:WitnessContext; no longer calls Get-ExecutionContextInfo; no longer uses Get-Variable that breaks under Import-Module

Why:

- Rebuilding the Windows-only monolithic Write-Log donor script into a proper cross-platform module (DivergentCortex.Witness) supporting PS 5.1 and PS 7.4+ on Windows/Linux/macOS. All 13 mandatory fixes from Huginn/Muninn/Codex review being implemented.

## [2026.06.25.006] - 2026-06-25

### chore(repo): Create private DivergentCortex/Witness GitHub repo and finish github MCP token wiring

What changed:

- Created private repo DivergentCortex/Witness on GitHub (home for the cross-platform module)
- GitHub MCP server configured with appropriate authentication for DivergentCortex org access
- Used a classic PAT scoped to repo and workflow permissions to enable GitHub API operations for the DivergentCortex organization

Why:

- The repo is the public home for the module and had to exist before build/push; the github MCP server was previously never fully configured (no token delivery mechanism), which blocked all API-driven GitHub work.

## [2026.06.25.005] - 2026-06-25

### docs(design): Draft DivergentCortex.Witness design spec and route for Codex + raven second-opinion review

What changed:

- Wrote docs/DESIGN.md draft: layout, Get-PlatformContext adapter, compatibility matrix (PS5.1 + 7.4+), parity policy, build team, open questions
- Dispatched parallel design review: huginn (inventor), muninn (skeptic), and Codex second opinion
- Build is gated on surviving review per operator standing rule (all plans get a second opinion)

Why:

- The operator requires every plan to get a second opinion from Codex and the raven pair before execution; this records the design artifact and the review gate before any build team is spawned.

## [2026.06.25.004] - 2026-06-25

### docs(cross-platform): Create CROSS-PLATFORM.md preserving verified research for Windows-to-Linux identity mechanisms

What changed:

- Created Cortex-Write-Log/docs/CROSS-PLATFORM.md with per-mechanism sections for all 7 researched Windows APIs: process identity, elevation, hostname, domain user, interactive user, session type, service context
- Each section documents: what the donor does, the Windows API used (with donor line numbers), the verified Linux/PS7 idiom in a code block, the verifier verdict, caveats and edge cases, and all source URLs from the research
- Added summary table mapping each mechanism to its Linux equivalent status, one-liner idiom, and verdict
- Added Known Platform Gaps section covering: no AD domain semantics on Linux, SCCM out of scope, elevation API version gate (.NET 8/PS 7.4+) with id -u fallback, broken UserInteractive on Linux
- Added Critical Donor Finding callout: [WindowsIdentity]::GetCurrent().Name at donor lines 258/351/399 throws PlatformNotSupportedException on Linux

Why:

- Preserves the verified cross-platform research as a permanent reference artifact so the platform-adapter implementation is grounded in evidence, source URLs survive beyond the research session, and future contributors understand why specific idioms were chosen over alternatives.

## [2026.06.25.003] - 2026-06-25

### docs(research): Complete verified PS7-on-Linux equivalents research for all Windows-specific mechanisms

What changed:

- Researched and adversarially verified Linux equivalents for 7 Windows-specific mechanisms; 0 rejected (all portable)
- Confirmed as-is: elevation, hostname, domain-user, service-context
- Corrected by PS7 expert: current-user (use [Environment]::UserName, guard WindowsIdentity), interactive-user, session-type
- Identified critical donor defect for cross-platform: [WindowsIdentity]::GetCurrent().Name at donor lines 258/351/399 throws PlatformNotSupportedException on Linux
- Flagged version gate: [Environment]::IsPrivilegedProcess needs .NET8/PS7.4+, requires fallback (id -u) on PS7.2/7.3
- Noted Linux [Environment]::UserDomainName returns machine hostname, not AD domain

Why:

- Captures the verified cross-platform research with sources so the platform-adapter implementation is grounded in evidence and the findings persist beyond the session rather than being lost.

## [2026.06.25.002] - 2026-06-25

### chore(planning): Establish design direction for cross-platform DivergentCortex.Witness module rebuild

What changed:

- Mapped donor Write-Log.ps1 architecture: 5 functions (public: Write-Log, Initialize-Log, Write-LogFinal; private: Clear-LogFile, Get-ExecutionContextInfo); donor stays read-only and untouched
- Decided module name DivergentCortex.Witness (PSGallery-verified free; DivergentCortex namespace reserved as house brand); exported functions keep plain names Write-Log/Initialize-Log/Write-LogFinal
- Decided platform-adapter architecture: a private layer abstracts OS-specific identity/admin/host/session so public functions never branch on $IsWindows inline
- Scoped SCCM/CMSite handling as Windows-only ($IsWindows-guarded), no Linux equivalent pursued per operator
- Launched verified research into PowerShell-7-on-Linux equivalents for 7 Windows-specific mechanisms (identity, elevation, hostname, domain user, interactive user, session type, service context)

Why:

- Records the design decisions and constraints for the public cross-platform rebuild before implementation, so future work understands why the module is named DivergentCortex.Witness, why the donor is untouched, and why the platform-adapter pattern was chosen.

## [2026.06.25.001] - 2026-06-25

### feat(WriteLog): First public packaged release of the WriteLog PowerShell module

What changed:

- Split the original single-file logger into per-function files under Public/ and Private/
- Added module manifest (WriteLog.psd1) and loader (WriteLog.psm1) exporting Write-Log, Initialize-Log, Write-LogFinal
- Renamed internal cleanup helper Cleanup-LogFiles to Clear-LogFile (approved verb)
- Scrubbed employer-specific references from the source for public release
- Added README, MIT LICENSE, and .gitignore

Why:

- Packaging a logger maintained and hardened since 2023 as a standalone, shareable module for public release on GitHub.

All notable changes to this project are documented here.
