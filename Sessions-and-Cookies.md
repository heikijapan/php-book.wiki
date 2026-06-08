## What are cookies in PHP?
Cookies are small peaces of data in text file format and are saved in browser. Cookie security is also very important for SESSION security. Cookies are not secure and therefore can be altered and accessed by everyone who knows how to use Chrome webmaster tools. And that is the reason why no sensitive information should ever be saved into a cookie. And cookies can save just a small amount of information (4KB of raw text data.

- Cookies are only in the form of STRINGS, no INT.
- Cookies can save only a small amount of information

### SESSION security also depends on cookie security.
This is because when session is stared then session related cookie with ID in it, will be saved from server to your local browser. In case of PHP, that cookie is usually called PHPSSID (its name can be changed). This is called session cookie and is different from normal cookies.

First normal cookies is to idenify the browser and save simple information like light/dark theme or users prefernces and even items in the shopping cart.

As mentioned earlier cookies can be changed and accessed because it is in the browser. That's why 


### How to set a cookie!

```php
setcookie($name, $value, $settings);
```

