# UI, forms and styling

## Which components folder

| Folder | Holds | Knows about the product? |
|---|---|---|
| `components/ui` | button, input, icon, theme toggle | No |
| `components/layout` | shell, navigation, footer, user menu | Yes, app chrome |
| `components/core` | cards, avatars, lists used by several features | Yes, data by props |
| `features/<name>/components` | everything else | Yes, may call its hooks |

`components/core` receives data as props. That is what lets several features reuse it without depending on each other.

Keep navigation entries in one config file in `components/layout`, read by every surface that renders them (sidebar, mobile menu, top bar).

## Composing features without importing them

```tsx
// app: the only layer that sees both features
<TaskDetail taskId={id} footer={<CommentThread taskId={id} />} />
```

`TaskDetail` accepts `footer?: ReactNode` and never imports the comments feature.

## Forms

For several fields, use a form library and type the form with the request type, naming fields exactly as the API does. Values can then be submitted as they are.

```ts
const form = useForm<CreateTaskRequest>({ defaultValues: { title: "" } });

form.register("title", {
  setValueAs: (value: string) => value.trim(),
  validate: (value) => value.length > 0 || "Enter a title.",
});
```

- Normalize and validate per field, not in a mapper that converts form values into a request.
- State that syncs with the API on its own (file upload, a list saved row by row) is not form state. Put it in a hook.
- A single input can use local state.
- Show server messages with `getApiErrorMessage(error, "Could not save the task.")`.

Follow the form library the project already has.

## Styling

Every color, type size and layout dimension is a named token in one place (a Tailwind `@theme` block, CSS custom properties or a theme object). Components use the names.

```css
@theme inline {
  --color-surface: var(--surface);
  --text-body-md: 1rem;
  --width-sidebar: 16rem;
}
```

If a value you need has no token, add the token rather than writing the value inline. Theme switching changes token values, so components need no per-theme classes.

## States and accessibility

Every data-backed view has loading, empty and error states, and the error state offers a retry. Use semantic elements, label inputs and keep focus visible.
