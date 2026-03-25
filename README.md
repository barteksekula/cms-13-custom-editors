# Custom Property Editors in Optimizely CMS 13

Optimizely CMS 13 lets you replace the default editing UI for any content property with a completely custom editor — written in plain JavaScript, TypeScript, or any modern frontend framework. The integration point is the `[ClientEditor]` attribute with `IsJavascriptModule = true`.

---

## Registering a Custom Editor: `TestBlock.cs`

`Models/Blocks/TestBlock.cs` demonstrates the full range of possibilities:

```csharp
using EPiServer.Shell.ObjectEditing;

[SiteContentType(GUID = "B4E2DCA6-A353-4626-9A93-AADD5E8897EF")]
public class TestBlock : BlockData
{
    [ClientEditor(ClientEditingClass = "/editors/editor-as-function.js", IsJavascriptModule = true)]
    public virtual string CustomEditorAsFunction { get; set; }

    [ClientEditor(ClientEditingClass = "/editors/custom-editor.js", IsJavascriptModule = true)]
    public virtual string CustomEditor { get; set; }

    [ClientEditor(ClientEditingClass = "/editors/dist/textarea-editor-width-wordcount.js", IsJavascriptModule = true)]
    public virtual string ReactBasedEditor { get; set; }

    [ClientEditor(ClientEditingClass = "/editors/dist/color-picker-editor.js", IsJavascriptModule = true)]
    public virtual string ReactBasedEditorColor { get; set; }

    [ClientEditor(ClientEditingClass = "https://cdn.easycdn.co/…/my-editor.js", IsJavascriptModule = true)]
    public virtual string CustomEditorRemote { get; set; }
}
```

The two key parts of the attribute are:

| Attribute property | Purpose |
|--------------------|---------|
| `ClientEditingClass` | Path (relative or absolute URL) to an ES module that exports the editor |
| `IsJavascriptModule` | Must be `true` — tells the shell to load the file as an ES module instead of a legacy Dojo widget |

The path can point to a file served from `wwwroot`, or to any publicly accessible URL (CDN, remote server, etc.).

---

## Option 1 — Vanilla JavaScript Editor

The simplest custom editor is a plain JavaScript file that exports a single **default function**. No build step, no dependencies.

### Function signature

```js
export default function customEditor(
    editorContainer,   // HTMLElement — mount your UI here
    initialValue,      // current property value
    onEditorValueChange, // call this whenever the value changes
    widgetSettings,    // optional: extra settings from the attribute
    readOnly           // boolean — honour this when relevant
) {
    // Option A – return an object with lifecycle hooks (recommended)
    return {
        render() {
            const input = document.createElement('input');
            input.type = 'text';
            input.value = initialValue ?? '';
            input.onchange = e => onEditorValueChange(e.target.value);
            editorContainer.appendChild(input);
            this._input = input;
        },
        updateValue(value) {
            this._input.value = value;
        },
        destroy() {
            // clean up event listeners, timers, etc.
        },
    };

    // Option B – just render immediately, no lifecycle hooks needed
    // const input = document.createElement('input');
    // ...
    // editorContainer.appendChild(input);
}
```

### Lifecycle hooks

| Hook | When it is called | Required |
|------|-------------------|----------|
| `render()` | Once, when the editor is first inserted into the DOM | ✅ (if you return an object) |
| `updateValue(value)` | When the property value is changed externally (e.g. undo/redo) | Optional |
| `destroy()` | When the editor is removed from the DOM | Optional |

If you don't need any of these hooks (e.g. you attach a plain `onchange` and nothing else), you can export a function that **does not return anything** — see `editor-as-function.js` for the minimal example.

### Example files

- `wwwroot/editors/editor-as-function.js` — bare-minimum, no lifecycle hooks
- `wwwroot/editors/minimal-editor.js` — same pattern, slightly more explicit
- `wwwroot/editors/custom-editor.js` — full lifecycle hooks, `readOnly` support

---

## Option 2 — TypeScript + React + Vite

For a richer editing experience you can write your editor in **TypeScript** using any modern framework (React, Vue, Svelte, …) and bundle it with **Vite** (or any other modern bundler). The exported function signature stays exactly the same; the only difference is that you mount a framework component instead of creating raw DOM elements.

The project under `React/` shows this pattern in action:

```
React/
├── src/
│   ├── textarea-editor-width-wordcount.tsx   # textarea with character & word counter
│   └── color-picker-editor.tsx               # palette + native color input
├── vite.config.ts                            # builds to wwwroot/editors/dist/
└── package.json
```

### Vite config (`React/vite.config.ts`)

```ts
export default defineConfig({
  plugins: [react()],
  build: {
    outDir: resolve(__dirname, '../../wwwroot/editors/dist'),
    lib: {
      entry: {
        'textarea-editor-width-wordcount': resolve(__dirname, 'src/textarea-editor-width-wordcount.tsx'),
        'color-picker-editor':             resolve(__dirname, 'src/color-picker-editor.tsx'),
      },
      formats: ['es'],   // output ES modules — required for IsJavascriptModule = true
    },
  },
})
```

Each entry point becomes a self-contained ES module that the CMS loads directly. Run `npm run build` inside `React/` to (re)generate the bundles under `wwwroot/editors/dist/`.

### Wrapping a React component

The exported function creates a React root, mounts the component, and tears it down on `destroy()`:

```ts
import { createRoot } from 'react-dom/client';
import type { Root } from 'react-dom/client';

export default function customEditor(
    editorContainer: Element,
    initialValue: any,
    onEditorValueChange: (value: any) => void,
    _widgetSettings: Record<string, unknown>,
    readOnly: boolean
) {
    let root: Root | null = null;

    return {
        render() {
            root = createRoot(editorContainer);
            root.render(
                <MyEditor
                    initialValue={initialValue}
                    onEditorValueChange={onEditorValueChange}
                    readOnly={readOnly}
                />
            );
        },
        updateValue(value: any) {
            root?.render(
                <MyEditor
                    initialValue={value}
                    onEditorValueChange={onEditorValueChange}
                    readOnly={readOnly}
                />
            );
        },
        destroy() {
            root?.unmount();
            root = null;
        },
    };
}
```

### Example: Textarea with character & word counter

`src/textarea-editor-width-wordcount.tsx` renders an MUI `TextField` next to a live stats panel that tracks character and word count as the editor types.

![Textarea editor with word count](docs/react-text-area-with-counter.png)

### Example: Color picker

`src/color-picker-editor.tsx` renders a palette of 20 preset swatches alongside a native `<input type="color">` for free-form selection, and displays a live preview swatch.

![Color picker editor](docs/react-color-picker.png)

---

## Summary

| Approach | File location | Build step | Best for |
|----------|--------------|-----------|---------|
| Vanilla JS function | `wwwroot/editors/*.js` | None | Simple inputs, quick prototypes |
| Vanilla JS with lifecycle | `wwwroot/editors/*.js` | None | Moderate complexity, no dependencies |
| TypeScript + React + Vite | `React/src/*.tsx` → `wwwroot/editors/dist/` | `npm run build` | Rich, interactive editors with full framework support |
| Remote CDN module | Any public URL | — | Shared editors across multiple projects |

---

![Custom editors in action](docs/editing-react-properties.gif)
