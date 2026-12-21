# Yappy video
YAPPY VIDEO — Connection Timeout Fix

1. Replace the old index.html in your HTML to APK Builder with this index.html.
2. Rebuild the APK and install the rebuilt version.
3. Try publishing again.

Changes:
- The status now shows which stage is running: checking sign-in, checking/creating channel, uploading, saving publication.
- Supabase session and channel requests have time limits, so the app should not wait forever.
- Small-file upload and publication save now have time limits and clearer errors.

This does not guarantee success if the Supabase project is unreachable or its database/storage policies are misconfigured; it should reveal which step is failing.
