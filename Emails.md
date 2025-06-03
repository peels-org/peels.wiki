# Email assets

Email assets, including fonts, are hosted on the `static` bucket.

# Branded mail

Peels is verified as a Branded Mail domain (peels.app) via Apple’s Business Connect program (under Danny’s account). This helps our emails look a bit more professional in folks’ inbox. BIMI and similar programs are currently too expensive. See [this Resend article](https://resend.com/blog/email-changes-for-bimi) for more.

# Email types

There are a few types of emails:

- Core emails
    - Authentication
    - Transactional
- Newsletters

They are each explained in detail below.

All of these email types are sent by Resend, designed and rendered in React Email, and available on the repo under `supabase/functions`. 

These functions have **not** been designed for local use, since they all rely on real user data and user triggers. An .env.example and .env.local for `RESEND_API_KEY` and `SEND_EMAIL_HOOK_SECRET` can be added, though, if that becomes a desired feature. Those env variables need to also be set as secrets on Supabase’s edge functions dashboard, under the Secrets page.

Any changes to edge functions must be deployed like so:

```bash
supabase functions deploy function-name --no-verify-jwt
```

You’ll need Docker running locally to make this work. [Apparently](https://supabase.com/blog/supabase-edge-functions-deploy-dashboard-deno-2-1) that won’t be necessary for much longer. Don’t edit functions directly on the Supabase dashboard as it has no version control.

## Core emails

These are platform-related emails: ones that are to do with the running of Peels. There are two types of core emails:

- **Authentication:** things like signing up, resetting password, magic links, and so forth.
- **Transactional:** things like notifying users when another user has messaged them on platform, or the rare “we’ve updated our privacy policy” type of emails.

### Authentication emails

~~The plain-text authentication emails you see on the Supabase [templates page](https://supabase.com/dashboard/project/mfnaqdyunuafbwukbbyr/auth/templates) are ignored because of the custom auth web hooks used in those Supabase edge functions, namely `send-email-for-auth-action`.~~

> [!NOTE]
> We've temporarily disabled the auth hook (reverted to plain-text emails) until [the timeout issue](https://github.com/dnywh/peels/issues/3) is resolved. It can be reenabled with a click or two via the [Auth Hooks settings](https://supabase.com/dashboard/project/mfnaqdyunuafbwukbbyr/auth/hooks).

### Transactional emails
The sole transactional email is handled via the `send-email-for-new-chat-message` edge function.

#### Bulk emails

Peels supports bulk email sending. This is useful for “we’ve updated our privacy policy” type of emails and newsletters (see below).

```js
const { data: profiles, error: profilesError } = await supabase
      .from("profiles")
      .select("id, first_name")
      .eq("emailed_about_x_feature", false)
      .limit(25);
```

Send these emails by:

1. Uploading the latest email template and function to Supabase via the cli.
2. Navigate to the Edge Functions section of the Supabase dashboard
3. Enter the relevant edge function, for example _send-email-for-new-feature_
4. Tap the _Test_ button, and then tap _Send Request_. 

You'll need to do this several times (depending on `limit` amount) until all `emailed_about_x_feature` matches for `false` are exhausted. Stick within Resend’s rate limits (2 emails per second) and plan limits (100 emails per day, including other transactional emails).

#### Smart replies

The email notification when another user messages you on Peels would be a better experience if the recipient could reply to the emails directly, and have that response land in the chat thread. Resend, our email platform, [doesn't yet](https://resend.com/docs/knowledge-base/how-can-i-receive-emails-with-resend) support this.

### Newsletters

Newsletters are optional, occasional, emails to update folks with how the Peels project is progressing. Peels users can opt-in to these when they [sign up](https://github.com/dnywh/peels/wiki/Sign-Up) and unsubscribe at any time (via their Profile page). We use a dedicated email address for newsletters (`newsletter at domain`) to avoid hurting the sender reputation of core emails.


> [!NOTE]
> We send slightly modified newsletter issues to non-Peels users too, such as council waste officers, local waste educators, and so on. These folks are managed directly via the Resend _Newsletter_ audience.

Newsletters rely on the bulk email sending described under the transactional emails header above, just with a different filter:

```js
const { data: profiles, error: profilesError } = await supabase
      .from("profiles")
      .select("id, first_name")
      .eq("newsletter_subscribed", true)
      .eq("emailed_latest_issue", false)
      .limit(25);
```

We only email folks who have the `newsletter_subscribed` column on their profile row set to `true`. Make sure to edit the function and re-run it for folks on the `external_stakeholders` table.

All recipients **must** have an opt-out method. For recipients on the `profiles` table, this method should be a link to their Profile account settings (which contain the newsletter preference). For recipients on the `external_stakeholders` table, create a dynamic link and handler (e.g. `https://www.peels.app/unsubscribe?email=stakeholder@example.com`) or simply a `mailto:` with the email body set to ‘unsubscribe’.

#### Newsletter archives

Matching components, e.g. `EmailImage` and `NewsletterImage`, with each being more suited to their respective platforms. They would ideally have synced styles.