# OIDC Login

OIDC login is optional. Local username/password login remains available and should be kept as an operational fallback.

## Behavior

- OIDC is disabled unless `OIDC_ENABLED=true`.
- Unknown OIDC users are auto-created as regular `user` accounts.
- Admin permissions are assigned inside ARMM after the user exists.
- ARMM uses `issuer + subject` as the stable OIDC identity.
- Existing local users are not auto-linked by matching email address.
- If the preferred username is already taken, ARMM creates a unique suffixed username.

## Required provider setup

Register an OIDC client at your identity provider.

Use this redirect URI unless `OIDC_REDIRECT_URI` is explicitly configured:

```text
https://<your-domain>/api/auth/oidc/callback
```

No logout callback URL is required for the current ARMM implementation.

The default scopes are:

```text
openid email profile
```

## Required `.env` values

```env
OIDC_ENABLED=true
OIDC_ISSUER_URL=https://identity.example.com/realms/armm
OIDC_CLIENT_ID=armm
OIDC_CLIENT_SECRET=change-me-client-secret
ARMM_PUBLIC_URL=https://armm.example.com
```

Optional overrides:

```env
OIDC_REDIRECT_URI=
OIDC_SCOPES=openid email profile
OIDC_USERNAME_CLAIM=preferred_username
OIDC_EMAIL_CLAIM=email
```

## Match Authentik groups to ARMM groups

Group matching is available in source builds containing the feature. The published 1.1.1 images do not include it.

1. In ARMM, identify a destination group and give it **Read** or **Write** access to the relevant modset.
2. In Authentik, edit the OAuth2/OIDC provider under **Applications → Providers**. In **Advanced protocol settings**, select the built-in **OpenID 'profile'** scope mapping and enable **Include claims in ID token**. Keep `profile` in ARMM's requested scopes.
3. Set `OIDC_GROUP_MAPPING='{"ARMM Dev Freeplay":"Freeplay"}'` in the local ARMM `.env` and recreate the backend. The provider group is on the left and the exact ARMM group name is on the right.
4. Add the user to the Authentik group. After the user's next OIDC sign-in, check for the **OIDC** label under **Administration → Groups** in ARMM.

The built-in `profile` mapping returns a `groups` array. To inspect it, open **Customization → Property Mappings** and turn off **Hide managed mappings**. Manual memberships stay independent, and modset permissions remain managed in ARMM. See the [configuration and troubleshooting guide](https://github.com/morok101st/Arma-Reforger-Mod-Manager/blob/main/docs/oidc-group-mapping.md).

## Return to the requested page

On current `main`, local login preserves the URL. Before OIDC redirect, the frontend stores the local destination in same-tab session storage for up to 15 minutes and restores it once on return when storage is available. Permissions still apply; missing targets show recovery. This does not change the provider callback URI.

## Logout behavior

ARMM logout clears the local signed ARMM session cookie.

It does not perform OIDC single logout in the first implementation. The user may still have an active session at the identity provider and may be signed in again without entering credentials when clicking the OIDC login button.

For Authentik and similar providers, configure only the redirect URI above. Do not configure an ARMM logout callback URL unless a future ARMM version explicitly adds RP-initiated logout.

## Security notes

- Keep local admin login available as fallback.
- Treat `OIDC_CLIENT_SECRET` as a secret.
- Use HTTPS at the reverse proxy.
- Ensure `ARMM_PUBLIC_URL` exactly matches the externally reachable URL.
- ARMM validates ID tokens against the exact issuer returned by OIDC discovery.
- Do not rely on email address as the account identity; ARMM uses OIDC issuer and subject.
