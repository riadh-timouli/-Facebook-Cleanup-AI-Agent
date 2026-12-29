# Facebook Cleanup AI Agent — Android MVP 0.1.0

## What this build does
- Native Android starter app (Kotlin).
- Lets the user select a Facebook information ZIP archive using Android's document picker.
- Reads ZIP entries locally and displays filenames that appear related to posts, comments, friends, groups, pages, or activity.
- Shows rough text indicators for some JSON/HTML files.
- Opens Facebook activity/friends/help pages so the user can review and perform actions manually.

## Important limitations
- This is an **initial archive-inspection MVP**, not a complete AI agent.
- It does not log in to Facebook, store credentials, scrape private pages, or delete anything.
- The displayed counts are heuristic indicators, not verified totals. Facebook archive layouts vary by language, date range, and HTML/JSON export format.
- It cannot guarantee discovery of all posts, comments, group activity, page activity, or friends.
- Friend removal and content deletion remain manual in Facebook after the user reviews each item.
- No AI model is connected yet. No remote server or API key is required.

## Build from a phone using GitHub Actions
1. Create a new GitHub repository named `Facebook-Cleanup-AI-Agent`.
2. Upload the **contents** of this ZIP to the repository (keep the folder structure, including `.github/workflows/build-apk.yml`).
3. Commit the files to the `main` branch.
4. Open the repository's **Actions** tab and select **Build Android APK**.
5. Tap **Run workflow** (or wait for the first push build).
6. When the workflow finishes, open its run and download the `Facebook-Cleanup-Agent-debug` artifact.
7. Extract the downloaded artifact ZIP on Android; install `app-debug.apk`. Android may ask you to allow installation from that source.

## Facebook archive
In Facebook, open Settings → Accounts Center → Your information and permissions → Download your information. Choose the relevant profile and include the activity categories you need. Prefer JSON for structured data; HTML can also be selected. Download the archive, then import the ZIP in this app.

## Build configuration
- Android Gradle Plugin 8.7.3
- Gradle 8.9 (provided by GitHub Actions)
- Kotlin 2.0.21
- JDK 17
- minSdk 23 / targetSdk 35

## Next development milestones
1. Implement structured parsers for the current Facebook JSON and HTML archive schemas.
2. Build a per-item review queue with evidence, source file, timestamps, and Facebook URLs where present.
3. Add exportable audit report and explicit user confirmation workflow.
4. Add supported Meta API integrations only where the required permissions and use cases are approved.
5. Add French localization and bundled Tajawal/Firjar fonts with appropriate licenses.
