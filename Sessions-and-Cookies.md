## What Are Cookies in PHP?

Cookies are small pieces of text data saved in the user's browser.

In PHP, cookies are useful for saving small, simple information such as:

* light/dark theme preference
* language preference
* simple user preferences
* temporary shopping cart information
* a session ID

However, cookies are **not secure storage**.

Why? Because cookies live in the browser. The user can inspect, edit, or delete them using browser developer tools. Also, if cookie security is weak, attackers may try to steal or abuse cookies.

Because of this, you should **never store sensitive information directly inside a cookie**.

Do **not** store things like:

* passwords
* credit card information
* private personal information
* admin permissions
* secret tokens without protection
* anything you cannot trust the user to see or change

Cookies should usually contain only small, non-sensitive data.

Important points:

* Cookie values are stored as strings.
* If you store a number like `123`, it comes back as the string `"123"`.
* Cookies can only store a small amount of data, often around 4KB per cookie depending on the browser.
* Cookie data should not be trusted just because it came back to the server.
* Always validate important cookie values on the server.

---

## Session Security Also Depends on Cookie Security

PHP sessions usually depend on a cookie.

When you call:

```php
session_start();
```

PHP creates or resumes a session.

By default, PHP usually sends a cookie called:

```txt
PHPSESSID
```

This cookie contains the **session ID**.

The important point is this:

```txt
The session ID is stored in the browser.
The real session data is stored on the server.
```

For example, the browser may have this cookie:

```txt
PHPSESSID=abc123xyz
```

Then the server uses that ID to find the matching session data on the server.

Example session data on the server:

```php
$_SESSION['user_id'] = 15;
$_SESSION['logged_in'] = true;
```

So the browser does **not** need to store the user ID, password, or private data. It only stores the session ID.

This is why the session cookie must be protected. If someone steals or fixes a user's session ID, they may be able to act as that user.

---

## Normal Cookies vs PHP Session Cookies

A PHP session cookie is still a cookie, but it has a special job.

### Normal Cookie

A normal cookie is created by you with:

```php
setcookie();
```

Example uses:

* save a theme preference
* save a language preference
* remember a simple setting

Example:

```php
setcookie('theme', 'dark', [
    'expires' => time() + 3600,
    'path' => '/',
    'secure' => true,
    'httponly' => true,
    'samesite' => 'Lax',
]);
```

### PHP Session Cookie

A PHP session cookie is created by PHP when you use sessions.

Example:

```php
session_start();
```

PHP then creates or uses a cookie such as:

```txt
PHPSESSID
```

This cookie stores only the session ID.

---

## How to Set and Secure a Normal Cookie

Use `setcookie()` before any HTML output.

Basic structure:

```php
setcookie($name, $value, $options);
```

Example:

```php
<?php
declare(strict_types=1);

$name = 'myFruit';
$value = 'sweet';

$options = [
    'expires' => time() + 3600,
    'path' => '/',
    'secure' => true,
    'httponly' => true,
    'samesite' => 'Lax',
];

setcookie($name, $value, $options);
```

---

## Cookie Options Explained

### `expires`

```php
'expires' => time() + 3600
```

This controls when the cookie expires.

Example:

```php
time() + 3600
```

means:

```txt
current time + 3600 seconds = 1 hour
```

If you want to delete a cookie, set the expiry time in the past:

```php
'expires' => time() - 3600
```

---

### `path`

```php
'path' => '/'
```

This controls which URL paths can receive the cookie.

If you use:

```php
'path' => '/'
```

the cookie is available to the whole website.

If you use:

```php
'path' => '/members'
```

the cookie is available to:

```txt
/members
/members/profile
/members/trainers
```

but not usually to:

```txt
/admin
/blog
```

So `/members` also includes URLs below `/members`.

---

### `secure`

```php
'secure' => true
```

This tells the browser to send the cookie only over HTTPS.

Use this in production:

```php
'secure' => true
```

For local development using plain HTTP, you may need:

```php
'secure' => false
```

Why?

Because if you are using:

```txt
http://localhost:3000
```

that is not HTTPS. If `secure` is set to `true`, the browser may not send the cookie over plain HTTP. This can make your cookie or session look like it is not working.

In production, use HTTPS and set:

```php
'secure' => true
```

---

### `httponly`

```php
'httponly' => true
```

This prevents JavaScript from reading the cookie.

For example, JavaScript should not be able to do this:

```js
document.cookie
```

and read your session cookie.

This helps reduce the damage from some XSS attacks.

Use this for most important cookies:

```php
'httponly' => true
```

Especially use it for session cookies.

---

### `samesite`

```php
'samesite' => 'Lax'
```

`SameSite` controls when the browser sends cookies with cross-site requests.

This helps protect against some CSRF attacks.

CSRF means **Cross-Site Request Forgery**. It is an attack where another website tries to make the user's browser send a request to your website while the user is already logged in.

Important:

```txt
SameSite helps against CSRF, but it does not replace CSRF tokens.
```

For serious forms such as login, logout, delete, update, payment, or admin actions, you should still learn and use CSRF tokens.

