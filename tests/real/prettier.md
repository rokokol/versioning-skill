Excerpt of CHANGELOG.md from prettier/prettier at 8a71c996df67a1d16d0471c5c0c94f70fb55fdc6, cut by tests/real/fetch.sh

# 3.10.2

- …

#### JavaScript: Fix missing semicolon after `prettier-ignore`d class property ([#20557](https://github.com/prettier/prettier/pull/20557) by [@kovsu](https://github.com/kovsu))

- …
```jsx
- …
```

#### Miscellaneous: Do not infer `.eslintrc` as YAML ([#20596](https://github.com/prettier/prettier/pull/20596) by [@aloneangel45](https://github.com/aloneangel45))

```console
- …
# Prettier 3.10
- …
```

#### Flow: Support definite assignment assertions in Flow ([#20657](https://github.com/prettier/prettier/pull/20657) by [@noschiff](https://github.com/noschiff))

- …
```flow
- …
```

# 3.10.1

- …

#### GraphQL: Fix empty selection set with comments ([#20504](https://github.com/prettier/prettier/pull/20504) by [@fisker](https://github.com/fisker))

- …
```gql
# Input
- …
# Prettier 3.10.0
- …
# Prettier 3.10.1
- …
```

# 3.10.0

- …

- …

# 3.9.10

- …

#### Markdown: Update `micromark-extension-gfm-table` to fix the table parse issue on performance ([#20266](https://github.com/prettier/prettier/pull/20266) by [@fisker](https://github.com/fisker))

- …

# 3.9.9

- …

#### Markdown: Fix text with `$` been incorrectly parsed as math syntax ([#20140](https://github.com/prettier/prettier/pull/20140) by [@fisker](https://github.com/fisker))

- …
```md
- …
```

# 3.9.8

- …

#### Markdown: Don't let Liquid objects interrupt paragraphs ([#20087](https://github.com/prettier/prettier/pull/20087) by [@seiyab](https://github.com/seiyab))

- …
```markdown
- …
```

# 3.9.7

- …

#### Markdown: Prevent indentation drift in list-item code blocks ([#19647](https://github.com/prettier/prettier/pull/19647), [#19990](https://github.com/prettier/prettier/pull/19990) by [@Austin1serb](https://github.com/Austin1serb), [@giaBaoJS](https://github.com/giaBaoJS))

- …
```markdown
- …
```

#### JavaScript: Fix embedded template literal idempotency ([#19725](https://github.com/prettier/prettier/pull/19725) by [@fisker](https://github.com/fisker))

- …
```jsx
- …
```

#### Markdown: Preserve Liquid blocks after Markdown tables ([#19730](https://github.com/prettier/prettier/pull/19730) by [@wanxiankai](https://github.com/wanxiankai), [@seiyab](https://github.com/seiyab))

- …
```markdown
- …
```

#### Markdown: Preserve single tildes in Markdown ([#19739](https://github.com/prettier/prettier/pull/19739) by [@lazerg](https://github.com/lazerg))

- …

- …
```markdown
- …
```

#### Markdown: Fix Markdown blockquote containing `>` characters ([#19802](https://github.com/prettier/prettier/pull/19802) by [@seiyab](https://github.com/seiyab))

- …
```md
- …
```

#### Markdown: Strip blockquote markers from a setext heading's continuation lines ([#19878](https://github.com/prettier/prettier/pull/19878) by [@Kjubikstronk](https://github.com/Kjubikstronk))

- …

- …
```md
- …
```

#### Markdown: Fix HTML block indentation drift in markdown list items ([#19987](https://github.com/prettier/prettier/pull/19987) by [@lazerg](https://github.com/lazerg))

- …
```markdown
- …
```

#### Angular: Support `@boundary` error boundaries ([#20014](https://github.com/prettier/prettier/pull/20014) by [@Yahiro025](https://github.com/Yahiro025))

- …
```html
- …
```

# 3.9.6

- …

#### TypeScript: Preserve quotes for methods named `new` ([#19621](https://github.com/prettier/prettier/pull/19621) by [@kovsu](https://github.com/kovsu))

- …
```tsx
- …
```

#### TypeScript: Support `import defer` ([#19624](https://github.com/prettier/prettier/pull/19624), [#19675](https://github.com/prettier/prettier/pull/19675) by [@fisker](https://github.com/fisker))

- …
```tsx
- …
```

#### JavaScript: Added a new official plugin `@prettier/plugin-yuku` ([#19628](https://github.com/prettier/prettier/pull/19628), [#19629](https://github.com/prettier/prettier/pull/19629) by [@fisker](https://github.com/fisker))

- …

- …

- …

- …

- …

