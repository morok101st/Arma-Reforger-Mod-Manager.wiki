# Initial Setup After First Start

## 1. Log in with the bootstrap admin

After the first start, an initial admin account exists from `.env`.

Relevant variables:

- `ARMM_ADMIN_USERNAME`
- `ARMM_ADMIN_PASSWORD`

## 2. Immediate checks

After the first login, verify:

- the active modset is correct
- theme switching works
- API documentation is reachable
- modset creation works
- mod tracking works

## 3. Immediate security checks

- confirm that no placeholder secrets are used in production
- confirm the admin password is the intended operational password
- create additional users only deliberately

## 4. Enable Discord only if needed

Discord webhooks are not configured in `.env`. They are created in the admin UI.

Useful first test:

- create webhook in the UI
- send test message
- verify modset selection

## 5. Enable OIDC only if needed

OIDC is optional and disabled by default.

If enabled:

- keep the bootstrap admin/local login available as fallback
- register the ARMM callback URL at the provider
- let the first OIDC users sign in
- assign admin roles inside ARMM only after the users exist
