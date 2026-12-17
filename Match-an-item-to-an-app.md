# Match an item to an app

QuickVault suggests logins for the front app. It matches a login to a macOS app by bundle id.

## Add an app URI

1. Open the login in Bitwarden.
2. Add a URI in this form:

   ```
   macapp://<bundle id>
   ```

An example is `macapp://com.apple.Safari`. The form `iosapp://<bundle id>` works too.

This rule is from QuickVault. Bitwarden does not define it.

## Find the bundle id of an app

```
osascript -e 'id of app "Safari"'
```

## Without a URI

If no URI matches, QuickVault suggests an item with a name that matches the app name.

## Browsers

In a browser, QuickVault reads the address of the active tab. It suggests logins with a matching URI.
Bitwarden URI match rules apply, for example "Never".
