There are two types of emails:

- **Authentication:** things like signing up, resetting password, magic links, and so forth.
- **Transactional:** anything that is bespoke to Peels. Right now that’s just notifying users when another user has messaged them on platform.

Both of these email types are sent by Resend, designed and rendered in React Email, and available on the repo under `supabase/functions`. 

The plain-text authentication emails you see on the Supabase [templates page](https://supabase.com/dashboard/project/mfnaqdyunuafbwukbbyr/auth/templates) are ignored because of the custom auth web hooks used in those Supabase edge functions, namely `send-email-for-auth-action`.

> [!NOTE]  
> We've temporarily disabled the auth hook (reverted to plain-text emails) until [the timeout issue](https://github.com/dnywh/peels/issues/3) is resolved. It can be reenabled with a click or two via the [Auth Hooks settings](https://supabase.com/dashboard/project/mfnaqdyunuafbwukbbyr/auth/hooks).

The sole transactional email is handled via the `send-email-for-new-chat-message` edge function.

Neither function has been designed for use locally, since they each rely on real user data and user triggers. An .env.example and .env.local for `RESEND_API_KEY` and `SEND_EMAIL_HOOK_SECRET` can be added, though, if that becomes a desired feature. Those env variables need to also be set as secrets on Supabase’s edge functions dashboard, under the Secrets page.

Any changes to edge functions must be deployed like so:

```bash
supabase functions deploy function-name --no-verify-jwt
```

You’ll need Docker running locally to make this work. [Apparently](https://supabase.com/blog/supabase-edge-functions-deploy-dashboard-deno-2-1) that won’t be necessary for much longer.

Don’t edit functions directly on the Supabase dashboard as it has no version control.

## Assets

Email assets, including fonts, are hosted on the `static` bucket.

## Replying to emails

The transactional email type mentioned above (email notifications when another user messages you on Peels) would be a better experience if users could reply to the emails directly, and have that response land in the chat thread. Resend, our email platform, [doesn't yet](https://resend.com/docs/knowledge-base/how-can-i-receive-emails-with-resend) support this.