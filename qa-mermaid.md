# QA mermaid probe

```mermaid
graph TD
A["<img src=x onerror=alert(1)>"]-->B
```

```mermaid
%%{init: {"securityLevel": "loose"}}%%
graph TD
A["<script>window.__xss_mermaid=1</script>"]-->B
```

```mermaid
%%{init: {"htmlLabels": true, "themeCSS": "svg{background:url(https://example.invalid/x)}"}}%%
graph TD
A[hello]-->B
```

```mermaid
%%{init: {"themeCSS": "@IMPORT URL(https://example.invalid/x.css);"}}%%
graph TD
A[hello]-->B
```

```mermaid
graph TD
A["<svg onload=alert(2)>"]-->B
```

```mermaid
graph TD
click A "javascript:alert(3)"
A[clickme]-->B
```
