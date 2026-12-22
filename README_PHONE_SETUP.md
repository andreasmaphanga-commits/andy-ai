# ANDY AI — phone-only starter

This is a starter Android app project. It is not yet connected to an AI service and does not yet save goals or schedule reminders.

## Build the APK using only your Samsung phone

1. Download and extract this ZIP using your phone's Files app.
2. In Chrome, open https://github.com and sign in or create an account.
3. Create a new repository named `ANDY-AI`, choose **Private** if you prefer, and create it.
4. In the repository, use **Add file → Upload files**. Upload the extracted project files and folders, preserving the folder structure, then commit.
5. Open the repository's **Actions** tab. If GitHub asks to enable Actions, enable them.
6. Select **Build ANDY AI APK** and press **Run workflow**. If it is not listed yet, commit the files first and refresh Actions.
7. When the run finishes successfully, open it and scroll to **Artifacts**. Download `ANDY-AI-debug-APK`.
8. Open the downloaded ZIP, extract `app-debug.apk`, tap it, and allow Chrome or Files to install unknown apps if Android asks. Only install APKs built from your own repository.

## Important
- This starter has a basic chat screen, speech recognition input and Android text-to-speech output.
- The reply is currently a placeholder, not a real AI response.
- Do not put an OpenAI API key in the Android app. The next stage is a small secure backend that keeps the key private.
- If GitHub's mobile website hides an upload or Actions option, use Chrome's menu → **Desktop site**.
