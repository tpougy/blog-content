# tpougy blog — Content

Posts and projects for [blog.tpou.gy](https://blog.tpou.gy). Posts are [mdsvex](https://mdsvex.com) files (`.svx`): Markdown and Svelte 5 in the same file. The frontend lives in [`tpougy/blog`](https://github.com/tpougy/blog).

> Posts and components are code that runs during the build. Give write access to this repository only to people you trust.

## Layout

```
package.json        optional: npm libraries and plugins
mdsvex/             optional
  plugins.js        mdsvex plugins
  elements.js       element replacements and :::name blocks
components/         shared components
posts/{en,pt}/NN-slug/
  article.svx
  Chart.svelte      used by this post only
  assets/
projects/{en,pt}/name/
  index.md          plain Markdown
scripts/new-post
```

Post folder names take lowercase letters, digits and hyphens only.

## New post

```bash
./scripts/new-post "My Article Title"
```

Creates the EN and PT folders with the next number, an `article.svx`, an empty `assets/` and `draft: true`. Requires [`uv`](https://docs.astral.sh/uv/) 0.9 or newer.

A draft on `main` is not published: it has no page, share image, sitemap entry or search entry. You still see its page with `bun run dev`, `CONTENT_REF=drafts bun run build` or a local `CONTENT_SOURCE`, though lists and RSS leave it out there too. An error in a draft stops the build like any other. A draft is not confidential: this repository is public, and its images, folder name and styles still reach the site. Remove `draft` to publish.

## Writing

Frontmatter: `title`, `description`, `date`, `lang` (`en` or `pt`) and optionally `draft`.

Posts use mdsvex syntax, which differs from common Markdown (projects stay common Markdown):

| To get | Write |
| --- | --- |
| Bold | `*bold*` |
| Italic | `_italic_` |
| A literal brace | `\{` and `\}` |
| A bare link | `<https://example.com>` |
| A literal `word:name[...]` | `word\:name[...]` |

Without the backslash, `word:name[...]` is read as a `:name` block and stops the build.

Svelte works anywhere in the post. Block tags (`{#if}`, `{:else}`, `{/if}`, `{#each}`...) go on their own lines, and an unclosed block stops the build:

```svelte
<script lang="ts">
  let rate = $state(5);
</script>

<input type="range" min="1" max="10" bind:value={rate} />

The rate is *{rate}%*.

{#if rate > 7}

That is _very_ expensive.

{/if}
```

A post runs in the browser only if it has a `<script>` or uses a block (`:::name`, `::name` or `:name[...]`). Otherwise it is plain HTML. A `<script module>` or an element replaced in `elements.js` does not by itself make a post run. So an inline handler such as `<button onclick={...}>` does nothing in a post without a `<script>`: add an empty one, `<script></script>`.

`<svelte:head>` is not supported, in a post or in a component it uses: the build fails.

Tailwind classes work in posts and components.

### Code blocks

Set a title after the language and list the lines to highlight in braces:

````md
```ts title="src/consts.ts" {1,3-4}
````

Every block has a top bar with the title, or the language when there is no title (empty with neither), and the copy button. Line numbers are automatic and hidden on phones. Colours come from the site theme, so `diff` blocks have no red or green.

### Images

Put images in the post's `assets/` and use a relative path. They are optimized at build time:

```md
![Alt text](./assets/diagram.png)
```

For a light/dark pair, put both files in the **frontend** repository, in its `public/` folder (`blog/public/` in the local workspace), for example `public/diagrams/flow.light.svg` and `flow.dark.svg`, and reference one by absolute path. The site shows the one that matches the theme:

```md
![Alt text](/diagrams/flow.light.svg)
```

## Components

Shared components go in `components/`; a component used by one post sits beside its `article.svx`. A component used by both languages belongs in `components/`.

```svelte
<script lang="ts">
  import Counter from "$components/Counter.svelte";
  import Chart from "./Chart.svelte";
</script>
```

Every component must render at build time. Code that needs the browser (`window`, canvas) goes in `$effect` or `onMount`.

## Style

Components should look like the rest of the site in both themes. The colour variables, `.box` and `.press` are a contract with the frontend: use them instead of your own colour values, and no `dark:` variants are needed.

| Variable | Tailwind name | Use |
| --- | --- | --- |
| `--bg` | `bg` | page background |
| `--box` | `box` | box background |
| `--ink` | `ink` | text |
| `--strong` | `strong` | headings and borders |
| `--soft` | `soft` | secondary text |
| `--accent` | `accent` | fills, shadows, underlines |
| `--link` | `link` | purple text |

- Text on `--accent` is always black, and `--accent` is never a text colour.
- Opacity modifiers such as `bg-accent/20` produce nothing. Use `color-mix()` in CSS.
- `.box` is a box with a 2px border and a hard purple shadow. Add `.press` to a button or link to make it sink and fill on hover or tap; `.press` uses the element's `::after`, so leave that one free.
- No rounded corners. Draw icons and arrows as SVG.
- The post's text styles (paragraph spacing, links, tables) also reach inside components.

For example, `components/Counter.svelte`:

```svelte
<script lang="ts">
  let count = $state(0);
</script>

<div class="box my-8 flex items-center gap-4 p-4">
  <button type="button" class="box press px-3 py-1 font-bold text-strong" onclick={() => count++}>
    Add one
  </button>
  <output class="bg-accent px-2 font-bold text-black">{count}</output>
</div>
```

## `:::name` blocks and element replacements

A block is a component you can use in any post without importing it. This `:::nota` block takes three files. The dev server does not pick up new or changed files in `mdsvex/` reliably: restart it after creating or changing anything there.

`components/Nota.svelte`:

```svelte
<script lang="ts">
  let { children, label } = $props();
  let open = $state(true);
</script>

<aside class="my-4 border-2 p-4">
  <button onclick={() => (open = !open)}>
    {#if label}{@render label()}{:else}Note{/if}
  </button>
  {#if open}{@render children?.()}{/if}
</aside>
```

`mdsvex/directives.js`, where each export becomes a `:::name` block:

```js
export { default as nota } from "../components/Nota.svelte";
```

`mdsvex/elements.js`:

```js
export * as directives from "./directives.js";
```

Then, in a post (the text in brackets arrives as `label`):

```md
:::nota[Heads up]
The body takes *Markdown*.
:::
```

`elements.js` also replaces HTML elements in every post. Add this line to the same file to render each blockquote with your own `components/Quote.svelte`, which must render `{@render children?.()}`:

```js
export { default as blockquote } from "../components/Quote.svelte";
```

## Plugins

`mdsvex/plugins.js` exports an array of mdsvex 1.x plugins, your own or from npm. remark and rehype plugins do not work. For example, this table of contents, written `::toc[On this page]` in a post, needs `bun add @mdsvex/plugin-toc` first (see Libraries):

```js
import { toc } from "@mdsvex/plugin-toc";

export default [toc()];
```

The file cannot use top-level `await`. As with everything in `mdsvex/`, restart the dev server after changing it.

## Libraries

The first time, create `package.json` in this folder:

```json
{ "private": true, "type": "module" }
```

Then:

```bash
bun add some-library
git add package.json bun.lock
```

Keep packages in `dependencies`, not `devDependencies`, and always commit `bun.lock`: the build fails without it. `svelte` comes from the frontend.

On a fresh clone, run `bun install` here before previewing. Restart the dev server after adding a Svelte library.

## Preview

With this repository cloned next to the frontend, run in `blog/`:

```bash
nvm install                                    # Node 22.24.0; first time only
nvm use
bun install                                    # first time and after frontend updates
rm -rf content && ln -s ../blog-content content
bun run dev
```

## Publishing

Write on the `drafts` branch. Before starting, bring it up to date:

```bash
git switch main && git pull
git switch drafts && git pull
git merge main
```

To publish, commit and push the drafts first, then merge:

```bash
git switch drafts
git add -A
git commit -m "post: my article"
git push origin drafts
git switch main && git pull
git merge drafts
git push origin main
```

A push to `main` builds and deploys the site. If the build fails, the published version stays up.

To check a pushed branch before merging, run in `blog/`:

```bash
CONTENT_REF=drafts bun run build && bun run preview
```

This replaces `content/` with a clone of that branch; redo the link afterwards.
