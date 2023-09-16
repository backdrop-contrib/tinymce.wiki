Quick example for a restricted profile:

```json

{
    "_config_name": "tinymce.profiles.restricted",
    "name": "restricted",
    "label": "Restricted",
    "filter_allowed_html": "a,em,strong,cite,blockquote,ul,ol,li,h3,h4,h5,p,span",
    "tiny_options": {
        "valid_elements": "a[!href],em,strong,cite,blockquote,ul,ol,li,h3,h4,h5,#p,-span",
        "menubar": false,
        "toolbar": "bold italic blockquote | styles | bullist numlist | link unlink",
        "plugins": "link lists autoresize",
        "link_target_list": false,
        "link_title": false,
        "style_formats": [
            {
                "title": "Paragraph",
                "format": "p"
            },
            {
                "title": "Heading 3",
                "format": "h3"
            },
            {
                "title": "Heading 4",
                "format": "h4"
            },
            {
                "title": "Heading 5",
                "format": "h5"
            }
        ]
    }
}
```