- …

- …

- …

- …

- …

# 3.9.5

- …

#### Markdown: Cap ordered list mark at 999,999,999 ([#19351](https://github.com/prettier/prettier/pull/19351) by [@tats-u](https://github.com/tats-u))

- …

- …

- …
```markdown
- …
```

#### Markdown: Avoid corrupting empty link with title ([#19487](https://github.com/prettier/prettier/pull/19487) by [@andersk](https://github.com/andersk))

- …

- …
```md
- …
```

#### Less: Remove extra spaces after `[` in map lookups ([#19503](https://github.com/prettier/prettier/pull/19503) by [@kovsu](https://github.com/kovsu))

- …
```less
- …
```

#### CSS: Prevent addition space in `type()` with `+` ([#19516](https://github.com/prettier/prettier/pull/19516) by [@bigandy](https://github.com/bigandy))

- …

- …
```css
- …
```

#### Less: Remove spaces between merge markers and colons ([#19517](https://github.com/prettier/prettier/pull/19517) by [@kovsu](https://github.com/kovsu))

- …
```less
- …
```

#### Markdown: Preserve wiki links with aliases ([#19527](https://github.com/prettier/prettier/pull/19527) by [@kovsu](https://github.com/kovsu))

- …
```markdown
- …
```

#### TypeScript: Fix comments being dropped on shorthand `type` import/export specifiers ([#19565](https://github.com/prettier/prettier/pull/19565) by [@kirkwaiblinger](https://github.com/kirkwaiblinger))

- …
```tsx
- …
```

#### Miscellaneous: Preserving comments' `placement` property ([#19567](https://github.com/prettier/prettier/pull/19567) by [@Janther](https://github.com/Janther))

- …

#### Flow: Stop enforcing empty module declaration to break ([#19568](https://github.com/prettier/prettier/pull/19568) by [@fisker](https://github.com/fisker))

- …
```flow
- …
```

#### Angular: Support expression for exhaustive typechecking ([#19571](https://github.com/prettier/prettier/pull/19571) by [@fisker](https://github.com/fisker))

- …
```html
- …
```

#### TypeScript: Ignore comments inside mapped type when checking type parameter comments ([#19572](https://github.com/prettier/prettier/pull/19572) by [@fisker](https://github.com/fisker))

- …
```tsx
- …
```

#### Less: Fix adjacent block comments being corrupted ([#19574](https://github.com/prettier/prettier/pull/19574) by [@kovsu](https://github.com/kovsu))

- …
```less
- …
```

#### JavaScript: Handle dangling comments in `SwitchStatement` ([#19581](https://github.com/prettier/prettier/pull/19581) by [@fisker](https://github.com/fisker))

- …
```jsx
- …
```

#### TypeScript: Remove space in comment-only object type ([#19583](https://github.com/prettier/prettier/pull/19583) by [@fisker](https://github.com/fisker))

- …
```tsx
- …
```

# 3.9.4

- …

#### Angular: Format `@content(name)` -> `@content (name)` to align with other block syntax ([#19499](https://github.com/prettier/prettier/pull/19499) by [@fisker](https://github.com/fisker))

- …
```html
- …
```

# 3.9.3

- …

#### Markdown: Fix unexpected removal of characters in liquid syntax ([#19489](https://github.com/prettier/prettier/pull/19489) by [@seiyab](https://github.com/seiyab))

- …
```md
- …
```

#### TypeScript: Allow decorators to be used with declare on class fields ([#19492](https://github.com/prettier/prettier/pull/19492) by [@evoactivity](https://github.com/evoactivity))

- …

- …
```ts
- …
```

# 3.9.1

- …

#### CLI: Fix ignored file has been cached incorrectly ([#19483](https://github.com/prettier/prettier/pull/19483) by [@kovsu](https://github.com/kovsu))

- …

# 3.9.0

- …

- …

# 3.8.5

- …

#### Flow: Support `readonly` as a variance annotation ([#19022](https://github.com/prettier/prettier/pull/19022) by [@marcoww6](https://github.com/marcoww6))

- …

- …
```jsx
- …
```

# 3.8.4

- …

#### Markdown: Fix blank lines between list items and nested sub-lists being removed in Markdown/MDX ([#17746](https://github.com/prettier/prettier/pull/17746) by [@byplayer](https://github.com/byplayer))

- …

- …
```markdown
- …
```

# 3.8.3

- …

#### SCSS: Prevent trailing comma in `if()` function ([#18471](https://github.com/prettier/prettier/pull/18471) by [@kovsu](https://github.com/kovsu))

- …
```scss
- …
```

# 3.8.2

- …