---

## SameSite Values

### `SameSite=Strict`

```php
'samesite' => 'Strict'
```

This is the strongest setting.

The browser sends the cookie only for same-site requests.

This gives stronger CSRF protection, but it can sometimes be too strict. For example, if a user clicks a link from another website to your site, the cookie may not be sent.

Good for:

* admin panels
* very sensitive areas
* apps where convenience is less important than security

---

### `SameSite=Lax`

```php
'samesite' => 'Lax'
```

`Lax` does not stand for anything. It means “less strict” or “relaxed.”

This is usually a good default for normal websites.

With `Lax`, cookies are usually sent for normal same-site requests. They may also be sent when the user clicks a normal link to your site from another site.

But they are usually not sent with dangerous cross-site POST requests.

Good for:

* normal login sessions
* blogs
* dashboards
* small PHP apps
* most beginner projects

For current PHP study apps, this is usually the best default:

```php
'samesite' => 'Lax'
```

---

### `SameSite=None`

```php
'samesite' => 'None'
```

This allows the cookie to be sent in cross-site contexts.

But if you use:

```php
'samesite' => 'None'
```

you must also use:

```php
'secure' => true
```

So this combination is required:

```php
'samesite' => 'None',
'secure' => true,
```

Use `None` only when you really need cross-site cookies.

For example:

* embedded third-party widgets
* iframe-based apps
* some external authentication flows
* cross-domain systems

For normal apps, avoid `None`.

---

## Recommended Normal Cookie Example

```php
<?php
declare(strict_types=1);

setcookie('theme', 'dark', [
    'expires' => time() + 3600,
    'path' => '/',
    'secure' => true,
    'httponly' => true,
    'samesite' => 'Lax',
]);
```

For local development over plain HTTP:

```php
<?php
declare(strict_types=1);

setcookie('theme', 'dark', [
    'expires' => time() + 3600,
    'path' => '/',
    'secure' => false,
    'httponly' => true,
    'samesite' => 'Lax',
]);
```

---

## How to Delete a Normal Cookie

Deleting a cookie is different from unsetting a PHP session variable.

To delete a cookie, send the same cookie name again, but set the expiry time in the past.

Example:

```php
<?php
declare(strict_types=1);

setcookie('theme', '', [
    'expires' => time() - 3600,
    'path' => '/',
    'secure' => true,
    'httponly' => true,
    'samesite' => 'Lax',
]);
```

Important:

When deleting a cookie, use the same:

* name
* path
* domain, if you used one

The most important matching values are:

```txt
name + path + domain
```

If the original cookie used:

```php
'path' => '/members'
```

then deleting it with:

```php
'path' => '/'
```

may not delete the `/members` cookie.

It is still a good habit to use the same security options too:

```php
'secure'
'httponly'
'samesite'
```

but the main cookie identity is the cookie name, path, and domain.

---

## Extra Steps to Protect the PHP Session Cookie

Because PHP creates the session cookie automatically, you should set the session cookie settings before:

```php
session_start();
```

Example:

```php
<?php
declare(strict_types=1);

ini_set('session.use_strict_mode', '1');
ini_set('session.use_only_cookies', '1');
ini_set('session.use_trans_sid', '0');

session_set_cookie_params([
    'lifetime' => 0,
    'path' => '/',
    'secure' => false,
    'httponly' => true,
    'samesite' => 'Lax',
]);

session_start();
```

In production with HTTPS:

```php
<?php
declare(strict_types=1);

ini_set('session.use_strict_mode', '1');
ini_set('session.use_only_cookies', '1');
ini_set('session.use_trans_sid', '0');

session_set_cookie_params([
    'lifetime' => 0,
    'path' => '/',
    'secure' => true,
    'httponly' => true,
    'samesite' => 'Lax',
]);

session_start();
```

---

## What These Session Settings Mean

### `session.use_strict_mode`

```php
ini_set('session.use_strict_mode', '1');
```

This tells PHP not to accept uninitialized session IDs.

In simple words:

```txt
Only accept session IDs that PHP/server already created.
```

This helps protect against session fixation attacks.

A session fixation attack is when an attacker tries to force the victim to use a session ID chosen by the attacker.

Important correction:

```txt
session.use_strict_mode tells PHP/server what to do.
It does not tell the browser what to do.
```

---

### `session.use_only_cookies`

```php
ini_set('session.use_only_cookies', '1');
```

This tells PHP to use cookies only for session IDs.

This helps prevent session IDs from being used in URLs like this:

```txt
example.com/profile.php?PHPSESSID=abc123
```

Session IDs in URLs are dangerous because URLs can be saved in:

* browser history
* server logs
* analytics tools
* screenshots
* referrer headers

So this is good:

```php
ini_set('session.use_only_cookies', '1');
```

---

### `session.use_trans_sid`

```php
ini_set('session.use_trans_sid', '0');
```

This disables automatic session ID rewriting in URLs.

For modern apps, keep this off.

---

### `session_set_cookie_params()`

