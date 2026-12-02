# EasyWebhook 📨

An Android app for sending Discord webhook messages. Kotlin + Jetpack Compose, with a dark theme styled like Discord.

## 25 features

**Messages**
1. Send plain text messages with a 2000-character counter
2. Markdown toolbar: bold, italic, underline, strike, spoiler, code, code block, quote, header, link
3. Insert Discord timestamps (`<t:…:R>`) with one tap
4. Username override
5. Avatar URL override
6. Text-to-speech messages
7. Silent messages (no push notifications)
8. Hide link previews (suppress embeds)
9. Mention protection: blocks @everyone and role pings unless you turn them on

**Embeds**
10. Rich embeds: title, title link, description
11. Color picker with 12 presets plus custom hex
12. Embed author: name, link, icon
13. Embed fields (up to 25, inline or full width)
14. Large image and thumbnail
15. Footer text, footer icon and automatic timestamp
16. Up to 10 embeds per message (add, duplicate, reorder, delete)

**More ways to post**
17. File and image attachments (up to 10)
18. Thread replies / comments (`thread_id`)
19. Forum posts (`thread_name`)
20. Polls (up to 10 answers, duration, multi-select)

**Management**
21. Saved webhook manager with a webhook checker (shows name, channel and server IDs)
22. Webhook editor: change the webhook's name and avatar on Discord
23. Message history with search, load/resend, **edit** and **delete** on Discord, plus load any message by ID to edit it
24. Templates, plus a JSON import/export editor (works with Discohook payloads)
25. Scheduled sending: sends later even if the app is closed (WorkManager)

**Extras:** Discord-style live preview, automatic retry when rate-limited (429), and checks against Discord's limits before sending.

## Build the APK with GitHub Actions

1. Create a new repository on GitHub and upload **everything in this folder**, including the hidden `.github` folder.
2. Open the **Actions** tab. The workflow **Build EasyWebhook APK** runs on every push to `main`/`master`. You can also start it by hand with **Run workflow**.
3. When it finishes (about 3–5 minutes), open the run and download **EasyWebhook-APK** under *Artifacts*. Unzip it and install `EasyWebhook.apk` on your phone (you'll need to allow installing unknown apps).

**Optional: publish a Release.** Push a tag such as `v1.0.0` and the APK is attached to a GitHub Release automatically:
```
git tag v1.0.0
git push origin v1.0.0
```

> The APK is signed with a debug key that's generated on each build. Before you install a newer build, uninstall the old one. If you want updates to install over each other, add your own keystore to `app/build.gradle.kts` (as a signing config) and keep it in GitHub Secrets.

## Project layout
```
.github/workflows/build.yml   CI: builds and uploads the APK
app/src/main/java/com/easywebhook/app/
  MainActivity.kt    theme, navigation, dialogs
  ComposeScreen.kt   message, embed, poll and attachment editor
  Preview.kt         Discord-style live preview
  OtherScreens.kt    Webhooks, History, Tools screens
  MainViewModel.kt   app logic
  DiscordApi.kt      Discord webhook API (OkHttp)
  Models.kt          message/embed models and JSON
  Storage.kt         local storage
  ScheduleWorker.kt  scheduled sending
```

Requirements: Android 8.0+ (API 26).
