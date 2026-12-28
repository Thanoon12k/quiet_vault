# Quiet Vault release assessment (2026-12-29)

## Completed in the review branch
- A no-login, clearly labeled sample vault uses separate in-memory authentication, storage, backend and fake fixture; it does not sync to Supabase.
- The sign-in and vault screens explicitly explain that Supabase manages the wrapping key and can decrypt the vault. Do not market this architecture as end-to-end or zero-knowledge encryption.
- Android FLAG_SECURE protects the vault from ordinary screenshots and screen recordings. Review graphics must be generated from the synthetic fixture; never capture real vault entries.

## Public release remains blocked

The real application stores account-bound secret values encrypted via AES-GCM. However, Google-managed login uses a wrapping secret accessible to the Supabase server. The same shared `clinic_queue` Supabase project also serves other applications. Deleting its Auth user or cascading foreign keys without isolation can delete or disrupt unrelated apps. Current managed-key mappings cascade on auth deletion but reference vault.secrets without ownership cascade; deleting only the mapping may leave the actual key.

Do not use a production vault for testing. Do not create an account-deletion claim or submit a store Data safety form as if deletion is operational.

Recommended path before submitting:
1. Provision a dedicated Quiet Vault Supabase project (or independently verify an app-scoped identity model and deletion coverage without touching unrelated accounts). Check all access-control policies and migration against a disposable environment.
2. Preserve existing Chrome and Android data. Existing entries' authenticated encryption binds the UUID, so simply copying rows to users with different UUIDs cannot decrypt them. Use an explicit authenticated export/import or a mapping and re-encryption procedure tested with synthetic accounts; do not silently migrate. Keep legacy read access until owners verify migrated copies.
3. Implement authenticated, explicit deletion of the app account and all its cloud vault rows and wrapping secrets, revoke sessions, and delete local encrypted cache after confirmed deletion. Test cross-account deletion denial, token expiry, parallel stale writes, deletion across Chrome/Android, and orphan-key removal. Retain only any narrowly justified records under an accurately disclosed policy and define backup retention.
4. Provide account deletion initiation inside Android and via a public URL. A manual process is acceptable only if the operator has a verified completion process with identity checks, documented retention, and a monitored support address. Do not ask for passwords or API keys in deletion requests.
5. Publish accurate privacy policy in policy-only public repo after validating the real backend, including shared data categories, Google OAuth, managed-key encryption, no ads/analytics if verified, deletion/retention, and contact. Link it from Android.
6. Run CI and a genuine Android release test on a disposable account, including Google OAuth and Chrome interoperability. Only then generate signed AAB through My99apps and submit correct declarations.
