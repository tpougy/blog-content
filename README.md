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

A draft is left out of lists and RSS, but **its page is still built**: once on `main`, anyone with the URL can read it. Remove `draft` to list the post.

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

A post runs in the browser only if it has a `<script>` or uses a `:::name` block. Otherwise it is plain HTML. Replacing an element in `elements.js` does not by itself make a post run.

Tailwind classes work in posts and components.

### Code blocks

Set a title after the language and list the lines to highlight in braces:

````md
```ts title="src/consts.ts" {1,3-4}
````

Line numbers and the copy button are automatic.

### Images

Put images in the post's `assets/` and use a relative path. They are optimized at build time:

```md
![Alt text](./assets/diagram.png)
```

For a light/dark pair, put both files in the **frontend** repository, under `blog/public/` (for example `blog/public/diagrams/flow.light.svg` and `flow.dark.svg`), and reference one by absolute path. The site shows the one that matches the theme:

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

## `:::name` blocks and element replacements

A block is a component you can use in any post without importing it. This `:::nota` block takes three files.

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

`elements.js` also replaces HTML elements in every post. This line renders each blockquote with your component:

```js
export { default as blockquote } from "../components/Quote.svelte";
```

## Plugins

`mdsvex/plugins.js` exports an array of mdsvex 1.x plugins, your own or from npm. remark and rehype plugins do not work. For example, this table of contents, written `::toc[On this page]` in a post, needs `bun add @mdsvex/plugin-toc` first (see Libraries):

```js
import { toc } from "@mdsvex/plugin-toc";

export default [toc()];
```

The file cannot use top-level `await`. Restart the dev server after changing a plugin.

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
nvm use                                        # Node 22.24.0
rm -rf content && ln -s ../blog-content content
bun run dev
```

## Publishing

Write on the `drafts` branch. Bring it up to date with `git merge main` before starting. To publish:

```bash
git switch main
git merge drafts
git push origin main
```

A push to `main` builds and deploys the site. If the build fails, the published version stays up.

To check a pushed branch before merging, run in `blog/`:

```bash
CONTENT_REF=drafts bun run build && bun run preview
```

This replaces `content/` with a clone of that branch; redo the link afterwards.