#### Angular: Support Angular v21.2 ([#18722](https://github.com/prettier/prettier/pull/18722), [#19034](https://github.com/prettier/prettier/pull/19034) by [@fisker](https://github.com/fisker))

- …

- …
```html
- …
```

- …

- …
```html
- …
```

# 3.8.1

- …

#### Include available `printers` in plugin type declarations ([#18706](https://github.com/prettier/prettier/pull/18706) by [@porada](https://github.com/porada))

- …
```ts
- …
```

# 3.8.0

- …

- …

# 3.7.4

- …

#### LWC: Avoid quote around interpolations ([#18383](https://github.com/prettier/prettier/pull/18383) by [@kovsu](https://github.com/kovsu))

- …
```html
- …
```

#### TypeScript: Fix comment inside union type gets duplicated ([#18393](https://github.com/prettier/prettier/pull/18393) by [@fisker](https://github.com/fisker))

- …
```tsx
- …
```

#### TypeScript: Fix unstable comment print in union type comments ([#18395](https://github.com/prettier/prettier/pull/18395) by [@fisker](https://github.com/fisker))

- …
```tsx
- …
```

# 3.7.3

- …

#### API: Fix `prettier.getFileInfo()` change that breaks VSCode extension ([#18375](https://github.com/prettier/prettier/pull/18375) by [@fisker](https://github.com/fisker))

- …

# 3.7.2

- …

#### JavaScript: Fix string print when switching quotes ([#18351](https://github.com/prettier/prettier/pull/18351) by [@fisker](https://github.com/fisker))

- …
```jsx
- …
```

#### JavaScript: Preserve quote for embedded HTML attribute values ([#18352](https://github.com/prettier/prettier/pull/18352) by [@kovsu](https://github.com/kovsu))

- …
```tsx
- …
```

#### TypeScript: Fix comment in empty type literal ([#18364](https://github.com/prettier/prettier/pull/18364) by [@fisker](https://github.com/fisker))

- …
```tsx
- …
```

# 3.7.1

- …

#### API: Fix performance regression in doc printer ([#18342](https://github.com/prettier/prettier/pull/18342) by [@fisker](https://github.com/fisker))

- …

# 3.7.0

- …

- …

# 3.6.2

- …

#### Markdown: Add missing blank line around code block ([#17675](https://github.com/prettier/prettier/pull/17675) by [@fisker](https://github.com/fisker))

- …
````md
- …
````

# 3.6.1

- …

#### TypeScript: Allow const without initializer ([#17650](https://github.com/prettier/prettier/pull/17650), [#17654](https://github.com/prettier/prettier/pull/17654) by [@fisker](https://github.com/fisker))

- …
```jsx
- …
```

#### Miscellaneous: Avoid closing files multiple times ([#17665](https://github.com/prettier/prettier/pull/17665) by [@43081j](https://github.com/43081j))

- …

- …

# 3.6.0

- …

- …

# 3.5.3

- …

#### Flow: Fix missing parentheses in `ConditionalTypeAnnotation` ([#17196](https://github.com/prettier/prettier/pull/17196) by [@fisker](https://github.com/fisker))

- …
```jsx
- …
```

# 3.5.2

- …

#### Remove `module-sync` condition ([#17156](https://github.com/prettier/prettier/pull/17156) by [@fisker](https://github.com/fisker))

- …

# 3.5.1

- …

#### Fix CLI crash when cache for old version exists ([#17100](https://github.com/prettier/prettier/pull/17100) by [@sosukesuzuki](https://github.com/sosukesuzuki))

- …

#### Support dockercompose and github-actions-workflow in VSCode ([#17101](https://github.com/prettier/prettier/pull/17101) by [@remcohaszing](https://github.com/remcohaszing))

- …

# 3.5.0

- …

- …

# 3.4.2

- …

#### Treat U+30A0 & U+30FB in Katakana Block as CJK ([#16796](https://github.com/prettier/prettier/pull/16796) by [@tats-u](https://github.com/tats-u))

- …

- …
```md
- …
```

- …

#### Fix comments print on class methods with decorators ([#16891](https://github.com/prettier/prettier/pull/16891) by [@fisker](https://github.com/fisker))

- …
```jsx
- …
```

#### Fix non-idempotent formatting ([#16899](https://github.com/prettier/prettier/pull/16899) by [@seiyab](https://github.com/seiyab))

- …

- …
```jsx
- …
```

# 3.4.1

- …

#### Remove unnecessary parentheses around assignment in `v-on` ([#16887](https://github.com/prettier/prettier/pull/16887) by [@fisker](https://github.com/fisker))

- …
```vue
- …
```

# 3.4.0

- …

- …

# 3.3.3
