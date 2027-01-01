# Project instructions

## Scope and priorities

These instructions apply to the entire repository. Stability → Correctness → Performance → Features.

- Prefer small, evidence-based fixes to root causes. Preserve working upstream behavior and avoid unrelated changes.
- Keep the fork easy to update from upstream. Do not introduce redundant workflows, dependencies or checks.
- Keep release minification enabled. Use narrowly scoped R8 rules when reflection requires them.
- Preserve the application ID and signing continuity. Never commit signing keys, credentials or private repository URLs containing credentials.
- Increment `versionCode` for published APK updates; keep upstream version naming unless a local naming change is approved.
- Build with the Gradle wrapper and the configured Android SDK. Test affected behavior in the release build, not only in debug builds. Report tests that could not be run.
- Automated builds should produce APKs; signing and F-Droid publication remain separate on the trusted server. Do not modify the publication setup without approval.
- Use focused pull requests. Do not merge or publish without explicit approval.
