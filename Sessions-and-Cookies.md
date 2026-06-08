## What are cookies in PHP?
Cookies are small peaces of data in text file format and are saved in browser. Cookie security is also very important for SESSION security. Cookies are not secure and therefore can be altered and accessed by everyone who knows how to use Chrome webmaster tools. And that is the reason why no sensitive information should ever be saved into a cookie. And cookies can save just a small amount of information (4KB of raw text data.

- Cookies are only in the form of STRINGS, no INT.

### How to set a cookie!

```php
setcookie($name, $value, $settings);
```

Cookies can save only a small amount of information