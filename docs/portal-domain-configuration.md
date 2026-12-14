# Portal domain configuration

The production portal address is `https://portal.openlendinggroup.com.au`.

## Platform configuration

1. Add `portal.openlendinggroup.com.au` to the Selector project's production domains in Vercel. Configure the DNS record shown by Vercel at the authoritative DNS provider, and wait for valid configuration and HTTPS.
2. Set the Vercel Production environment variable `APP_BASE_URL=https://portal.openlendinggroup.com.au` and redeploy. Use an absolute origin without a path, query or fragment.
3. Set the GitHub Actions secret `APP_BASE_URL` to the same value. The admin email notification workflow uses this secret independently of Vercel.
4. Update company website links to the new portal address.

`APP_BASE_URL` supplies the website metadata base and the origin for links in notification emails. Browser API calls and internal navigation use relative paths; the same-origin request guard compares against the incoming public host rather than a fixed domain. Do not add the production domain to `allowedDevOrigins`, which is for the local development server.

For local development, this variable can be omitted if email notifications are disabled, or set to the actual local origin when testing emails. Do not use the production origin for email links from a local environment unless that is intentional.

## Authentication and existing addresses

This change does not switch Clerk instances or keys. Keep the existing authentication configuration during the domain move and verify login on the new origin. Configure Clerk Production separately before public launch; development and production users are separate.

No old-domain redirect is introduced. Keep the existing Vercel address while validating the new domain. A redirect can be configured separately after authentication and submission have been verified.

Cookies and browser storage belong to each origin. Clients may need to sign in again, and unsubmitted browser drafts do not move automatically. Saved database applications remain available to their existing authenticated owners.

## Verification

- Open the new HTTPS address and verify sign-in and Dashboard access.
- Submit a questionnaire and check the results page.
- Save continued application details and upload, preview and remove a test document.
- Check that admin notification emails link to the new portal domain, including emails delivered by GitHub Actions.

No database migration, Supabase URL change or Brevo sender change is required solely for this domain configuration.
