---
parent: File
nav_order: 7
---

# Section `context`

In this section, you can simply define some context variables that you want to
use for templating: in the schema, `types` (incl. links, logs, actions, limits
and the name generator), `roles` and `sets` — everywhere except `request`,
`repo` and `auth` (see the [variable matrix](../j2.md#variables)).
Templating inside the `context` section is not supported however, so the variables will be available 1:1 as they are
defined here.

This is mainly meant for repeating strings like regular expressions or variables
used in custom [`j2_*`](../../plugins.md) plugins.

## Example

{% raw %}
```yaml
context:
  restricted: false
  restricted_pattern: '^[a-z]{1,10}$'

schema:
  type: object
  properties:
    my_string:
      type: string
      pattern: "{{ context.restricted_pattern if context.restricted else omit }}"
```
{% endraw %}