```php
session_set_cookie_params([
    'lifetime' => 0,
    'path' => '/',
    'secure' => true,
    'httponly' => true,
    'samesite' => 'Lax',
]);
```

This sets the cookie options for the PHP session cookie.

Important:

```txt
Use session_set_cookie_params() before session_start().
```

---

## `lifetime => 0`

```php
'lifetime' => 0
```

This means the session cookie is a browser session cookie.

Usually, it is removed when the browser is closed.

This is different from a normal cookie using `expires`.

For `session_set_cookie_params()`, use:

```php
'lifetime' => 0
```

For `setcookie()`, use:

```php
'expires' => time() + 3600
```

So remember:

```txt
session_set_cookie_params() uses lifetime.
setcookie() uses expires.
```

---

## How to Destroy a Session and Delete the Session Cookie on Logout

A good logout should do three things:

1. Empty the `$_SESSION` array.
2. Delete the session cookie from the browser.
3. Destroy the session data on the server.

Example:

```php
<?php
declare(strict_types=1);

function logout(): void
{
    if (session_status() !== PHP_SESSION_ACTIVE) {
        session_start();
    }

    $_SESSION = [];

    if (ini_get('session.use_cookies')) {
        $params = session_get_cookie_params();

        $options = [
            'expires' => time() - 3600,
            'path' => $params['path'],
            'secure' => $params['secure'],
            'httponly' => $params['httponly'],
            'samesite' => $params['samesite'] ?? 'Lax',
        ];

        if ($params['domain'] !== '') {
            $options['domain'] = $params['domain'];
        }

        setcookie(session_name(), '', $options);
    }

    session_destroy();
}
```

Important corrections:

This is wrong:

```php
$params = session.get_cookie_params();
```

This is correct:

```php
$params = session_get_cookie_params();
```

This is wrong inside `setcookie()` options:

```php
'lifetime' => 0
```

For deleting a cookie with `setcookie()`, use:

```php
'expires' => time() - 3600
```

`lifetime` is for `session_set_cookie_params()`, not normal `setcookie()`.

---

## When to Use `session_regenerate_id()`

Use:

```php
session_regenerate_id(true);
```

after an important authentication or permission change.

Good times to use it:

* after successful login
* after privilege level changes
* after becoming admin
* after very sensitive account changes

Do **not** regenerate the session ID on every page load.

This is bad:

```php
if ($_SESSION['logged_in'] === true) {
    session_regenerate_id(true);
}
```

Why is it bad?

Because this would regenerate the session ID every time the logged-in user loads a page. That is unnecessary and can cause problems, especially if the page makes multiple requests.

Better example:

```php
<?php
declare(strict_types=1);

session_start();

// After the username/password were checked successfully:
$loginWasSuccessful = true;

if ($loginWasSuccessful) {
    session_regenerate_id(true);

    $_SESSION['logged_in'] = true;
    $_SESSION['user_id'] = 15;
}
```

---

## Why Use `true` Inside `session_regenerate_id(true)`?

The function is:

```php
session_regenerate_id(bool $delete_old_session = false): bool
```

If you write:

```php
session_regenerate_id(true);
```

PHP creates a new session ID and deletes the old session data.

For simple login systems, this is usually what you want after successful login because it helps reduce session fixation risk.

If you write:

```php
session_regenerate_id();
```

that is the same as:

```php
session_regenerate_id(false);
```

This creates a new session ID but does not immediately delete the old session data.

Simple rule for beginner apps:

```txt
Use session_regenerate_id(true) after successful login.
Do not use it on every request.
```

Advanced note:

In large apps with AJAX or many parallel requests, immediately deleting the old session can sometimes cause race-condition problems. But for simple PHP study apps, using `true` after login is a good practical rule.

---

## Simple Secure Session Starter File

You can create a file like:

```php
<?php
declare(strict_types=1);

ini_set('session.use_strict_mode', '1');
ini_set('session.use_only_cookies', '1');
ini_set('session.use_trans_sid', '0');

$isHttps = !empty($_SERVER['HTTPS']) && $_SERVER['HTTPS'] !== 'off';

session_set_cookie_params([
    'lifetime' => 0,
    'path' => '/',
    'secure' => $isHttps,
    'httponly' => true,
    'samesite' => 'Lax',
]);

session_start();
```

For local development with plain HTTP, `$isHttps` will usually be `false`.

For production with HTTPS, `$isHttps` should be `true`.

---

## Final Beginner Rules

1. Do not store sensitive data in cookies.
2. Treat cookie values as user-controlled input.
3. Use `httponly => true` for important cookies.
4. Use `secure => true` in production with HTTPS.
5. Use `samesite => 'Lax'` as a good default.
6. Use `SameSite=None` only when you really need cross-site cookies, and always combine it with `secure => true`.
7. Set session cookie options before `session_start()`.
8. Use `session.use_strict_mode = 1`.
9. Use `session.use_only_cookies = 1`.
10. Use `session_regenerate_id(true)` after successful login, not on every page load.
11. On logout, clear `$_SESSION`, delete the session cookie, and call `session_destroy()`.
