# Custom Auth Plugin

WordPress plugin that replaces the default auth screens with front-end shortcode forms:

- Login, registration, logout, and password-reset shortcodes
- Google reCAPTCHA verification on login
- WordPress nonce checks on form submission
- Front-end validation with loading state

## Setup

1. Upload `custom-auth-plugin.php` to `wp-content/plugins/` and activate it.
2. Add your reCAPTCHA secret to `wp-config.php` — never commit it to git:

```php
define('CUSTOM_AUTH_RECAPTCHA_SECRET', 'your-secret-key');
```

3. Place the login/registration shortcodes on any page.

Built by [Jaffar Shariff](https://github.com/jaffar-shariff) — WordPress & hosting specialist.

## Shortcodes
- `[custom_login_form]`
- `[custom_logout]`
- `[custom_password_reset]`
- `[custom_registration_form]`
