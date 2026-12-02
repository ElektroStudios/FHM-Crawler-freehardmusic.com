# Test architecture and verification

## Actual suite
- `Source/FHM Crawler.Tests` uses MSTest 4.5.2 (net48, SDK style), not xUnit. `TestAssemblyAttributes.vb` sets DoNotParallelize for process-wide synchronization context and static TabControl extension state. Maintain existing test framework and conventions; explicit types, English docs and deterministic fixtures. Keep InternalsVisibleTo and source registration intact.
- `FHM/`: CrawlerQueryTests, CrawlerParsingTests, CrawlerFetchTests, CrawlerTests, ModelTests. `Infrastructure/`: FakeWebServer (in-memory delegate router, **not an actual listening HTTP server**), FhmSamples, CrawlEventRecorder, RecordingSynchronizationContext. Test query matching, exact page count, request order, empty page events, malformed responses, propagation of unexpected errors, original exception in sync wrappers, cancellation/retry, overridable invocators, read-only copies and disposal. Unexpected fake request must fail test, not contact live site.
- `Application/`: AlbumCsvFormatTests, CookieAwareWebClientTests, DataSourcesTests. `DevCase/`: ComparerTests, ListViewColumnSorterTests, ListViewExtensionsTests, NameValueCollectionExtensionsTests, TabControlExtensionsTests. `UI/`: ControlsTests, ThemingTests (pure color/geometry/state as well as native control construction). Existing sorter has STATestMethod; use appropriate STA tests for controls and clipboard, keep actual desktop checks separate from portable logic. Restore culture, synchronization context, static subscriptions, settings and other process-wide changes in Finally. No real website login via Main.Shown, actual cookies, live third-party URLs or writes to user registry/settings; use isolated synthetic fixtures and settings. Do not open Main unmodified in automatic tests if it would navigate live.
- Cover regressions with deterministic pending tasks, controlled completions, timeouts and cleanup; avoid fixed sleeps. Ensure asynchronous operations drained before disposal. Test invalid arguments and actual behavior, not private implementation detail alone. Current tests on cancellation release pending page manually, so they do not demonstrate interruption of network I/O. Test Windows-native behavior explicitly, not merely mocked calls. Do not weaken assertions, change platform gates or hide failed/inconclusive tests for green results.
- Historical reported counts 160, 182, 263, 273, 278 refer to successive refactors/patches. The transcript mentions Mono/.NET and virtual display, not a current native Windows run; counts are not guarantees. Current source contains 202 conventional TestMethod attributes and one STATestMethod; parameterized execution count must be measured, not inferred. Encoding.Default depends on platform and code page; do not assert identical mojibake behavior on all systems without controlled input.

## Windows verification (from repository root, PowerShell 5.1)
- Use real VS MSBuild with .NET Framework 4.8 targeting pack and matching NuGet/.NET SDK tools. Detect available tools, don't install or change dependencies without permission. Inspect current CI and project properties before selecting flags; normal AppVeyor builds without preserialized-resource override, Sonar explicitly uses false. Do not invent a project property or change to SDK-style to make a Linux workaround compile.
- Example full test procedure; execute only when permitted, Windows tools available, tests safe for host, and no static-only constraint. Check exit code immediately. Do not execute live crawler; existing test suite should use offline fixtures. On non-Windows, static checks or separately authorized scratch portable tests cannot establish actual net48/WinForms/COM/Win32 behavior.

```powershell
$solution = 'Source\FHM Crawler.sln'
$testProject = 'Source\FHM Crawler.Tests\FHM Crawler.Tests.vbproj'
$msbuild = Get-Command MSBuild.exe -ErrorAction SilentlyContinue
if ($null -eq $msbuild) { throw 'Run this from a Visual Studio Developer PowerShell with MSBuild available.' }
& nuget.exe restore $solution
if ($LASTEXITCODE -ne 0) { throw 'NuGet restore failed.' }
& $msbuild.Source $solution /p:Configuration=Release /maxcpucount
if ($LASTEXITCODE -ne 0) { throw 'MSBuild failed.' }
$results = Join-Path ([IO.Path]::GetTempPath()) ('fhm-tests-' + [Guid]::NewGuid().ToString('N'))
[void][IO.Directory]::CreateDirectory($results)
& dotnet test $testProject -c Release --no-build --results-directory $results --logger 'trx;LogFileName=FhmTests.trx'
$testExitCode = $LASTEXITCODE
$trxPath = Join-Path $results 'FhmTests.trx'
if (-not (Test-Path -LiteralPath $trxPath -PathType Leaf)) { throw "TRX missing; exit code $testExitCode." }
[xml]$trx = Get-Content -LiteralPath $trxPath -Raw
$counters = $trx.TestRun.ResultSummary.Counters
if ($null -eq $counters) { throw 'TRX counters missing.' }
Write-Host ("Total={0}; Executed={1}; Passed={2}; Failed={3}; Inconclusive={4}; NotExecuted={5}; Exit={6}" -f $counters.total,$counters.executed,$counters.passed,$counters.failed,$counters.inconclusive,$counters.notExecuted,$testExitCode)
if ($testExitCode -ne 0 -or [int]$counters.executed -le 0 -or [int]$counters.failed -gt 0) { throw 'Tests failed or no tests executed.' }
if ([int]$counters.passed -ne [int]$counters.total) { Write-Warning 'Not all tests passed; inspect individual outcomes and report skips/inconclusive separately.' }
```

- Use `--no-build` only after successful matching configuration build. Verify no hidden failures, aborted/timeouts or stale TRX; inspect individual outcomes. For Sonar-equivalent check add `/p:GenerateResourceUsePreserializedResources=false` to MSBuild, do not set it globally unless asked. No blanket NuGet cache clearing needed locally. Report exact commands, targets, actual totals, skipped/failed/inconclusive, reasons, and manual Windows visual checks still needed.
