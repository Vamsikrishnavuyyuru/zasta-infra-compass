# Send job applications only to hr@zastagroup.com

## What changes
- Job applications sent from the Careers page will go only to **hr@zastagroup.com**.
- **hrexecutive@zastagroup.com** will stop getting them.

## What stays the same
- The form, its fields, checks, CV attachment, sender address, reply-to, email layout and success message all stay exactly as they are.
- No other page, form or feature changes.

## Technical details
- In `supabase/functions/submit-cv/index.ts` (line 132), change the recipient list to `['hr@zastagroup.com']`. This is the only place that address is used.
- Redeploy the `submit-cv` function so the change goes live.
