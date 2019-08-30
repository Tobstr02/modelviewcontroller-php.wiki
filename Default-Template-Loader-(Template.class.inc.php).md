# Template.class.inc.php
***

The default template loader has the following methods:
- set_placeholder(_..._);
- getHtml(_..._);

## Methods

### set_placeholder(...)
To replace a placeholder with a meaningful text, there is the function set_placeholder.

The following values must be specified:
```
$Template->set_placeholder( string $a_key, string $a_value );
```

This replaces the variable `$a_key` with the variable `$a_value` in the template.
If the key is not found, nothing will be replaced.
If there are several keys with the same name in the template, they will all be replaced with the variable `$a_value`.

### getHtml()
The function `getHtml()` is used to get the template as a finished string.

All not replace placeholders are removed so that no sensitive data gets to the public world. :O

No values must be specified:
`$Template->getHtml();`

