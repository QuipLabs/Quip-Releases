# Quip Testing & Compatibility

**Current stable release:** Quip 10.00  
**Last updated:** December 22, 2026

This page summarizes recent automated tests, maintainer-reported results, known limitations, and community beta feedback. We update it as new results become available. Passing tests are not a guarantee that Quip will work on every PC, controller, or game configuration.

## Current release ratings

| Rating | Score | What it measures |
| --- | ---: | --- |
| **Stability — automated regression pass rate** | **100%** | 122 of 122 executed tests passed; 0 failures. |
| **Automated test execution coverage** | **99.2%** | 122 of 123 discovered tests executed; 1 Windows-only test skipped in this run. |
| **Controller compatibility — current target-family coverage** | **25%** | 1 of 4 target controller families has native protocol support in v10.00. |
| **Independent beta success rate** | **Not yet available** | No verified independent beta results recorded. |

**Stability:** the score is calculated from the latest completed automated regression run, not real-world crash-free sessions. Quip is functional on the maintainer's tested Windows/XInput configuration. Hardware-specific or game-specific problems may still exist.

**Compatibility:** the score counts the four priority PC controller families equally (Xbox/XInput, DualShock 4, DualSense, Nintendo Switch Pro). It measures the breadth of native support within that defined target list, not the percentage of Rocket League players or controllers that can use Quip. Third-party devices using XInput may also work; individual models remain unverified. It does not measure console availability, anti-cheat approval, or confirmed hardware coverage across all Windows PCs.

Ratings will be recalculated from actual test results and supported target families as Quip develops. No estimated user success rate is published until sufficient real-world data is available.

## Recent automated results

| Test run | Passed | Failed | Skipped | Pass rate |
| --- | ---: | ---: | ---: | ---: |
| v10.00 source regression suite, December 22, 2026 | 122 | 0 | 1 | 100% of executed tests |

The suite discovered 123 tests. The single skipped test requires Windows and a real Tk desktop environment; this regression run was performed on Linux with Python 3.12. The pass rate excludes skipped tests and is not a percentage of users or game sessions that will work without issues.

The v10.00 GitHub Actions Windows installer workflow also completed successfully, as reported by the maintainer after correcting the build's test setup. That workflow includes automated tests, packaged executable verification, installer and uninstaller smoke tests, and a settings-preservation check. This page does not reproduce the full Windows run logs or claim independent certification.

### Areas covered by automated tests

| Area | Scope |
| --- | --- |
| Controller input | D-pad sequences, tap and hold recognition, timeouts |
| Chat sending | Keyboard events, timing modes, cancellation and focus checks |
| Presets and layouts | Adaptive phrase mappings, custom layouts, saving and migration |
| Setup and interface | Setup workflow, navigation, appearance, overlay and preset management |
| Preset sharing | Import/export validation, malformed files and data handling |
| Updates | Version checks, checksums, download validation, errors and recovery |
| Packaging | Installer configuration, bundled assets and executable self-test |

These tests include simulated inputs and mocked components. They do not replace testing with real controllers and real Rocket League installations.

## Recent hands-on observations

| Scenario | Result |
| --- | --- |
| Quip 10.00 interface and preset navigation | Maintainer observed working on their Windows PC |
| Xbox-compatible controller connection | Maintainer observed connected controller in v10.00 |
| In-game overlay in Preview mode | Maintainer observed visible in v10.00 |
| Fresh installation on a second PC | Additional testing planned; not yet confirmed |
| Direct PlayStation controller input | Not supported natively in v10.00 |
| Online play and anti-cheat compatibility | Not independently verified or officially approved |

## Controller compatibility

### Native support target tracker (1 of 4 supported)

| Target controller family | Native protocol support |
| --- | --- |
| Xbox / XInput | Supported |
| PlayStation DualShock 4 | Not yet supported |
| PlayStation DualSense | Not yet supported |
| Nintendo Switch Pro | Not yet supported |

**Target coverage: 25%.** Reaching 100% here would mean all four target families have native support, not that every individual model has been verified.

### Extended compatibility notes

| Controller or input type | Current status |
| --- | --- |
| Xbox / XInput-compatible controllers | Supported input protocol; maintainer-tested configuration works |
| DualShock 4 and DualSense | Native support not available; beta testing interest requested |
| Nintendo Switch Pro and other non-XInput controllers | Not natively supported or verified |
| Third-party controllers with XInput mode | Expected to work when exposed as XInput; individual models not verified |
| Keyboard-only quick-chat input | Not supported as a trigger in v10.00 |
| PlayStation or Xbox consoles | Not supported; Quip is a Windows PC application |

## Known issues and resolved release blockers

| Issue | Status |
| --- | --- |
| v9.00 to v9.50 in-app update crashed for the maintainer | Historical report; manual installer worked. Later v9.90 update reported successful. Root cause not confirmed. |
| v10.00 build used older v9.90 source | Resolved before release; version verification caught the mismatch. |
| v10.00 Windows UI test mock and cleanup failure | Resolved before release; subsequent workflow reported successful. |
| Native PlayStation controller detection | Known limitation; future support planned, no release date promised. |

Report a new issue in the [GitHub issue tracker](https://github.com/QuipLabs/Quip-Releases/issues). For sensitive concerns, follow [SECURITY.md](SECURITY.md).

## Community beta testing

**Status: recruiting.** No verified independent beta tester results have been recorded on this page yet.

We're especially interested in testers using DualShock 4, DualSense, Nintendo Switch Pro, and other third-party controllers on Windows. Future beta reports will distinguish working configurations, reproducible issues, and results awaiting confirmation. We will not publish tester names, handles, or private details without permission.

To volunteer, see [Contact QuipLabs](CONTACT.md) or email [contact.quiplabs@gmail.com](mailto:contact.quiplabs@gmail.com?subject=Quip%20Beta%20Interest) with the subject **Quip Beta Interest**. Include your Windows version, controller model, connection type, and relevant results. Please do not send credentials or private settings files.

### Beta tester recognition and privacy

Beta testers can choose how they are credited in public testing summaries. Testers who opt in to numbered credit will receive a permanent tester number in the order in which they begin beta testing (not merely the order in which they email us).

- **Number only:** for example, `Beta Tester 1`.
- **Number and approved display name:** for example, `Beta Tester 2 (ExamplePlayer)`.
- **No public credit:** testers may also choose not to be listed individually.

The examples above are illustrative and do not represent actual testers. Assigned numbers are retained and not reused. Adding a display name is optional and requires the tester's explicit permission. We do not publish real names, email addresses, account identifiers, or private details without permission. Testers can request changes to their public attribution or removal of their credit by contacting the official QuipLabs email address.

Future reports may reference a tester's chosen attribution alongside their controller model, version tested, and confirmed result, provided they agree to that publication. Public testing summaries will not disclose private correspondence. Participation and credit are voluntary and do not imply employment, endorsement, or guaranteed access to future builds.

## Test status definitions

- **Passed:** the specific test completed successfully.
- **Failed:** the specific test did not meet its expected result.
- **Skipped:** the test was not executed in that environment.
- **Maintainer-tested:** observed by the maintainer on a particular configuration, not independently validated.
- **Unverified:** insufficient evidence to claim compatibility.

Quip is unofficial software. A successful test or a lack of reported bugs does not establish security, compliance with game rules, or approval by Psyonix or Epic Games. See [Safety & security](SECURITY.md) for limitations.
