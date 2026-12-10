Limon Launcher (unofficial, modified Zalith Launcher 2)

Limon Launcher is an unofficial, community-modified version of
Zalith Launcher 2, adapted for the
LimonSMP community (https://limonsmp.site). It is not affiliated with or endorsed by
MovTery or the Zalith Launcher team. The original launching engine is preserved.

License

• This program is free software under the GNU GPL v3 or later (see LICENSE).
• Original copyright notices (Zalith Launcher 2, Copyright (C) 2025-2026 MovTery and contributors)
are preserved in all source files. Changes are listed in LIMON_CHANGES.md.
• When you distribute a Limon Launcher APK you must also provide the corresponding source code
(this tree) under the same license.
• The LimonSMP logo is supplied by the LimonSMP owner; no ownership is claimed by this patch.
• Zalith's proprietary legal documents (user agreement / privacy policy) are NOT bundled.
If you publish Limon Launcher publicly, add your own terms and privacy policy.

Build (Phase 1 status: NOT yet compiled)

Requirements (from the upstream build setup):

• JDK 21, Android SDK (platform per compileSdk in ZalithLauncher/build.gradle.kts)
• NDK 25.2.9519653 (ndkVersion) and an NDK 27.x for CI-style builds
• Rust with Android targets + cargo-ndk (needed by the native modules, see .github/workflows/build.yml)
• Gradle wrapper 9.5.0 (downloaded automatically by ./gradlew)
• Network access to Google Maven, Maven Central, JitPack and plugins.gradle.org
chmod +x gradlew
./gradlew :ZalithLauncher:assembleDebug -Darch=arm64
# output: ZalithLauncher/build/outputs/apk/debug/LimonLauncher-Debug-2.9.2-*.apk (name pattern from build.gradle.kts)

Secrets you must provide yourself

• OAUTH_CLIENT_ID (env var, .oauth_client_id.txt, or oauth_client_id= in ZalithLauncher/gradle.properties):
required for Microsoft sign-in. Without it Microsoft login cannot work.
• CURSEFORGE_API_KEY (optional): required only for CurseForge browsing/downloads.
• Release signing keys: the repo ships upstream placeholder keystores; replace them for real releases.
