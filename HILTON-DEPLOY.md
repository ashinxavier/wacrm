# Hilton Fitness Sales CRM — deploy notes

This is a fork of [wacrm](https://github.com/ArnasDon/wacrm) branded for the
Hilton Fitness sales team. The upstream README, docs and MIT licence still
apply; this file records only what this fork changes and the shortest path to a
live instance.

## What this fork changes

| Change | File |
| --- | --- |
| App name "Hilton Fitness Sales CRM" in page titles and the sidebar | `src/app/layout.tsx` |
| Sidebar shows the HILTON FITNESS SYSTEMS wordmark | `public/hilton-logo.svg`, `src/components/layout/sidebar.tsx` |
| Brand red `#dd1111` as the default accent (Hilton wordmark red, `#fbb701` as the secondary chart colour) | `src/app/hilton.css`, `src/lib/themes.ts` |
| Brand-red browser-tab icon | `src/app/icon.tsx` |
| Default pipeline "Hilton Sales Pipeline": New Enquiry / Demo · Showroom Visit / Quote Sent / Negotiation / Won | `messages/en.json` |

Notes:

- **Lost is not a stage.** A wacrm deal has a status (`open`, `won`, `lost`) and
  the Lost button sits on the deal itself. Adding a "Lost" column would break
  the pipeline analytics, which treat the last stage as Won.
- The accent is applied by overriding the stock `rose` theme id rather than
  adding a new one, because the theme names live in four message catalogues
  (`messages/en|es|ko|pt.json`) and the settings picker resolves
  `themes.<id>.*` from them. Side effect: Settings → Appearance still labels
  the red theme "Rose" in English.
- Other accents (Violet, Emerald, Cobalt, Amber) are still selectable; red is
  the default for new accounts.
- The wordmark is Hilton Fitness Systems' own logo, taken from
  hiltonfitness.com (the 499x142 PNG from their media library, no SVG exists
  on the site). It is wrapped in an SVG file so it ships as a text asset with
  the image embedded, and sits on a white chip in the sidebar so it stays
  legible in both light and dark mode. The logo red is `#ae1817`, slightly
  deeper than the `#dd1111` accent taken from the site's own UI colours.

## Deploy checklist

Order matters: database first, then the app, then WhatsApp.

### 1. Supabase project

1. Create a project at [supabase.com](https://supabase.com) (the free tier is
   enough to start).
2. Apply every migration in `supabase/migrations/` in filename order. That
   builds the schema, RLS policies, the `chat-media` storage bucket and the
   dashboard views. With the Supabase CLI:

   ```bash
   supabase link --project-ref <project-ref>
   supabase db push
   ```

   Or paste the files into the SQL editor one by one, in order — there are 58
   and later ones depend on earlier ones.
3. From Project Settings → API copy the project URL, the `anon` key and the
   `service_role` key.

### 2. Vercel

1. Import this fork at [vercel.com/new](https://vercel.com/new). Framework
   preset Next.js, no build overrides needed.
2. Add the environment variables from `.env.local.example`. Required:

   | Variable | Where it comes from |
   | --- | --- |
   | `NEXT_PUBLIC_SUPABASE_URL` | Supabase → Project Settings → API |
   | `NEXT_PUBLIC_SUPABASE_ANON_KEY` | same page |
   | `SUPABASE_SERVICE_ROLE_KEY` | same page, server-side only |
   | `ENCRYPTION_KEY` | `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"` |

   `META_APP_SECRET` becomes required once WhatsApp is connected (step 3).
   Set `NEXT_PUBLIC_SITE_URL` to the final domain so invite links are right.

   `ENCRYPTION_KEY` encrypts the stored WhatsApp tokens; losing or changing it
   orphans them, so keep a copy somewhere safe.
3. Deploy. The first visit shows sign-up: create the owner account, then invite
   the team from Settings → Members.

### 3. WhatsApp

Each number needs a Meta WhatsApp Business Account (WABA) with the WhatsApp
product added, a System User token that can manage it, and the number's Phone
Number ID and WABA ID. In the app: Settings → WhatsApp connection, paste them
and save. Saving registers the number and subscribes the WABA to the Meta app.
The webhook callback URL is `https://<your-domain>/api/whatsapp/webhook`.

Two constraints to settle before the team is set up:

- One WhatsApp number per wacrm account. With one number per BDM, each BDM is
  their own account: separate inbox, contacts and pipeline. A single manager
  view across several numbers needs a code change this fork does not have yet.
- A number already in use in the WhatsApp Business app is taken off that phone
  when it is registered here. Meta's "coexistence" onboarding keeps both
  working, but it needs an Embedded Signup flow that wacrm's manual connect
  form does not implement. Plan on fresh numbers, or one shared number.

### 4. Optional services

- **Automation Wait steps and flows**: point a scheduler (Vercel Cron works) at
  `GET /api/automations/cron` and `GET /api/flows/cron` with the `x-cron-secret`
  header set to `AUTOMATION_CRON_SECRET`. Both return 503 until it is set.
- **AI replies**: bring-your-own key, pasted per account in Settings → AI
  Assistant (OpenAI, Anthropic or an OpenAI-compatible endpoint).

## Still open

- Which Gmail owns the Supabase and Vercel projects.
- Whether the sales head gets one view across all BDMs' numbers, or each BDM
  runs their own account.
- A vector or higher-resolution copy of the Hilton wordmark, if marketing has
  one, for future in-app branding work.
