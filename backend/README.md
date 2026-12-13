# VIDOZA backend setup (Supabase)

This repository now includes a starter PostgreSQL schema for authentication-linked profiles, posts, likes, comments, follows, and media storage policies.

## Create the free backend
1. Create a project at https://supabase.com (choose a region close to your first users).
2. In Project Settings -> API, copy the Project URL and the **anon/public** key.
3. Open SQL Editor, paste and run `backend/supabase/schema.sql`.
4. In Storage, create a bucket named `vidoza-media` and set it to Public. The SQL file contains authenticated per-user folder policies.
5. Enable an email/password sign-in provider under Authentication -> Providers.

## Safety
- Only the anon/public key may be used in a client app. Never add the service_role key to GitHub, JavaScript, or the APK.
- Configure email confirmation, rate limits, abuse reporting, content moderation, deletion/export workflows, and privacy/terms before public launch.
- Public media URLs are public. Do not upload private or sensitive material to this bucket.

## Current integration status
The SQL schema is a backend foundation, not a connected production backend. The Android WebView app still needs its Supabase client integration, project URL/public key configuration, auth screens, upload flow, and end-to-end tests. No backend project has been created and no credentials have been supplied, so no live service is connected yet.
