<div align="center">
  <img src=".github/icon.svg" width="90" alt="">
  <h1>Split Anything for Penpot</h1>
  <p>Split a layer into columns and rows in Penpot. Work in progress.</p>
  <p><a href="https://help.penpot.app/plugins/">Penpot plugins</a></p>
</div>

## Install

> [!NOTE]
> This is an early draft. The window opens and previews the grid, but the Split button doesn't change your design yet.

```bash
npm install
npm run build
npm run preview
```

Then open the Plugin Manager in Penpot and add `http://localhost:4402/manifest.json`.

## Use

Set the columns, rows, gutter and margin, and the preview updates as you type.

## Develop

```bash
npm run dev
npm run lint
```

The window is in `src/App.tsx`, and the code that talks to Penpot is in `src/plugin.ts`.

## License

© [Afnizar Nur Ghifari](https://afnizarnur.com)
