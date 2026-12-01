PINGO — PRIVATE CHAT APP

What's included in this update
- Dark, static claymorphism-inspired UI with stronger contrast and soft raised surfaces.
- Responsive layout refinements for phones and desktop.
- GIF messages no longer show the Edit option. They can still be deleted.
- Normal text messages retain Edit and Delete.
- Incoming-message notification sound, with an on/off setting.
- Automatic name-change notices still cannot be edited or deleted.
- Existing Supabase project and tables are retained; this update does not reset or migrate your database.

Mobile sticker note
Pingo's message composer is a normal web text input. Gboard stickers are not guaranteed to be inserted into browser text inputs: Android keyboards can send stickers directly to compatible native apps, but ordinary web pages do not receive that native sticker payload consistently. Emoji and text-based keyboard content work. For reliable image stickers, Pingo would need an image-upload/share feature backed by Supabase Storage; that is separate from the current keyboard input.

Notification sound
Browsers block audio until the user has interacted with the page. Open Pingo and tap once, then incoming messages can play the sound. Use Settings to turn the sound on or off. Browser/device notification permissions and background-tab restrictions may still affect alerts; this is an in-app sound, not a guaranteed operating-system push notification.

DEPLOY WITH VERCEL (STATIC SITE)
1. Unzip this folder.
2. Create a GitHub repository (or open the repository you already use for Pingo).
3. Upload the contents of the Pingo-chat folder to the repository. Make sure index.html is at the repository root.
4. Open https://vercel.com/dashboard and choose Add New → Project.
5. Import the Pingo GitHub repository.
6. In project settings, choose Framework Preset: Other. Leave Build Command empty. Set Output Directory to `.` (the repository root). Do not add a build command.
7. Click Deploy and wait for the deployment URL.
8. Open the URL on desktop and mobile. Test login, friend requests, messages, GIFs, sound, and name changes.

IF PINGO IS ALREADY DEPLOYED ON VERCEL
1. Replace the old app's index.html with this updated index.html in the same GitHub repository.
2. Commit and push the change. Vercel should automatically create a new deployment.
3. Open the latest deployment URL and test it.

IMPORTANT
- Keep using the same Supabase project. Do not delete or recreate the Supabase project or its tables.
- This update does not require running the database setup SQL again.
- The Supabase publishable key and GIPHY browser API key are client-side values in this static app. They are visible to visitors; configure appropriate usage restrictions/quotas where available and review Supabase Row Level Security policies.
- Test with two accounts before sharing the app with others.
