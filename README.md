# apa folder template

A starting point for an `apa` folder: plain JSON that tells a dashboard what your product's own
events, props and values mean. The format is section 6.3 of
[Open Plugin Analytics](https://github.com/sournd/open-plugin-analytics/blob/main/SPEC.md), and
the files are checked against
[`schema/apa.schema.json`](https://github.com/sournd/open-plugin-analytics/blob/main/schema/apa.schema.json).

The folder only describes. Events it leaves out are still accepted and shown under their own
names, so you can start small and add to it.

## Use it

1. Press **Use this template** on GitHub to make your own copy, and keep it **public**. It can be
   your product's own repository (copy the `apa` folder into its root) or a repository that holds
   nothing but this folder.
2. Edit `apa/apa.json`:
   - `products`: one entry per product slug, exactly as your client sends it in `product`.
   - `events`: one entry per event name you send, with a `label` and a `description`. List the
     props each event carries under its `props`; `{}` takes the shared entry.
   - `props`: one entry per prop key, shared by every event that carries it. `values` gives a
     label to each value as it is sent (`"true"` and `"false"` for booleans). `summary` says how
     to sum up a number: `breakdown`, `sum`, `average` or `range`; `unit` is a short label such as
     `seconds` or `ms`.
   - `groups`: sections to sort events into. An event's `group` must be one of them.
   - `channels`: a label for each `channel` slug your builds send.
   - `icon` and `images` on a product: a square icon (PNG, JPEG or WebP, at least 128 by 128
     pixels, 256 KB at most) and up to six screenshots (2 MB each at most) with `alt` text. They
     show beside the project's name and on its public page. The ones here are placeholders:
     replace them or remove the lines.
   - `developer`: your team's name, about text, website, logo, accent colour and links. Point
     your team (not a project) at the repository to show them on your team's public profile. A
     folder can hold only `developer` if that is all you want it for.
3. Point your analytics project at the repository. On
   [audiopluginanalytics.com](https://audiopluginanalytics.com), open the project's **Settings**,
   paste the repository address under **Event descriptions** and press **Save and read**. Add
   `/tree/<branch>` to the address to read a branch other than the default one. Any problem is
   listed there by file and field; until the folder passes, the last good copy stays in use. For
   the developer details, do the same on your team's page under **Team details from an apa
   folder**.

## Labels for reserved events

You can label the values you chose for the standard's own events: the parameter IDs of
`control_changed` (the `control` prop above), the panels of `panel_opened` (`panel`), the labels of
`link_opened` (`link`), the reasons of `error_shown` (`reason`) and the keys of `config_snapshot`.
You cannot change what a reserved event means.

## Bigger folders

A manifest can list up to 20 part files in the same folder, each adding `groups`, `events`,
`props` or `channels`:

```json
"parts": ["controls.json"]
```

Each file is at most 256 KB. A key defined in two files is an error. The folder holds JSON and
pictures, never code (no SVG), and every string in it is shown as plain text. Screenshots show
your product, never someone's own project or files.

## Keep it public, keep it yours

Everything here is public. List only values you shipped: parameter IDs, factory preset names, your
own error reasons. Never anything a person typed, named or loaded.

## Licence

[Apache License 2.0](LICENSE), with a [NOTICE](NOTICE).
