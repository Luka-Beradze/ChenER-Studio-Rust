# ChenER Studio Rust

A Windows desktop editor for Chen notation entity–relationship diagrams. The Rust edition uses Tauri 2 and the system WebView2 runtime. It shares the React and TypeScript canvas with [ChenER Studio Desktop](https://github.com/Luka-Beradze/ChenER-Studio-Desktop).

[Windows downloads](https://github.com/Luka-Beradze/ChenER-Studio-Rust/releases) · [Build status](https://github.com/Luka-Beradze/ChenER-Studio-Rust/actions)

Choose the Setup executable to install, or run the standalone executable on a Windows x64 machine with WebView2. Both are unsigned.

## Editing

Drag shapes onto the canvas, connect them with straight or orthogonal lines, and edit labels and cardinalities in the inspector. Use **[** and **]** to move selections between layers. Organize a workbook into pages and export diagrams as PNG or PDF.

## Saving and recovery

Rust validates the workbook structure, writes a temporary file, then replaces the saved file. Starting the app again focuses the existing window. The Rust edition uses its own data directory and does not import the Electron or browser workbook automatically.

Open `%APPDATA%\\com.lukaberadze.chener.rust` to find `workbook.json` and the previous distinct save, `previous.json`. For recovery, close the app and copy both files somewhere safe before restoring the backup. The editor also keeps a pending save in WebView storage until the disk write completes.

## Build on Windows

Install Node.js 24, stable Rust with the MSVC toolchain, Visual Studio C++ Build Tools, and WebView2. To reproduce a release, place the attached Cargo.lock in src-tauri before building.

```powershell
npm ci
npm test
npm run build
cargo test --release --manifest-path src-tauri/Cargo.toml
npx --yes --package @tauri-apps/cli@2 tauri build --bundles nsis
```

The standalone executable is in `src-tauri/target/release` and the installer is in `bundle/nsis` beneath it. The Windows workflow launches the editor with `--smoke-test` to verify the rendered app can save and reload a temporary workbook.

[MIT license](LICENSE)

