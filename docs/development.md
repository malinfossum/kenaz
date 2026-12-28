# Development

How to run, test and build Kenaz. What it does and how to install it is in the [README](../README.md).

## The app

`Kenaz.Web` is vanilla JavaScript on an MVC split, built with Vite.

```bash
cd Kenaz.Web
npm install
npm run dev
```

| Command | What it does |
|---------|--------------|
| `npm run dev` | Starts the dev server |
| `npm test` | Runs the tests once (`npm run test:watch` to watch) |
| `npm run build` | Builds for production into `dist/` |
| `npm run preview` | Serves the production build |
| `npm run lint` | Lints with Biome |
| `npm run check` | Formats, lints and sorts imports, and writes the changes |

Under `Kenaz.Web/src`:

- `domain/`: check-in rules, insights, and export and import. No DOM.
- `model/`, `view/`, `controller/`: the MVC layers.
- `utils/`, `styles/`: small helpers and the project's own CSS.

Styling comes from a shared design system, consumed as a read-only folder under `Kenaz.Web/public/design-system`. Edit it upstream, never here.

Every push to `main` that touches `Kenaz.Web` runs the tests, builds the app and deploys it to GitHub Pages.

## The C# solution

The app grew out of a C# solution that still lives here and remains the base for a planned native desktop version. It needs the .NET 10 SDK.

- `Kenaz.Core`: domain model, rules, and insights. No `Console`; file IO is isolated to the storage adapters behind a repository interface.
- `Kenaz.Console`: console front-end over `Kenaz.Core`, with its own SQLite store at `%APPDATA%\Kenaz\checkins.db`.
- `Kenaz.Api`: loopback-only HTTP API over the same check-ins, bound to `127.0.0.1` and guarded by a bearer token.
- `Kenaz.Tests`: NUnit.

```powershell
dotnet build Kenaz.slnx
dotnet test Kenaz.slnx
dotnet run --project Kenaz.Console
```

The console app can export its check-ins as JSON in the same format the web app imports, which is how existing data moves onto a phone.

[Ward](https://github.com/malinfossum/ward) runs the checks for both parts on every pull request.
