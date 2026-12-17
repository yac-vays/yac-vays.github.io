---
parent: File
nav_order: 4
has_children: true
---

# Section `types`

The `types` section is the heart of a YAC specification: it is a **list** of
entity types, and each type turns one kind of YAML file in your data
repository into a full REST API (and, through [VAYS](../../../../vays/index.md), a web UI)
for listing, creating, editing and deleting those files.

A *type* bundles everything YAC needs to manage that kind of file:

- how entities are **named** (`name_pattern`, `name_generated`,
  `name_generator`, ...),
- for whom the type **exists** (`enabled`) and which **operations** are
  available (`create`, `edit`, `delete`),
- what is shown in the **UI** (`title`, `description`, `options`,
  `links`, `favorites`),
- optional **limits**, **logs** and **actions**.

The data **schema** itself (the fields of each entity) is *not* defined here —
it lives in the top-level [`schema`](../schema.md) section, which applies to the
whole instance.

{: .note}
Only manage *similar* types in one YAC instance. All types share the same
[`schema`](../schema.md), [`roles`](../roles.md), [`repo`](../repo.md) and
[`auth`](../auth.md). If your file kinds are structurally very different, run a
second YAC instance instead of forcing them into one.

Like everywhere in the specs, string values are
[j2-strings](../../j2.md) rendered per request (`name_generator` and the
`limits` expressions are bare expressions without {% raw %}`{{ }}`{% endraw %}; link URLs and
the `details` of logs and actions are rendered later, with their own
variables), so most fields can depend
on the caller, the request and the existing data. Which variables are
available in which field is listed in the
[templating variable matrix](../../j2.md#variables).

## Field overview

| Field | Type | Default | Description |
|:------|:-----|:--------|:------------|
| [`name`](#name-and-title) | string | *mandatory* | Identifier of the type, used in URLs (`/entity/{type}`). |
| [`title`](#name-and-title) | string | *mandatory* | Human-readable name shown in the UI. |
| [`description`](#description) | string | `''` | Markdown description shown in the UI. |
| [`name_pattern`](#entity-names) | regex | `^[a-zA-Z0-9_\-\.]{1,200}$` | Allowed entity names. |
| [`name_example`](#entity-names) | string | `''` | Example name shown as a placeholder in the UI. |
| [`name_generated`](#generated-names) | enum | `never` | Whether the server generates the name (`never` / `optional` / `enforced`). |
| [`name_generator`](#generated-names) | j2 expression | `uuid()` | Expression that produces the name when generated. |
| [`enabled`](#hiding-a-type) | bool | `true` | Whether the type exists for the caller. |
| [`create`](#enabling-operations) | bool | `true` | Allow creating entities of this type. |
| [`edit`](#enabling-operations) | bool | `true` | Allow editing entities of this type. |
| [`delete`](#enabling-operations) | bool | `true` | Allow deleting entities of this type. |
| [`options`](#options) | list | `[]` | Extra values shown per entity in the list view. |
| [`links`](#links) | list | `[]` | External links (e.g. to a repository or dashboard) shown per entity in the list view. |
| [`favorites`](#favorites) | list | `[]` | Prominent operation/action buttons (and their order) in the UI. |
| [`limits`](limits.md) | list | `[]` | Caps on the number or summed quota of entities. |
| [`logs`](logs.md) | list | `[]` | Log/status information (entries, documents, how-tos) shown per entity. |
| [`actions`](actions.md) | list | `[]` | Custom operations that call out to HTTP or run a program. |

{: .note}
The more involved fields — [`limits`](limits.md), [`logs`](logs.md) and
[`actions`](actions.md) — each have their own page (see the child pages of
this section).

A minimal type only needs `name` and `title` (plus its path template in
[`repo.details`](../repo.md)):

```yaml
types:
  - name: host
    title: Hosts
  - name: network
    title: Networks
```

## Name and title

`name` is the stable identifier of the type. It must match
`^[a-zA-Z0-9_\-\.]{1,200}$` (else it is not reachable in the API) and appears
in every endpoint of the type (`/entity/{type}`, `/entity/{type}/{name}`, ...). `title` is the
human-readable label shown in the UI.

## Description

`description` is a Markdown string shown in the UI to explain the type to
users. It is purely informational.

```yaml
description: |
  A **host** is a single physical or virtual machine.
  See the [handbook](https://example.com/hosts) for details.
```

## Entity names

`name_pattern` is a regular expression every entity name of this type must
match **as a whole** (also if the pattern is not anchored with `^...$`). Keep
it as strict as your storage allows — names usually become file names in the
repository. Independent of `name_pattern`, every name must also match the
global pattern `^[a-zA-Z0-9_\-\.]{1,200}$`; a `name_pattern` that would accept
`/`, `../` or a newline is rejected as a specs error.

`name_example` is shown as a placeholder/example in the UI to hint at the
expected format. It has no effect on validation.

```yaml
name_pattern: '^[a-z][a-z0-9-]{2,30}$'
name_example: web-server-01
```

### Generated names

By default (`name_generated: never`) the client must supply a valid name on
create. You can instead let YAC generate the name:

| `name_generated` | Behaviour on create |
|:-----------------|:--------------------|
| `never`          | The request **must** contain a valid name. |
| `optional`       | The request **may** contain a name; if it is `null`, one is generated. |
| `enforced`       | The request **must not** contain a name; it is always generated. |

When a name is generated, it is produced by the `name_generator`
(a bare [Jinja2](../../j2.md) expression, **without** {% raw %}`{{ }}`{% endraw %})
and must still match `name_pattern` (and be unique).
The default generator is `uuid()`. Inside the generator you additionally have
access to `old.list` (the existing names of the type), `old.name` (the source
of a copy or link, else unset), `new.data` (the data being created) and `type`
— see the [variable matrix](../../j2.md#variables).

{% raw %}
```yaml
# Derive a slug from a data field:
name_generated: enforced
name_generator: "new.data.title | lower | regex_replace(' ', '-')"
```

```yaml
# Or count up to the next free number, capped at 50 entities:
name_generated: enforced
name_generator: "'host-' ~ re_next_int('^host-(\\d+)$', limit=50)"
```
{% endraw %}

{: .note}
For a *maximum number of entities* that also works with client-supplied names
and data-based quotas, prefer the dedicated [`limits`](limits.md) field over
the `limit` argument of `re_next_int` (which only applies while generating a
name).

## Hiding a type

`enabled` is rendered per request like the rest of the type, so it can
depend on the caller (see the [variable matrix](../../j2.md#variables); there
is no entity yet). For a caller for whom it is `false`, the type does not
exist: it is left out of `GET /entity` (so VAYS and the MCP gateway don't
show it) and every request on it is answered with `404`, exactly like for an
undefined type — regardless of the [`roles`](../roles.md).

{% raw %}
```yaml
types:
  - name: internal-host
    title: Internal Hosts
    # Only for the admins (roles alone would still show the type to
    # everyone, with an empty list).
    enabled: "{{ 'Admins' in user.token.groups|default([]) }}"
```
{% endraw %}

## Enabling operations

`create`, `edit` and `delete` are coarse on/off switches for the
corresponding operations of the **whole type**. Turning one off removes the
operation for everyone, regardless of permissions.

{: .note}
A **rename** (an [edit submitted with a new name](../../perms.md)) creates a
new entity name and deletes the old one, so besides `edit` it also requires
both `create` **and** `delete` to be enabled. Copying and linking count as
create operations and are switched off by `create: false` as well.

{: .important}
These switches are *not* a substitute for access control. Even when an
operation is enabled, the caller still needs the matching permission from the
[`roles`](../roles.md) section (see [Permissions](../../perms.md)). Use the switches
to disable an operation entirely (e.g. a read-only, externally-maintained
type), and use roles to decide *who* may perform the enabled ones.

```yaml
# A read-only type: entities are listed and read, never written through YAC.
create: false
edit: false
delete: false
```

Like `enabled`, the switches are rendered per caller. VAYS shows the *+*
button (and copy / link) only where `create` is `true`, so a `create` that
mirrors the `add` [`roles`](../roles.md) hides it from callers who can never
create an entity. Keep it a superset of those roles: where it is `false`, the
roles no longer matter.

{% raw %}
```yaml
types:
  - name: host
    title: Hosts
    create: "{{ 'Admins' in user.token.groups|default([]) }}"
```
{% endraw %}

## options

`options` are extra values attached to every entity when **listing** them
(`GET /entity/{type}`), so the UI can show meaningful columns without fetching
each entity in full. Each option reads one value from the entity's data:

| Field | Description |
|:------|:------------|
| `name` | *mandatory*; the top-level data key to read, or a [data-loc](limits.md#field-path) like `'#/spec/users'` for a value further down. |
| `title` | *mandatory*; column title in the UI. |
| `default` | Value to show when the entity has not set this key. |
| `aliases` | Map of raw value → Markdown label, to prettify displayed values. |
| `alias_patterns` | List of aliases for all values matching a regular expression, see [below](#alias-patterns). |

```yaml
options:
  - name: os
    title: Operating System
    default: unknown
    aliases:
      deb12: Debian 12
      u2404: Ubuntu 24.04
  - name: '#/owner/team'   # nested value, quote it (`#` starts a YAML comment)
    title: Team
```

A plain `name` is never split, so `owner.team` reads a top-level key literally
named `owner.team`. Values that are lists are shown comma-separated.

### Alias patterns

`alias_patterns` give many values one alias, e.g. one logo for every Ubuntu
release, so a new release needs no change of the specs. The UI uses the exact
entry in `aliases` if there is one, else the **first** pattern in the list whose
`match` matches the value:

| Field | Description |
|:------|:------------|
| `match` | *mandatory*; regular expression the **whole** value must match (it is anchored implicitly, `ubuntu-.*` does not match `xubuntu-24.04`). |
| `alias` | *mandatory*; Markdown label shown instead of the value, like in `aliases`. |
| `tooltip` | Plain text shown when hovering the alias (and read by screen readers): `{0}` is the value, `{1}`, `{2}`, ... the capture groups of `match` (empty if a group did not match). Default `{0}`; empty for no tooltip. |

```yaml
options:
  - name: os
    title: Operating System
    default: unknown
    aliases:
      unknown: '<svg ...><title>Unknown</title>...</svg>'
    alias_patterns:
      - match: 'ubuntu-(\d+\.\d+)'
        alias: '<svg ...>...</svg>'          # Ubuntu logo
        tooltip: 'Ubuntu {1}'
      - match: 'ubuntu-.*'                   # ubuntu-lts, ubuntu-latest, ...
        alias: '<svg ...>...</svg>'          # tooltip: the value itself
      - match: 'windows-srv(\d{4})'          # before the more general one below
        alias: '<svg ...>...</svg>'
        tooltip: 'Windows Server {1}'
      - match: 'windows-(\d+)'
        alias: '<svg ...>...</svg>'
        tooltip: 'Windows {1}'
```

The tooltip is always plain text, so values (which come from the entity data)
never end up in the Markdown. An SVG alias should therefore leave out its own
`<title>` (it would cover the tooltip). The column search matches the value,
the alias and the tooltip alike.

The patterns are evaluated by the **browser**, so they must work in Python and
JavaScript alike. YAC rejects (on parsing the specs) invalid patterns,
references to capture groups `match` does not have, and constructs only Python
knows: named groups (`(?P<name>...)`, use numbered ones), inline flags
(`(?i)`), `\A` / `\Z` (anchored anyway), comments `(?#...)`, atomic groups,
possessive quantifiers and a `]` right after `[`. Mind that the specs are
rendered with Jinja2, so {% raw %}`{{`, `{%` and `{#`{% endraw %} cannot be used literally in a
pattern.

{: .warning }
A value is matched against the patterns once per distinct value and only up to
256 characters. Still avoid nested quantifiers like `(a+)+`: the values come
from the entity data, and such a pattern can take very long for a crafted
value.

## links

`links` are external resources of an entity (e.g. its code repository, a
dashboard or a deployment tool). VAYS shows them as icon buttons in their own
**Links** column of the list view (between *Status* and *Actions*), opening in
a new tab. Each link:

| Field | Description |
|:------|:------------|
| `name` | *mandatory*; identifier of the link. |
| `title` | *mandatory*; shown as tooltip of the button. |
| `icon` | An SVG image used as button icon (like action icons, VAYS draws only its shape, in the muted text colour of the current mode). Defaults to an "open in new" symbol. |
| `url` | *mandatory*; [j2-string](../../j2.md) rendered **per entity**, with access to `name`, `old.name`, `old.data` and the caller's `user.perms` on the entity (see the [variable matrix](../../j2.md#variables)). |

Rendering `url` to an empty string or `omit` hides the link for that entity
(VAYS then shows a faded placeholder, so the icons stay aligned). The same
happens if rendering fails (e.g. because of missing data; YAC logs a warning)
or the result is no `http(s)://` URL. So, unlike `options`, a link never
breaks the list.

`url` is the only field rendered per entity; `name`, `title` and `icon` are
rendered once per request like the rest of the type.

{% raw %}
```yaml
links:
  - name: repo
    title: GitLab Repository
    icon: '<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24">...</svg>'
    url: "https://gitlab.example.com/k8s/{{ old.data.spec.customer }}/{{ old.data.spec.app }}"
  - name: dashboard
    title: Grafana Dashboard
    # only for entities with monitoring enabled
    url: "{{ ('https://grafana.example.com/d/ns?var-namespace=' ~ name) if old.data.spec.monitoring|default(false) else omit }}"
  - name: argocd
    title: ArgoCD
    # only for admins of the entity
    url: "{{ ('https://argocd.example.com/applications/' ~ name) if 'adm' in user.perms else omit }}"
```
{% endraw %}

{: .note}
Links are rendered for every listed entity, so keep the expressions simple
(plain data lookups).

{: .warning}
The rendered URLs are sent to every user who can see the entity, so never put
secrets (e.g. from `env`) into a link.

## favorites

`favorites` controls which operations and actions get prominent buttons in the
UI, and in which order. Each entry is either a **standard operation** or a
**custom action** (`action: true`):

- Standard operations: `create_copy`, `create_link`, `edit`, `delete`.
  (`create_new` cannot be a favorite — it is a type-level, not entity-level,
  operation.)
- Custom actions: any `name` defined in this type's [`actions`](#actions).

```yaml
favorites:
  - name: edit            # standard operation
  - name: delete          # standard operation
  - name: reinstall       # a custom action defined below
    action: true
```

## limits

`limits` caps **how many** entities of this type may exist within a group, or
**how much** of a summed quota a group may use — for example "at most 5 VMs
per owner" or "at most 100 GB of disk per owner". Because limits have several
interacting expressions and their own performance and enforcement semantics,
they are documented on a dedicated page:

See the dedicated page: [Field `limits`](limits.md)

```yaml
limits:
  - title: VMs per owner
    scope: "old.data.owner == new.data.owner"
    max: "5"
```

## logs

`logs` surface log or status information for an entity (e.g. an install log,
a health check, a reported document or a how-to) in the UI, read from a
pluggable backend (`elastic`, `file`, `http` or `template`) and shown by one of
the VAYS [log renderers](../../../../vays/log_renderers/index.md).

See the dedicated page: [Field `logs`](logs.md)

## actions

`actions` are custom operations beyond plain CRUD: they call out to an HTTP
endpoint or run a program, either on demand or **hooked** to run
automatically around create/edit/delete.

See the dedicated page: [Field `actions`](actions.md)

## Full example

A complete `animal` type exercising most fields:

{% raw %}
```yaml
types:
  - name: animal
    title: Animals
    description: A single animal tracked by the **zoo** system.
    name_pattern: '^[a-z][a-z0-9-]{1,30}$'
    name_example: lion-simba

    create: true
    edit: true
    delete: true

    limits:
      - title: Animals per keeper
        scope: "old.data.keeper == new.data.keeper"
        max: "10"

    options:
      - name: color
        title: Color
        default: grey
        aliases:
          grey: Grey
          brown: Brown
          red: Red

    links:
      - name: wiki
        title: Wiki
        url: "https://wiki.example.com/animals/{{ name }}"

    favorites:
      - name: flush
        action: true
      - name: delete

    logs:
      - name: camera-trap
        title: Camera Trap
        renderer: progress
        plugin: elastic
        details:
          url: "https://user:{{ env.elastic_pass }}@elastic.example.com:9200/camera-trap"
          query: 'any where animal.name == "{{ name }}"'
          # `log` here is the elastic hit's `_source` dict.
          message: "![image]({{ log.animal.foto_url }})"
          progress: "{{ log.animal.count * 100 / log.animal.total }}"
      - name: camera-status
        title: Camera Status
        renderer: problem
        plugin: file
        details:
          path: "/logs/camera/{{ name }}.log"
          # `line_format` is a regex; capture groups become the `log` tuple.
          line_format: '^\[([^\]]+)\] (.*)$'
          time: "{{ log[0] }}"
          message: "{{ log[1] }}"
          problem: "{{ log[1] is regex_match('.*failed.*') }}"

    actions:
      - name: flush
        title: Flush Fotos
        description: Flush all photos from the [Gallery]({{ env.photo_gallery_url }})
        dangerous: true
        perms: [act, adm]
        force: false
        hooks:
          - arbitrary
          - delete:after
        plugin: http
        details:
          method: POST
          url: "https://photos.example.com/api/{{ name }}/?secret={{ env.photo_secret }}"
          body: '{"action": "flush", "animal": "{{ name }}"}'
          headers:
            Content-Type: application/json
          error: [409]
      - name: hello
        title: Say Hello
        hooks:
          - create:before
        plugin: exec
        details:
          command: ["/usr/bin/logger", "-t", "zoo", "Hello {{ user.full_name }}"]
```
{% endraw %}
