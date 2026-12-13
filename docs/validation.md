# ID3TagEditor: Validation guide

## First checks

Round-trip disposable MP3 fixtures and test cancellation, malformed tags, and sandbox access on each supported destination.

- Discover schemes with `xcodebuild -list -project 'IDTagEditor.xcodeproj'` on macOS, then build/test the actual affected scheme and destination. Treat a generic compile as different from a device test.
- Checked-in schemes: [IDTagEditor no Paywall](../IDTagEditor.xcodeproj/xcshareddata/xcschemes/IDTagEditor%20no%20Paywall.xcscheme), [IDTagEditor](../IDTagEditor.xcodeproj/xcshareddata/xcschemes/IDTagEditor.xcscheme).

## Record results

For app or host changes, record the commit, toolchain, scheme/configuration, OS/device, the path tested and whether it passed. Test a representative permission/denial or offline path when the change crosses that boundary. Consider compact width, resizing, VoiceOver, keyboard and localization as appropriate to the surface. Mark simulator-only, unsigned and synthetic checks separately; do not report real hardware, paid transactions or production services as verified unless tested.
