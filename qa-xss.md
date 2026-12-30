# QA XSS probe

Plain HTML payloads in markdown content:

<img src=x onerror="window.__xss_img=1">

<script>window.__xss_script=1</script>

<svg onload="window.__xss_svg=1"></svg>

[click](javascript:window.__xss_jsurl=1)

Inline code: `<img src=x onerror="window.__xss_code=1">`

```html
<script>window.__xss_fence=1</script>
```
