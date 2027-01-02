# Postprocessor IDE for SolidCAM

[![Marketplace Version](https://vsmarketplacebadges.dev/version/anzory.vscode-gppl-ide.svg)](https://marketplace.visualstudio.com/items?itemName=anzory.vscode-gppl-ide)
[![Installs](https://vsmarketplacebadges.dev/installs-short/anzory.vscode-gppl-ide.svg)](https://marketplace.visualstudio.com/items?itemName=anzory.vscode-gppl-ide)
[![Rating](https://vsmarketplacebadges.dev/rating-short/anzory.vscode-gppl-ide.svg)](https://marketplace.visualstudio.com/items?itemName=anzory.vscode-gppl-ide&ssr=false#review-details)
[![GitHub stars](https://img.shields.io/github/stars/anzory/SolidCAM-GPPL-IDE?style=flat&logo=github&label=GitHub%20stars&color=gold)](https://github.com/anzory/SolidCAM-GPPL-IDE)

Write and maintain GPPL postprocessors for **SolidCAM and InventorCAM** in Visual Studio Code. Community provides completion, navigation, diagnostics, and formatting across a postprocessor and its included `.gpp` files.

**[Website](https://gppl-ide.ru/) · [Documentation](https://gppl-ide.ru/docs/) · [Install Community](https://marketplace.visualstudio.com/items?itemName=anzory.vscode-gppl-ide)**

[![The procedure graph in VS Code shows @rapid_move and @line calling @emit_position, which calls @emit_x, @emit_y and @emit_z.](images/overview.png)](https://gppl-ide.ru/docs/editor/#call-graph)

**Which moves will a change to `@emit_position` affect?** In this example, both rapid and linear moves use it. Place the cursor inside a procedure and run **GPPL IDE: Show Procedure Call Graph** to explore its callers and callees.

## What’s new in Community 2.3.2

The editor recognizes 14 more SolidCAM constants, including `T_CENTER`, `T_TANGENT` and `TOOL_TURN_CONTOUR`. You can use them in comparisons without false unknown-name errors. Hover over a constant for its description in English, Russian or German.

## Call graphs in Community 2.3.1

If you use the SolidCAM GPP Debugger, keep your files in **GPP** mode. In a trusted local folder you can open both call graphs without switching to **GPPL**. Both modes also support the seven GPPL snippets and `;;;` documentation templates.

The call graph follows your VS Code language (English, Russian or German). In an exported HTML graph you can switch languages while keeping your selection, zoom and filters.

## Performance in Community 2.3.0

GPPL IDE now runs its own native Windows x64 language server. The server starts faster, and the extension download is smaller. You don’t need to install .NET separately.

| Community | 2.2.0 | 2.3.0 |
|---|---:|---:|
| Language server startup | 1,044 ms | **86 ms** |
| VSIX download | 36 MiB | **10 MiB** |

Startup is the median time from launching the server to its first `initialize` response across eight paired runs on one PC after warm-up. It excludes VS Code startup. Download sizes are rounded to the nearest MiB.

[Explore earlier releases](https://gppl-ide.ru/docs/updates/)

## What you can do

- **Write with context.** Semantic highlighting, hover descriptions, signature help, and completion for your symbols, **1633 system variables**, **199 system procedures**, and **95 built-in functions**. [Editor guide](https://gppl-ide.ru/docs/editor/). Newly recognized catalog names may have no description or confirmed type yet.
- **Complete calls faster.** Procedure and built-in function completion inserts argument placeholders; a selected expression can become the first argument.
- **Find and fix problems.** Syntax, semantic, and encoding diagnostics with Quick Fixes for supported issues, including duplicate declarations and missing block endings. [Diagnostics guide](https://gppl-ide.ru/docs/diagnostics/).
- **Explore the call graph.** In a trusted local folder, switch from a procedure to **Whole post** or follow a call site back to the editor. The graph updates as you edit. [Learn how to read the graph](https://gppl-ide.ru/docs/editor/#call-graph).
- **Navigate your code.** Go to Definition, Find All References, and scope-aware Rename across connected files, plus Outline, folding, snippets, and formatting.
- **Use machine parameters.** Recognize supported user variables from the matching `.vmid` file in completion, hover, and type checking. [VMID guide](https://gppl-ide.ru/docs/vmid/).
- **Read SolidCAM traces.** Open a saved SolidCAM `.trace` file to highlight events, parameters, values and change flags (`T` for changed, `F` for unchanged). The editor uses `gppl.encoding` for recognized SolidCAM traces. This works without a project or a running SolidCAM session. If the status bar shows **Plain Text** or **GPP**, choose **SolidCAM Trace** from the language mode menu and check for a conflicting `*.trace` entry in `files.associations`.

Descriptions, diagnostics, and extension UI follow VS Code's display language: **English, Russian, or German**.

## Community and PRO

Adding or removing workspace folders restarts the GPPL language server and rebuilds the project tree. Open documents are synchronized again. Each folder can have its own project manifest. A manifest's `root` must stay within the physical workspace folder where the manifest was found.

Background indexing has a shared 64 MiB limit for the UTF-16 source text of files read from disk. Syntax trees and other analysis data use additional memory. If indexing reaches the limit, open a smaller folder or exclude unrelated files with `solidcam-gppl.workspace.excludeGlobs`. You can still open and edit files directly.

If F2 cannot verify all connected files, it cancels the rename without applying any edits. Wait for indexing or file closure to finish, then retry. If the index reached a limit, narrow the workspace and reload the window. Request a new Quick Fix after editing or reopening a document. Apply the fix while its editor is visible.

**Community** includes the project explorer, include diagnostics, workspace symbols and cross-file editing. Open the postprocessor folder and its main `.gpp` file.

**PRO** includes the Community editor and adds license management and the GPPL Workspace skill for compatible AI agents. Community and PRO share the same extension ID and can have different version numbers. Choose one package. The PRO filename ends in `-pro.vsix`. Use **GPPL IDE: Configure AI Agent** to open the setup menu in PRO or an introduction in Community. See the [agent guide](https://gppl-ide.ru/ai/) and [edition comparison](https://gppl-ide.ru/editions/).

An unresolved variable is an error (GPPL2007). An include file with an unknown main post can only warn about an unresolved variable. A missing include path gives GPPL2012 on the directive and unresolved variables remain errors. GPPL4003 marks an unused local declaration as information.

## Get started

Requires **Windows x64 and VS Code 1.100 or later**. The language server runs locally.

Install from the [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=anzory.vscode-gppl-ide), or run:

```sh
code --install-extension anzory.vscode-gppl-ide
```

Open a `.gpp` file, press **Ctrl+Space** for completion, **F12** for a definition, or **Ctrl+.** on a diagnostic for available fixes.

For offline installation, download the Community VSIX from [GitHub Releases](https://github.com/anzory/SolidCAM-GPPL-IDE/releases) and choose **Extensions → … → Install from VSIX…**. Follow the [quick start](https://gppl-ide.ru/docs/) for setup and first steps.

### Color theme

Select **GPPL Classic Dark** through **Preferences: Color Theme**. If your settings still reference `GPPL UltraEdit`, select the theme again and rename any `[GPPL UltraEdit]` color overrides to `[GPPL Classic Dark]`. The palette is unchanged.

### Customize token colors

Keep your theme and adjust GPPL colors in **Preferences: Open User Settings (JSON)**. These rules distinguish the two quote styles.

```json
{
  "editor.semanticTokenColorCustomizations": {
    "rules": {
      "string:gppl": "#9CDCFE",
      "string.format:gppl": "#FF8000"
    }
  }
}
```

Merge the rules into your existing settings; semantic highlighting must be enabled. The [highlighting guide](https://gppl-ide.ru/docs/highlighting/) provides the full category reference, ready-to-copy settings, TextMate fallback, and troubleshooting. [Русская инструкция](https://gppl-ide.ru/ru/docs/highlighting/).

The editor has separate categories for word comparisons, logic, generation braces, `nb/nl`, `:`, built-in functions, and system/user procedures. In GPP mode, use `:gpp`; with semantic highlighting off, that mode uses the SolidCAM extension's grammar.

Word operators follow the theme's keyword color. To keep custom colors from older versions, move word comparison rules to `keyword.comparison:gppl` and word logic rules to `keyword.logical:gppl`. The `operator.logical:gppl` selector colors `!`. For TextMate rules, the word scopes are `keyword.control.comparison.gppl` and `keyword.control.logical.gppl`.

### Keep procedure documentation in sync

Renaming a procedure parameter with **F2** also updates its `<param name="...">` attribute in the adjacent `;;;` XML documentation block. The declaration, references and documentation name change together, with one Undo/Redo operation. Description text and other procedures remain unchanged.

After adding, removing or reordering parameters, place the caret in the procedure or its documentation and run **GPPL IDE: Synchronize Procedure Documentation** from the Command Palette or editor context menu. The command adds missing `<param>` tags and orders them by the current signature. It preserves existing descriptions, `summary` and `remarks`; tags for removed parameters are retained after the current parameters and reported for review. It never infers a rename from parameter position. Use F2 when renaming, or review retained descriptions yourself after a manual rename.

The command updates an existing adjacent `;;;` block. To create one, type `;;;` on a separate line immediately above the procedure. Put each `<param>` element on its own `;;;` line or group of lines; multiline descriptions are supported. Incomplete XML or duplicate parameter tags require correction before synchronization. The command edits the open buffer without saving or changing the file encoding; repeated synchronization is a no-op once the block matches the signature.

### Check your file encoding

The default is **Windows-1252**. For Cyrillic postprocessors, configure **Windows-1251** for both `gppl.encoding` and VS Code's GPPL file encoding. If text opens incorrectly, use **Reopen with Encoding** before saving. See the [encoding guide](https://gppl-ide.ru/docs/encoding/) for settings and the difference between reopening and converting a file.

**Reopen This File with Windows-1251** is available from the Command Palette and as a Quick Fix on garbled text. VS Code reopens the file directly. If the file contains unsaved edits, the command offers to copy them to a new tab.

The extension synchronizes the User GPPL file encoding when the project does not override `gppl.encoding`. Workspace and Folder settings are preserved. If an override conflicts with the language server's encoding, a warning opens the relevant settings; adjust the conflicting values manually. The server uses one encoding per VS Code window, so different Folder encodings in a multi-root workspace require separate windows or matching settings. Changing a setting does not reopen or convert an already open document.

## Help and release notes

⭐ If GPPL IDE helps you write postprocessors, [star it on GitHub](https://github.com/anzory/SolidCAM-GPPL-IDE) or [leave a rating and a review on the Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=anzory.vscode-gppl-ide&ssr=false#review-details).

- [Settings](https://gppl-ide.ru/docs/settings/) and [troubleshooting](https://gppl-ide.ru/docs/troubleshooting/)
- [Changelog](CHANGELOG.md) and [release downloads](https://github.com/anzory/SolidCAM-GPPL-IDE/releases)
- [Report an issue or request a feature](https://github.com/anzory/SolidCAM-GPPL-IDE/issues)
- [Security reporting policy](SECURITY.md)

## License and acknowledgements

The extension client is **MIT-licensed**; the language server binary is **proprietary**. See [LICENSE](LICENSE).

Built with ANTLR 4 and a dedicated GPPL language server compiled with .NET Native AOT. Component licenses and attribution are included in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

> **Disclaimer.** This is an **unofficial, independently developed** extension. "SolidCAM" is a registered trademark of SolidCAM Ltd. "GPPL" (General Post-Processor Language) refers to the proprietary postprocessor language used by SolidCAM products. This extension is **not affiliated with, endorsed by, sponsored by, or supported by SolidCAM Ltd**. All trademarks are the property of their respective owners.
