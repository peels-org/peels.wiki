# Fields

People who sign up to Peels must fill in these required fields:

- First name (or nickname) 
- Password
- Email address

These fields are optional:

- Subscribe to the Peels newsletter _(unchecked by default)_

And these fields are required, so are just checked on the client-side by the user's browser:

- Accept the Peels terms of use and privacy policy _(unchecked by default)_

We make no distinction between compost donors and hosts at this stage. We consider someone a host simply if they have 1+ listings.

# Database

The above fields are sent via a server action (`signUpAction`) to Supabase, using the `supabase.auth.signUp` method. Because the `auth.users` table is read-only, and is limited in what information it can hold, we need to store basic user data elsewhere, too.

That's where the `public.profiles` table comes in. We save the user's first name and newsletter preference here, plus any additional info like which site [referred](https://github.com/dnywh/peels/wiki/Attribution) them. A row for this user containing all this information is created on the `profiles` table immediately after sign up, via the `on_auth_user_created` trigger, which in turn fires the `handle_new_user` function.
