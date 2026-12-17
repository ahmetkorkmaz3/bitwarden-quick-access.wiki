# Sign-in

## Add an account

1. Click the QuickVault icon in the menu bar.
2. Open Settings, then Accounts.
3. Click "Add Account…".
4. Choose the server.
5. Choose the sign-in method and enter your data.

## Servers

| Server | Notes |
|---|---|
| bitwarden.com | The US cloud. |
| bitwarden.eu | The EU cloud. |
| Self-hosted | Enter the server address. It must start with `https://`. Vaultwarden works too. |

## Sign-in methods

- Master password.
- API key: the `client_id` and the `client_secret` from the Bitwarden web vault.
- SSO: QuickVault opens the sign-in page of your organization in the browser.

## Two-step login

QuickVault supports these methods:

- Authenticator app.
- Email.
- YubiKey.
- Duo, personal and organization.
- WebAuthn (security key).

## More than one account

You can add more than one account. Search covers all unlocked accounts. Each result shows its account.
Each account locks and unlocks alone.

## Unlock

After the first unlock, you can unlock with Touch ID. Turn it on in Settings, then Security.
When all accounts are locked, press ⌘U in the panel to unlock.

## Remove an account

1. Open Settings, then Accounts.
2. Select the account.
3. Click "Remove…".

This removes the account from this Mac. The vault on the server does not change.
