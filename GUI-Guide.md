# GUI guide

A map of the GUI (`tessalith.exe`): the main window with its areas numbered, each linked to the page that explains it.

## Main window

![Tessalith's main window with a folder open: the header on top, the Textures and Sets columns, the settings of the selected texture, the Advanced strip at the right and the bottom panel with its Problems tab. Numbered red markers point at the areas listed below.](https://github.com/Alistra-za/Tessalith/blob/main/docs/img/gui/GUI-Guide/main-window.png?raw=true)

The picture shows a small made-up mod. The [2D preview](GUI-Preview) is not shown: it replaces the centre when you double-click a tile.

1. **Open, Undo, Redo** (header, far left). Pick a folder or a recent one, and step back and forward through your decisions. See [Header](GUI-Main-Window#header).
2. **MO2…, Preset** (header). **MO2…** is the scan source, and **Preset** is the preset the folder converts with. The Mode (the target, `cs` or `vanilla`) is set in the [Presets](GUI-Presets#presets) tab, not in the header. All three are saved with the project. See [Header](GUI-Main-Window#header).
3. **Textures / Meshes tabs and the column eyes** (header, middle). Switch between the converter and the [mod scanning](Mod-Scanning) view, and show or hide the Textures and Sets columns. See [Header](GUI-Main-Window#header).
4. **Export to ▾** (header, right; **More ▾** with no project open). The folder the converted textures go to for this project. Its menu opens it, changes it and switches on the Vanilla and CM extras. See [Export to](GUI-Main-Window#export-to).
5. **Save** (header, right). Writes `sdc.toml` and `sdc-project.toml`. **Ctrl+S** does the same. See [Keyboard](GUI-Keyboard#keyboard).
6. **Export** (header, right edge). Converts the folder. If something is blocked or undecided, Review opens in the bottom panel first. See [Export](GUI-Main-Window#export) and [Review and Export](GUI-Review-and-Export).
7. **Texture filters** (top of the Textures column). Pills with counts (*Undecided*, *Warnings*, *Failed*, *Not in a set*), the **Filter ▾** popup, the tile size buttons and the search box. See [Textures column](GUI-Textures-Column#filters).
8. **Texture tiles** (Textures column). One tile per source file with its thumbnail, name and badges. An amber border means it still needs an answer; click a tile to select it, double-click for the preview. See [Textures column](GUI-Textures-Column) and [Deciding](GUI-Texture-Panel#deciding).
9. **Sets filters** (top of the Sets column). Pills for *Not ready*, *Ready* and *No JSON*, a **Filter ▾** and a search box for sets. See [Sets column](GUI-Sets-Column#filter).
10. **A set card** (Sets column). A set groups the textures of one material: its shader, a status dot, a warning count and a chip for each slot (D, N, P, RMAOS and so on). Drag a texture onto a card to move it there. See [Sets column](GUI-Sets-Column#set-cards).
11. **Settings of the selected texture** (centre). Output summary, then the groups Type, Colour, Alpha, Mipmaps and Compression. A texture that needs an answer shows an *Undecided* box above them. Selecting a set shows its recipes instead. See [Texture settings panel](GUI-Texture-Panel#centre).
12. **Advanced** (right edge). The drawer with tool paths, encoder and interface settings. Click the strip to open it. See [Advanced drawer](GUI-Advanced-Drawer).
13. **Bottom panel tabs** (full width, bottom). **Problems** lists every warning with its fix, **Review** joins while an export is reviewed, **Messages** holds this session's notes and **Files** shows an export's progress. Click a tab to open or collapse the panel. See [The bottom panel](GUI-Bottom-Tabs), [Problems](GUI-Problems) and [Review](GUI-Review-and-Export#review).

The line under the header is the [status line](GUI-Main-Window#status-line-and-banner).

## Pages

- [Main window](GUI-Main-Window): opening a folder, the header, the columns and words.
- [Dialogs](GUI-Dialogs): keys and buttons.
- [GUI settings and recovery](GUI-Settings): where settings live, crashes.
- [Keyboard and command palette](GUI-Keyboard): every shortcut.
- [Textures column](GUI-Textures-Column): tiles, filters, sort and tile size.
- [Sets column](GUI-Sets-Column): set cards, the Sets filter, moving and reordering sets, slot menus.
- [Bulk editing and renaming](GUI-Bulk-and-Rename): selecting several, editing them together, the rename dialog and the input name box.
- [Texture settings panel](GUI-Texture-Panel): the settings of one texture, deciding, BC7 weighting, how edits are written.
- [Advanced drawer](GUI-Advanced-Drawer): batch, NVTT, preview and interface settings.
- [Helpers, RNM layers and cubemaps](GUI-Helpers-RNM-and-Cubemaps): the Helpers group and panel, RNM layers, the cube controls.
- [The 2D preview](GUI-Preview): source beside encode, readouts, pin and compare.
- [Generate from normal map](GUI-Generate-From-Normal): height, AO and curvature from a normal.
- [The set editor](GUI-Set-Editor): slot rows, packed channel sources, the shader.
- [The 3D preview](GUI-Set-Preview-3D): a set on a mesh with Community Shaders.
- [PGPatcher settings and the JSON](GUI-PGPatcher-JSON): TruePBR settings, the JSON file and the JSON editor.
- [Set materials](GUI-Set-Materials): the skin, terrain and grass material cards.
- [The bottom panel, Messages and toasts](GUI-Bottom-Tabs): the panel's tabs and the session log.
- [Problems](GUI-Problems): every row and its fix button, deciding from the list.
- [Artist checks](GUI-Artist-Checks): the six checks, overlays, half size.
- [Review and Export](GUI-Review-and-Export): Export, the Review panel, the Files tab.
- [Also export as Vanilla and CM](GUI-Also-Export): the extra Vanilla and CM folders.
- [Presets](GUI-Presets): the preset creator.
- [The Meshes view](GUI-Meshes): the mesh list, mesh detail and shape cards.
- [Editing a NIF](GUI-NIF-Edit): the edit panel, warnings, pending edits and export.
- [NIF animation](GUI-NIF-Animation): playback, controllers, clips, In game.
