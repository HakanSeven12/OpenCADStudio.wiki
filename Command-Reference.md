# Command Reference

Every command you can type at the command line, in alphabetical order. A command that starts with `-` is the command-line form of a dialog command: it asks its questions at the command line instead of opening a window, which makes it the one to use in scripts.

Aliases are the short names from the default alias file; see [Customization](Customization#command-aliases) to change them. To run a command inside another one (transparently), type an apostrophe before it, for example `'ZOOM`.

Jump to: [3](#3) · [A](#a) · [B](#b) · [C](#c) · [D](#d) · [E](#e) · [F](#f) · [G](#g) · [H](#h) · [I](#i) · [J](#j) · [L](#l) · [M](#m) · [N](#n) · [O](#o) · [P](#p) · [Q](#q) · [R](#r) · [S](#s) · [T](#t) · [U](#u) · [V](#v) · [W](#w) · [X](#x) · [Z](#z)


## 3

| | Command | Aliases | What it does |
|---|---|---|---|
| <img src="images/icons/modify_align.svg" width="20" alt=""> | `3DALIGN` | — | Aligns selected objects in 3D to a destination using up to three source and destination point pairs. |
| <img src="images/icons/model/array3d.svg" width="20" alt=""> | `3DARRAY` | — | Creates a rectangular array with rows, columns and levels, or a polar array around a 3D axis. |
|  | `3DFACE` | — | Creates a 3-sided or 4-sided surface planar polygon anywhere in space with optional invisible edges. |
|  | `3DMESH` | — | Creates a free-form 3D polygon mesh defined by an M x N grid of coordinate vertices. |
| <img src="images/icons/mirror.svg" width="20" alt=""> | `3DMIRROR` | — | Mirrors objects about a plane defined by three points, an object, the view or the XY, YZ or ZX plane. |
| <img src="images/icons/move.svg" width="20" alt=""> | `3DMOVE` | — | Moves objects in 3D with a gizmo that can lock the move to the X, Y or Z axis or to a plane. |
|  | `3DORBIT` | `3O`, `ORBIT` | Rotates the 3D view interactively in 3D space around a target center point. |
| <img src="images/icons/line.svg" width="20" alt=""> | `3DPOLY` | — | Creates a 3D polyline with vertices that can have independent Z elevation coordinates. |
| <img src="images/icons/rotate.svg" width="20" alt=""> | `3DROTATE` | — | Rotates solids around X, Y, or Z gimbal rings. |

## A

| | Command | Aliases | What it does |
|---|---|---|---|
| <img src="images/icons/about.svg" width="20" alt=""> | `ABOUT` | — | Displays application build version, commit hash, and engine credits. |
|  | `ACISIN` | — | Imports an ACIS (.sat) solid file into the drawing. |
| <img src="images/icons/constrain/angle.svg" width="20" alt=""> | `ACONSTRAINT` | — | Applies a dimensional angle constraint between two lines or polyline segments. |
|  | `ADCENTER` | `ADC` | Opens the Design Center to browse blocks, layers and styles in other drawings and bring them in. |
| <img src="images/icons/blocks/select_objects.svg" width="20" alt=""> | `ADDSELECTED` | — | Starts the creation command corresponding to selected object with matching layer and properties. |
|  | `ADJUST` | — | Adjusts the fade, contrast and monochrome display of an image or underlay. |
|  | `AFLAGS` | — | Sets the attribute display flags (invisible, constant, verify, preset). |
|  | `AIMLEADEREDITADD` | — | Adds a leader line to an existing multileader. |
|  | `AIMLEADEREDITREMOVE` | — | Removes a leader line from a multileader. |
|  | `ALIASEDIT` | — | Express Tools graphical dialog box to view, add, edit, and delete command aliases without manual text file editing. |
| <img src="images/icons/modify_align.svg" width="20" alt=""> | `ALIGN` | `AL` | Aligns objects with other objects in 2D or 3D using 1, 2, or 3 source/destination reference point pairs. |
| <img src="images/icons/modify_align.svg" width="20" alt=""> | `ALIGN3D` | — | Same as `3DALIGN`. |
| <img src="images/icons/align_bottom.svg" width="20" alt=""> | `ALIGNBOTTOM` | — | Aligns the selected objects to the bottom edge of their combined extents. |
| <img src="images/icons/align_hcenter.svg" width="20" alt=""> | `ALIGNHCENTER` | — | Aligns the selected objects on a common horizontal centre line. |
| <img src="images/icons/align_left.svg" width="20" alt=""> | `ALIGNLEFT` | — | Aligns the selected objects to the left edge of their combined extents. |
| <img src="images/icons/align_right.svg" width="20" alt=""> | `ALIGNRIGHT` | — | Aligns the selected objects to the right edge of their combined extents. |
| <img src="images/icons/align_top.svg" width="20" alt=""> | `ALIGNTOP` | — | Aligns the selected objects to the top edge of their combined extents. |
| <img src="images/icons/align_vcenter.svg" width="20" alt=""> | `ALIGNVCENTER` | — | Aligns the selected objects on a common vertical centre line. |
|  | `ANNOALLVISIBLE` | — | Toggles whether annotative objects show every scale representation. |
|  | `ANNOAUTOSCALE` | — | Toggles automatic addition of the current annotation scale to annotative objects when it changes. |
| <img src="images/icons/sync.svg" width="20" alt=""> | `ANNORESET` | — | Puts the scale representations of annotative objects back at their default positions. |
| <img src="images/icons/scale_list.svg" width="20" alt=""> | `ANNOSCALE` | — | ANNOSCALE / CANNOSCALE <ratio> — set the current annotation scale (e.g. 1:50, 2:1, or a plain factor). |
| <img src="images/icons/scale_list.svg" width="20" alt=""> | `ANNOUPDATE` | — | Updates annotative objects to the current annotation scale/size. |
|  | `APPLOAD` | — | Load Application (menu entry). Plugins are loaded with `PLUGINMANAGER`. |
|  | `ARC` | `A` | Creates an arc using 11 different geometric methods (3-point, Start- Center-End, Start-End-Radius, etc.). |
|  | `ARCHIVE` | — | Package the drawing and its referenced files (xrefs + raster images) into a sibling "<name>_archive" folder. |
| <img src="images/icons/text.svg" width="20" alt=""> | `ARCTEXT` | — | ARCTEXT <text> — lay the text out as one Text entity per character along the selected arc, each rotated to follow the tangent. |
| <img src="images/icons/array_rect.svg" width="20" alt=""> | `ARRAY` | `AR` | Creates copies of objects arranged in a pattern: Rectangular, Polar (circular), or along a Path curve. |
| <img src="images/icons/model/array3d.svg" width="20" alt=""> | `ARRAY3D` | — | Same as `3DARRAY`. |
|  | `ARRAYEDIT` | — | Edits associative array objects and their source elements without exploding. |
| <img src="images/icons/array_path.svg" width="20" alt=""> | `ARRAYPATH` | — | Places copies of objects evenly along a path curve, as an associative array. |
| <img src="images/icons/array_polar.svg" width="20" alt=""> | `ARRAYPOLAR` | — | Places copies of objects around a centre point, as an associative array. |
| <img src="images/icons/array_rect.svg" width="20" alt=""> | `ARRAYRECT` | — | Places copies of objects in rows and columns, as an associative array. |
| <img src="images/icons/blocks/insert.svg" width="20" alt=""> | `-ATTACH` | — | Command-line (no dialog) form of `ATTACH`. |
| <img src="images/icons/blocks/insert.svg" width="20" alt=""> | `ATTACH` | — | Attaches a drawing, image, PDF or other file as a reference. |
| <img src="images/icons/attdef.svg" width="20" alt=""> | `-ATTDEF` | `-ATT` | Command-line (no dialog) form of `ATTDEF`. |
| <img src="images/icons/attdef.svg" width="20" alt=""> | `ATTDEF` | `ATT` | Defines an attribute template (Tag, Prompt, Default value) to store text data within block definitions. |
|  | `ATTDISP` | — | Controls whether block attributes show: as set on each attribute, all on, or all off. |
| <img src="images/icons/attedit.svg" width="20" alt=""> | `-ATTEDIT` | `-ATE`, `ATTE` | Command-line (no dialog) form of `ATTEDIT`. |
| <img src="images/icons/attedit.svg" width="20" alt=""> | `ATTEDIT` | `ATE` | Edits the attribute values of a block reference. |
|  | `ATTEXT` | — | Extracts attribute data to a text file (legacy form of DATAEXTRACTION). |
| <img src="images/icons/attman.svg" width="20" alt=""> | `ATTMAN` | — | Opens the Block Attribute Manager: edit, reorder and synchronise the attribute definitions of a block. |
|  | `ATTMODE0` | — | Sets attribute display mode 0 (attributes off). |
|  | `ATTMODE1` | — | Sets attribute display mode 1 (normal, as defined). |
|  | `ATTMODE2` | — | Sets attribute display mode 2 (all attributes on). |
| <img src="images/icons/attsync.svg" width="20" alt=""> | `ATTSYNC` | — | Updates all existing block references with new and revised attribute definitions. |
| <img src="images/icons/audit.svg" width="20" alt=""> | `AUDIT` | — | Evaluates the database integrity of a drawing and corrects internal errors and orphaned pointers. |
| <img src="images/icons/constrain/auto.svg" width="20" alt=""> | `AUTOCONSTRAIN` | — | Applies geometric constraints automatically to the selected objects, based on how they already meet. |

## B

| | Command | Aliases | What it does |
|---|---|---|---|
|  | `BACKGROUND` | — | Background color Usage: BACKGROUND <r> <g> <b> (0–255 each) BACKGROUND DEFAULT\|BLACK\|DARKGRAY\|GRAY\|LIGHTGRAY\|WHITE (preset) BACKGROUND DEFAULT (restore the app default, rgb 33,40,48) The chosen colour is also stored as the persisted default (`default_bg_color` / `default_paper_bg_color`) so it survives restarts and applies to new drawings (#188). |
|  | `BACKGROUNDPLOT` | — | Bit 1: single plots run in the background; bit 2: batch plots. |
| <img src="images/icons/ui/bolt.svg" width="20" alt=""> | `BACTION` | — | Block Editor: adds an action to a dynamic-block parameter. |
|  | `BACTIONBAR` | — | Block Editor: shows the action bar of the selected parameter or action. |
| <img src="images/icons/blocks/select_objects.svg" width="20" alt=""> | `BACTIONSET` | — | Block Editor: defines the objects an action acts on. |
| <img src="images/icons/ui/bolt.svg" width="20" alt=""> | `BACTIONTOOL` | — | Block Editor: opens the action tool palette. |
| <img src="images/icons/ui/bolt.svg" width="20" alt=""> | `BARRAY` | — | Block Editor: adds an array action. |
| <img src="images/icons/base_point.svg" width="20" alt=""> | `BASE` | — | Sets the insertion base point of the current drawing. |
| <img src="images/icons/blocks/select_objects.svg" width="20" alt=""> | `BASSOCIATE` | — | Block Editor: associates an action with a parameter. |
| <img src="images/icons/attman.svg" width="20" alt=""> | `BATTMAN` | — | Same as `ATTMAN`. |
| <img src="images/icons/tool_palettes.svg" width="20" alt=""> | `BAUTHORPALETTE` | — | Opens the Block Authoring palette. |
| <img src="images/icons/tool_palettes.svg" width="20" alt=""> | `BAUTHORPALETTECLOSE` | — | Closes the Block Authoring palette. |
| <img src="images/icons/mt_ok.svg" width="20" alt=""> | `BCLOSE` | `BC` | Closes the Block Editor, asking whether to save the changes. |
| <img src="images/icons/mt_ok.svg" width="20" alt=""> | `BCLOSETESTBLOCK` | — | Closes the test-block window and returns to the Block Editor. |
|  | `BCONSTRUCTION` | — | Block Editor: toggles construction geometry (excluded from the block when inserted). |
| <img src="images/icons/ui/list.svg" width="20" alt=""> | `BCYCLEORDER` | — | Block Editor: sets the order in which grips cycle. |
| <img src="images/icons/edit_block.svg" width="20" alt=""> | `-BEDIT` | — | Command-line (no dialog) form of `BEDIT`. |
| <img src="images/icons/edit_block.svg" width="20" alt=""> | `BEDIT` | `BE` | Opens the Block Editor environment to define dynamic parameters, lookup tables, and actions (stretch, flip, visibility). |
| <img src="images/icons/tool_palettes.svg" width="20" alt=""> | `BESETTINGS` | — | Opens the Block Editor settings. |
| <img src="images/icons/ui/list.svg" width="20" alt=""> | `BGRIPSET` | — | Block Editor: sets the grips of a parameter. |
|  | `BLEND` | `BLE` | Creates a smooth spline curve between the endpoints of two non- touching curves or lines with G1 or G2 continuity. |
| <img src="images/icons/blocks/block.svg" width="20" alt=""> | `-BLOCK` | `-B` | Implemented command-line block forms must also validate in ALIASEDIT. |
| <img src="images/icons/blocks/block.svg" width="20" alt=""> | `BLOCK` | `B` | Defines a block definition from selected objects in the current drawing. |
|  | `BLOCKMRULIST` | — | Shows the recently used block list. |
|  | `BLOCKNAVIGATE` | — | Navigates block-library folders in the blocks palette. |
|  | `BLOCKPALETTE` | — | Opens the Blocks palette. |
|  | `BLOCKREDEFINEMODE` | — | Sets how a block redefinition is handled on insertion. |
|  | `BLOCKSPALETTE` | — | Opens the Blocks palette. |
|  | `BLOCKSPALETTECLOSE` | — | Closes the Blocks palette. |
|  | `BLOCKSTATE` | — | Opens block visibility states. |
| <img src="images/icons/table.svg" width="20" alt=""> | `BLOOKUPTABLE` | — | Block Editor: edits the lookup table of a lookup parameter. |
| <img src="images/icons/blocks/block.svg" width="20" alt=""> | `-BMAKE` | — | Command-line (no dialog) form of `BMAKE`. |
| <img src="images/icons/blocks/block.svg" width="20" alt=""> | `BMAKE` | — | Opens the Block Editor to create or edit a block definition. |
| <img src="images/icons/boundary.svg" width="20" alt=""> | `BOUNDARY` | `BO` | Creates a region or closed polyline automatically from an enclosed area by clicking an internal point. |
| <img src="images/icons/box3d.svg" width="20" alt=""> | `BOX` | — | Creates a solid box or cube. |
| <img src="images/icons/constrain/parameters.svg" width="20" alt=""> | `BPARAMETER` | — | Block Editor: adds a parameter to a dynamic block. |
|  | `BPARAMETERS` | — | Opens the Block Editor Parameters Manager. |
|  | `BPARAMETERSCLOSE` | — | Closes the Block Editor Parameters Manager. |
| <img src="images/icons/modify_break.svg" width="20" alt=""> | `BREAK` | `BR` | Breaks the selected object between two specified points or splits it at a single point. |
| <img src="images/icons/modify_breakatpoint.svg" width="20" alt=""> | `BREAKATPOINT` | `BAP` | Breaks the selected object into two at a picked point, without removing any part. |
|  | `BROWSER` | — | Toggles the model browser: outline of origin planes, open sketches and solid bodies. |
| <img src="images/icons/mt_ok.svg" width="20" alt=""> | `BSAVE` | `BS` | Saves the block that is open in the Block Editor. |
| <img src="images/icons/ui/save.svg" width="20" alt=""> | `BSAVEAS` | — | Saves the block open in the Block Editor under a new name. |
| <img src="images/icons/table.svg" width="20" alt=""> | `BTABLE` | — | Block Editor: opens the block properties table. |
| <img src="images/icons/edit_block.svg" width="20" alt=""> | `BTESTBLOCK` | — | Block Editor: opens a test window to try the block. |
| <img src="images/icons/constrain/hide_all.svg" width="20" alt=""> | `BVHIDE` | — | Block Editor: hides the selected objects in the current visibility state. |
|  | `BVMODE` | — | Toggles how hidden objects are shown in the Block Editor. |
| <img src="images/icons/constrain/show.svg" width="20" alt=""> | `BVSHOW` | — | Block Editor: shows the selected objects in the current visibility state. |
|  | `BVSTATE` | `BVS` | Block Editor: manages visibility states. |
| <img src="images/icons/bylayer.svg" width="20" alt=""> | `BYLAYER` | — | Sets the colour, linetype and lineweight of selected objects to ByLayer. |

## C

| | Command | Aliases | What it does |
|---|---|---|---|
| <img src="images/icons/quickcalc/quickcalc.svg" width="20" alt=""> | `CAL` | — | Evaluates an arithmetic or geometric expression at the command line. |
|  | `CANNOSCALE` | — | Sets or shows the current annotation scale. |
| <img src="images/icons/cascade.svg" width="20" alt=""> | `CASCADE` | — | Arranges open drawing document windows in a cascaded stack. |
| <img src="images/icons/constrain/coincident.svg" width="20" alt=""> | `CCONSTRAINT` | — | Applies a coincident constraint: two points stay together. |
|  | `CDIMSTY` | — | System variable-style command: current dimension style name. |
|  | `CECOLOR` | — | Sets or shows the current object colour. |
| <img src="images/icons/line.svg" width="20" alt=""> | `CENTERDISASSOCIATE` | — | Detaches a centre mark or centreline from the objects it was created on. |
| <img src="images/icons/line.svg" width="20" alt=""> | `CENTERLINE` | — | Creates associative centerline geometry between two non-parallel or parallel lines. |
| <img src="images/icons/line.svg" width="20" alt=""> | `CENTERMARK` | — | Creates an associative center mark at the center of a circle or arc. |
| <img src="images/icons/line.svg" width="20" alt=""> | `CENTERREASSOCIATE` | — | Re-attaches a centre mark or centreline to chosen objects. |
| <img src="images/icons/line.svg" width="20" alt=""> | `CENTERRESET` | — | CENTERRESET / CENTERDISASSOCIATE work on the preselected centre objects, or ask for them. |
|  | `CETRANSPARENCY` | — | Sets or shows the transparency of new objects. |
| <img src="images/icons/chamfer.svg" width="20" alt=""> | `CHAMFER` | `CHA` | Bevels or chamfers the corners of two intersecting lines by distances or angle. |
|  | `CHAMFEREDGE` | — | Chamfers selected edges of a 3D solid. |
| <img src="images/icons/changelog.svg" width="20" alt=""> | `CHANGELOG` | — | Displays commit history and recent feature release notes. |
| <img src="images/icons/properties.svg" width="20" alt=""> | `CHPROP` | — | Changes the properties of selected objects at the command line. |
| <img src="images/icons/viewport.svg" width="20" alt=""> | `CHSPACE` | — | Transfers selected objects between Model Space and Paper Space while automatically scaling them to match the viewport. |
|  | `CIRCLE` | `C` | Creates a circle using center-radius, center-diameter, 2-point, 3-point, or Tangent-Tangent-Radius (TTR). |
|  | `CLAYER` | — | System variable getters/setters CLAYER [name] — get or set current layer TEXTSTYLE [name] — already handled above under STYLE SET DIMSTYLE [name] — get or set active dim style LTSCALE [val] — global linetype scale. |
|  | `CLEANSCREEN` | — | Hides the ribbon and palettes to give the drawing the whole window; run it again to bring them back. |
| <img src="images/icons/clear_tool.svg" width="20" alt=""> | `CLEAR` | — | Clears the scrollback history buffer of the command line window. |
|  | `CLIP` | — | Clips a reference, image, underlay or viewport to a boundary. |
|  | `CLOSE` | — | Closes the current drawing document tab. |
|  | `CLOSEALL` | — | Closes all open drawings, prompting to save changes on any modified documents. |
| <img src="images/icons/clear_tool.svg" width="20" alt=""> | `CLR` | — | Same as `CLEAR`. |
| <img src="images/icons/color_palette.svg" width="20" alt=""> | `COLOR` | `COL` | Sets the colour for new objects. |
|  | `COLORSCHEME` | — | Switches the interface colour theme. |
| <img src="images/icons/color_palette.svg" width="20" alt=""> | `COLOUR` | — | Same as `COLOR`. |
|  | `COMPARE` | — | Visually compares two revisions of a drawing and color-codes added (green), deleted (red), and unchanged objects. |
| <img src="images/icons/model/cone.svg" width="20" alt=""> | `CONE` | — | Creates a solid cone or truncated cone. |
|  | `CONSTRAINTBAR` | — | Shows or hides the constraint bars of the selected objects. |
|  | `CONSTRAINTSETTINGS` | — | Opens the constraint settings: which constraints show and how they are inferred. |
| <img src="images/icons/xline.svg" width="20" alt=""> | `CONSTRUCTIONLINE` | — | Same as `XLINE`. |
|  | `CONTENTBROWSER` | — | Opens the Content Browser. |
| <img src="images/icons/model/thicken.svg" width="20" alt=""> | `CONVTOSURFACE` | — | Generates NURBS or analytic surface geometry. |
| <img src="images/icons/copy.svg" width="20" alt=""> | `COPY` | `CO`, `CP` | Duplicates selected objects across one or multiple destination points (also alias CP). |
| <img src="images/icons/copy_clip.svg" width="20" alt=""> | `COPYBASE` | — | Copies objects to the clipboard with a base point you pick. |
| <img src="images/icons/copy_clip.svg" width="20" alt=""> | `COPYCLIP` | `CC` | Copies selected drawing objects into the operating system clipboard buffer (DWG vector + image). |
| <img src="images/icons/layers/copytolayer.svg" width="20" alt=""> | `COPYTOLAYER` | — | Copies selected objects to another layer. |
|  | `COUNT` | — | Modern interactive Count palette that counts instances of blocks, highlights duplicates, and inserts live schedule tables. |
|  | `COUNTAREA` | — | Count palette: counts objects by enclosed area. |
|  | `COUNTCLOSE` | — | Closes the Count palette. |
|  | `COUNTFIELD` | — | Inserts a field showing the count result. |
|  | `COUNTLIST` | — | Opens the Count palette, which counts block references in the drawing. |
|  | `COUNTLISTCLOSE` | — | Closes the Count list. |
|  | `COUNTTABLE` | — | Inserts a table of the count results. |
| <img src="images/icons/constrain/center_point.svg" width="20" alt=""> | `CPCONSTRAINT` | — | Constrains a point to the centre of an arc or circle. |
|  | `CREATESKETCH` | — | Open and close a sketch: a drawing plane, a square-on view and snapping, held together until the profile is done. |
|  | `CTAB` | — | Sets or shows the current layout tab. |
|  | `CTABLESTYLE` | `CT` | Dispatched commands that the alias file names (#2452). |
|  | `CUI` | — | Customizes User Interface: edits ribbons, toolbars, mouse buttons, keyboard shortcuts, and double-click actions. |
|  | `CUIEXPORT` | — | Exports your customisation (ribbon, shortcuts, menus) to a file. |
|  | `CUIIMPORT` | — | Imports customisation from a file. |
|  | `CUILOAD` | — | Loads a customization (CUI) file. |
| <img src="images/icons/cut.svg" width="20" alt=""> | `CUTCLIP` | `CX` | Copies selected entities to clipboard and immediately erases them from drawing. |
| <img src="images/icons/cylinder3d.svg" width="20" alt=""> | `CYLINDER` | `CYL` | Creates a 3D solid cylinder primitive. |

## D

| | Command | Aliases | What it does |
|---|---|---|---|
|  | `-DATAEXTRACTION` | — | -DATAEXTRACTION: run a saved extraction from the command line. |
|  | `DATAEXTRACTION` | `DX` | Extracts geometric data, block attribute values, and drawing metadata into a dynamic table or external spreadsheet file. |
|  | `DATALINK` | `DL` | Links a table to an external spreadsheet (.xlsx) or CSV file, so the table can be updated from it. |
| <img src="images/icons/sync.svg" width="20" alt=""> | `DATALINKUPDATE` | `DLU` | Updates a table from its linked spreadsheet, or writes the table back to it. |
|  | `DBLIST` | — | List data for every entity in the drawing (LIST over the whole database rather than the current selection). |
| <img src="images/icons/dim_aligned.svg" width="20" alt=""> | `DCALIGNED` | — | Applies an aligned distance constraint. |
| <img src="images/icons/dim_angular.svg" width="20" alt=""> | `DCANGULAR` | — | Applies an angular constraint. |
| <img src="images/icons/constrain/convert.svg" width="20" alt=""> | `DCCONVERT` | — | Converts a dimension into a dimensional constraint. |
| <img src="images/icons/dim_diameter.svg" width="20" alt=""> | `DCDIAMETER` | — | Applies a diameter constraint to a circle or arc. |
|  | `DCDISPLAY` | — | Shows or hides the dimensional constraints of the selected objects. |
|  | `DCFORM` | — | Parametric: switches a dimensional constraint between annotational and dynamic form. |
|  | `DCHIDE` | — | Parametric: hides selected dimensional constraints. |
| <img src="images/icons/constrain/hide_all.svg" width="20" alt=""> | `DCHIDEALL` | — | Parametric: hides all dimensional constraints. |
| <img src="images/icons/constrain/distance_x.svg" width="20" alt=""> | `DCHORIZONTAL` | — | Applies a horizontal distance constraint. |
| <img src="images/icons/dim_linear.svg" width="20" alt=""> | `DCLINEAR` | — | Parametric: linear dimensional constraint. |
| <img src="images/icons/constrain/distance.svg" width="20" alt=""> | `DCONSTRAINT` | — | Applies a distance constraint between two points. |
| <img src="images/icons/dim_radius.svg" width="20" alt=""> | `DCRADIUS` | — | Applies a radius constraint to a circle or arc. |
|  | `DCSHOW` | — | Parametric: shows selected dimensional constraints. |
| <img src="images/icons/constrain/show_all.svg" width="20" alt=""> | `DCSHOWALL` | — | Parametric: shows all dimensional constraints. |
| <img src="images/icons/constrain/distance_y.svg" width="20" alt=""> | `DCVERTICAL` | — | Applies a vertical distance constraint. |
| <img src="images/icons/color_palette.svg" width="20" alt=""> | `DDCOLOR` | — | Opens the colour selection dialog. |
| <img src="images/icons/ddedit.svg" width="20" alt=""> | `DDEDIT` | `DE`, `ED` | Edits text, multiline text, attribute definitions and dimension text. |
|  | `DDPTYPE` | — | Opens the point style dialog (alias of PTYPE). |
| <img src="images/icons/options_tool.svg" width="20" alt=""> | `DDUNITS` | — | Opens the drawing units dialog. |
| <img src="images/icons/constrain/delete.svg" width="20" alt=""> | `DELCONSTRAINT` | — | Removes all constraints from the selected objects. |
| <img src="images/icons/blocks/select_objects.svg" width="20" alt=""> | `DESELALL` | — | Clears the selection. |
| <img src="images/icons/blocks/select_objects.svg" width="20" alt=""> | `DESELECT` | `DE` | Clears the current object selection set. |
|  | `DGNADJUST` | — | Adjusts fade, contrast and monochrome of a DGN underlay. |
|  | `-DGNATTACH` | — | Command-line (no dialog) form of `DGNATTACH`. |
|  | `DGNATTACH` | — | Attaches a DGN file as an underlay. |
|  | `DGNCLIP` | — | Clips a DGN underlay. |
| <img src="images/icons/cui_import.svg" width="20" alt=""> | `-DGNIMPORT` | — | Command-line (no dialog) form of `DGNIMPORT`. |
| <img src="images/icons/cui_import.svg" width="20" alt=""> | `DGNIMPORT` | — | Imports a DGN file as drawing objects. |
|  | `DIM` | — | Creates dimensions of any kind from one command; the type follows the object you pick. |
|  | `DIMALIGNED` | `DAL` | Creates a linear dimension parallel to the angle of the specified extension points. |
|  | `DIMANGULAR` | `DAN` | Measures and displays the angle between two selected lines, vertices, or circle sectors. |
|  | `DIMARC` | — | Measures and displays the arc length of an arc segment or polyline arc. |
|  | `DIMBASELINE` | `DBA` | Creates a series of stacked dimensions that start from a common baseline extension line. |
| <img src="images/icons/dim_break.svg" width="20" alt=""> | `DIMBREAK` | `DBR` | Breaks or restores dimension lines and extension lines where they cross other dimensions or geometry. |
| <img src="images/icons/line.svg" width="20" alt=""> | `DIMCENTER` | `DCE` | Draws a centre mark or centre lines on a circle or arc. |
| <img src="images/icons/constrain/distance.svg" width="20" alt=""> | `DIMCONSTRAINT` | — | Parametric: applies a dimensional constraint (type chosen by option). |
|  | `DIMCONTINUE` | `DCO` | Creates a chained dimension that continues from the second extension line of the previous dimension. |
|  | `DIMDIAMETER` | `DDI` | Creates a diameter dimension for a circle or arc with the diameter symbol (Ø). |
|  | `DIMDISASSOCIATE` | — | Removes association between dimensions and their geometry. |
| <img src="images/icons/dim_edit.svg" width="20" alt=""> | `DIMEDIT` | `DED` | Edits dimension text, rotation angle, and oblique extension line angles. |
| <img src="images/icons/find.svg" width="20" alt=""> | `-DIMINSPECT` | — | Command-line (no dialog) form of `DIMINSPECT`. |
| <img src="images/icons/find.svg" width="20" alt=""> | `DIMINSPECT` | — | Adds or removes an inspection frame on a dimension. |
|  | `DIMJOG` | — | Adds a jog to a radius dimension. |
|  | `DIMJOGGED` | `DJO`, `JOG` | Creates a jogged radius dimension for large arcs whose centre is off the sheet. |
| <img src="images/icons/dim_jog.svg" width="20" alt=""> | `DIMJOGLINE` | `DJL` | Adds a jog line to a linear dimension. |
|  | `DIMLINEAR` | `DLI` | Creates a horizontal or vertical linear dimension. |
| <img src="images/icons/dim_ordinate.svg" width="20" alt=""> | `DIMORDINATE` | `DOR` | Creates ordinate dimensions showing X or Y coordinate distances from an established datum origin point. |
| <img src="images/icons/dim_style.svg" width="20" alt=""> | `DIMOVERRIDE` | — | Clears or applies temporary overrides to system variables for selected dimensions without modifying the style. |
|  | `DIMRADIUS` | `DRA` | Creates a radius dimension for a circle or arc with an optional center mark. |
| <img src="images/icons/sync.svg" width="20" alt=""> | `DIMREASSOCIATE` | — | Associates or reassociates selected dimensions to geometry points so they update automatically when geometry changes. |
| <img src="images/icons/dim_space.svg" width="20" alt=""> | `DIMSPACE` | `DSPACE` | Adjusts the spacing between parallel dimensions or aligns them cleanly. |
| <img src="images/icons/dim_style.svg" width="20" alt=""> | `-DIMSTYLE` | — | Command-line (no dialog) form of `DIMSTYLE`. |
| <img src="images/icons/dim_style.svg" width="20" alt=""> | `DIMSTYLE` | `D`, `DDIM` | Opens the Dimension Style Manager to create, modify, compare, and set active dimension styles. |
|  | `DIMTED` | — | Moves or rotates the text of a dimension (alias of DIMTEDIT). |
|  | `DIMTEDIT` | — | Moves or rotates the text of a dimension. |
|  | `DIST` | `DI` | Measures the distance, angle, and delta X/Y/Z coordinate offsets between two points. |
| <img src="images/icons/divide.svg" width="20" alt=""> | `DIVIDE` | `DIV` | Places evenly spaced point objects or blocks along the length of an entity. |
| <img src="images/icons/donate.svg" width="20" alt=""> | `DONATE` | — | Opens the page where you can support the project. |
| <img src="images/icons/donut.svg" width="20" alt=""> | `DONUT` | `DO` | Draws a filled circle or solid wide ring by specifying inside and outside diameters. |
| <img src="images/icons/modify_draworder.svg" width="20" alt=""> | `DRAWORDER` | `DR` | Changes the visual display and plotting order of overlapping objects (Bring to Front, Send to Back, Above, Under). |
|  | `DSETTINGS` | `DS` | Opens Drafting Settings: snap and grid, polar tracking, object snaps, dynamic input and more. |
|  | `DVIEW` | `DV` | Dynamic view: camera/target, distance, clipping and perspective. |
|  | `DWFADJUST` | — | Adjusts a DWF underlay. |
|  | `-DWFATTACH` | — | Command-line (no dialog) form of `DWFATTACH`. |
|  | `DWFATTACH` | — | Attaches a DWF file as an underlay. |
|  | `DWFCLIP` | — | Clips a DWF underlay. |
|  | `DWGPROP` | — | Same as `DWGPROPS`. |
|  | `DWGPROPS` | — | Sets and displays file properties (Title, Subject, Author, Keywords, Custom fields) of the current drawing. |
| <img src="images/icons/options_tool.svg" width="20" alt=""> | `DWGUNITS` | — | Change what one drawing unit measures, and convert the model to match. |
|  | `DXEVAL` | — | Evaluates data-extraction fields. |

## E

| | Command | Aliases | What it does |
|---|---|---|---|
|  | `EATTEXT` | — | Same as `DATAEXTRACTION`. |
| <img src="images/icons/constrain/equal.svg" width="20" alt=""> | `ECONSTRAINT` | — | Applies an equal constraint: two lines get the same length, or two arcs the same radius. |
| <img src="images/icons/constrain/equal_distance.svg" width="20" alt=""> | `EDCONSTRAINT` | — | Applies an equal-distance constraint. |
|  | `EDGE` | — | Changes the visibility of 3D face edges. |
| <img src="images/icons/ellipse.svg" width="20" alt=""> | `ELLIPSE` | `EL` | Creates an ellipse or an elliptical arc using major and minor axes. |
| <img src="images/icons/erase.svg" width="20" alt=""> | `ERASE` | `E` | Removes selected objects from a drawing. |
|  | `ERSTATE` | — | Shows the state of the External References palette. |
|  | `ETRANSMIT` | `ZIP` | Packages a drawing and all its associated external references, fonts, plot styles (CTB), and images into a single zip file. |
|  | `EXIT` | — | Exits the application window after confirming unsaved changes. |
|  | `EXPLMODE` | — | Sets whether non-uniformly scaled blocks can be exploded. |
| <img src="images/icons/explode.svg" width="20" alt=""> | `EXPLODE` | `X` | Breaks a compound object (block, polyline, hatch, dimension, table) into its component elements. |
|  | `EXPORT` | `EXP` | Exports the drawing or the selected objects to another file format. |
|  | `EXPORTPDF` | `EPDF` | Exports the drawing or the current layout to PDF. |
|  | `EXPORTSTEP` | — | Exports solids to a STEP file. |
|  | `EXPORTSTL` | — | Exports solids as an STL mesh file. |
|  | `EXPORTSVG` | — | The same direct export, but the save dialog proposes the SVG device's defaults (`stem.svg`). |
| <img src="images/icons/extend.svg" width="20" alt=""> | `EXTEND` | `EX` | Extends objects to meet the boundary edges of other objects. |
| <img src="images/icons/blocks/insert.svg" width="20" alt=""> | `EXTERNALREFERENCES` | `ER` | Opens the External References palette. |
| <img src="images/icons/blocks/insert.svg" width="20" alt=""> | `EXTERNALREFERENCESCLOSE` | — | Closes the External References palette. |
|  | `EXTRIM` | — | Express Tool that trims all intersecting geometry inside or outside a specified boundary polygon in one click. |
| <img src="images/icons/model/extrude.svg" width="20" alt=""> | `EXTRUDE` | `EXT` | Extrudes 2D closed boundaries or curves along a normal or direction path to create 3D solids or surfaces. |

## F

| | Command | Aliases | What it does |
|---|---|---|---|
|  | `FBXEXPORT` | — | Export 3D meshes to FBX for visualisation tools. |
| <img src="images/icons/text.svg" width="20" alt=""> | `FIELD` | — | Inserts dynamic text with a field that updates automatically as object properties or drawing metadata change. |
|  | `FIELDEVAL` | — | Evaluates and refreshes fields in the drawing. |
|  | `FILEASSOC` | — | Registers the app as the handler of DWG/DXF files. |
|  | `FILETAB` | — | Shows or hides the drawing tabs above the drawing area. |
| <img src="images/icons/fillet.svg" width="20" alt=""> | `FILLET` | `F` | Rounds or fillets the edges of two intersecting objects with a specified radius. |
|  | `FILLETEDGE` | — | Rounds selected edges of a 3D solid. |
|  | `FILTER` | `FI` | Opens the Object Selection Filter dialog to build complex multi-criteria boolean search filters. |
| <img src="images/icons/find.svg" width="20" alt=""> | `FIND` | — | Finds and replaces text across single-line text, MText, block attributes, dimension annotations, and table cells. |
|  | `FINDNONPURGEABLE` | — | Lists the named items PURGE cannot remove, and what still uses them. |
|  | `FINISHSKETCH` | — | Ends a sketch started with CREATESKETCH. |
| <img src="images/icons/spline.svg" width="20" alt=""> | `FITSPLINE` | — | Same as `SPLINEFIT`. |
| <img src="images/icons/model/flatshot.svg" width="20" alt=""> | `FLATSHOT` | `FSHOT` | Creates a 2D flattened vector representation of all 3D solids based on the current viewing perspective. |
| <img src="images/icons/model/flatshot.svg" width="20" alt=""> | `FLATTEN` | — | Converts 3D geometry and rogue non-zero Z elevations into 2D flat projections on the current UCS plane. |
|  | `FRAMES0` | — | Sets frame display of images/underlays: off. |
|  | `FRAMES1` | — | Frames on, not plotted. |
|  | `FRAMES2` | — | Frames on and plotted. |
|  | `FRAMES3` | — | Frame display: mixed state (shown, never chosen). |
|  | `FROM` | — | Object snap: offset from a reference point. |
| <img src="images/icons/constrain/fixed.svg" width="20" alt=""> | `FXCONSTRAINT` | — | Fixes a point or object in place. |

## G

| | Command | Aliases | What it does |
|---|---|---|---|
| <img src="images/icons/constrain/coincident.svg" width="20" alt=""> | `GCCOINCIDENT` | — | Applies a coincident constraint: two points stay together. |
| <img src="images/icons/constrain/colinear.svg" width="20" alt=""> | `GCCOLLINEAR` | — | Makes two lines lie on the same infinite line. |
| <img src="images/icons/constrain/concentric.svg" width="20" alt=""> | `GCCONCENTRIC` | — | Makes two arcs, circles or ellipses share a centre. |
| <img src="images/icons/constrain/equal.svg" width="20" alt=""> | `GCEQUAL` | — | Makes two lines the same length, or two arcs the same radius. |
| <img src="images/icons/constrain/fixed.svg" width="20" alt=""> | `GCFIX` | — | Fixes a point or object in place. |
|  | `GCHIDE` | — | Parametric: hides geometric constraint bars on selected objects. |
| <img src="images/icons/constrain/hide_all.svg" width="20" alt=""> | `GCHIDEALL` | — | Parametric: hides all geometric constraint bars. |
| <img src="images/icons/constrain/horizontal.svg" width="20" alt=""> | `GCHORIZONTAL` | — | Makes a line or two points horizontal in the current coordinate system. |
| <img src="images/icons/constrain/parallel.svg" width="20" alt=""> | `GCPARALLEL` | — | Makes two lines parallel. |
| <img src="images/icons/constrain/perpendicular.svg" width="20" alt=""> | `GCPERPENDICULAR` | — | Makes two lines perpendicular. |
|  | `GCRESET` | — | Parametric: removes constraints from the selected objects. |
|  | `GCSHOW` | — | Parametric: shows geometric constraint bars on selected objects. |
| <img src="images/icons/constrain/show_all.svg" width="20" alt=""> | `GCSHOWALL` | — | Parametric: shows all geometric constraint bars. |
| <img src="images/icons/constrain/smooth.svg" width="20" alt=""> | `GCSMOOTH` | — | Joins a spline smoothly (curvature-continuous) to another curve. |
| <img src="images/icons/constrain/symmetric.svg" width="20" alt=""> | `GCSYMMETRIC` | — | Makes two objects or points symmetric about a line. |
| <img src="images/icons/constrain/tangent.svg" width="20" alt=""> | `GCTANGENT` | — | Makes a curve tangent to another. |
| <img src="images/icons/constrain/vertical.svg" width="20" alt=""> | `GCVERTICAL` | — | Makes a line or two points vertical in the current coordinate system. |
|  | `GEOGRAPHICLOCATION` | — | Assigns real-world GIS coordinates and loads live aerial satellite maps directly under your CAD geometry. |
|  | `GEOMCONSTRAINT` | — | Parametric: applies a geometric constraint (type chosen by option). |
|  | `GRADIENT` | `GD` | Fills an enclosed boundary with a two-color or one-color smooth gradient shading. |
|  | `GRAPHICATTRIBUTES` | — | Opens the graphic attributes settings. |
|  | `GRID` | — | Drafting aids — same toggles the status-bar pills drive, also reachable by name from the command line. |
| <img src="images/icons/group.svg" width="20" alt=""> | `GROUP` | `G` | Creates a named or unnamed group from the selected objects. |

## H

| | Command | Aliases | What it does |
|---|---|---|---|
|  | `HATCH` | `H`, `BH` | Fills an enclosed area or selected objects with a hatch pattern, solid color fill, or gradient. |
| <img src="images/icons/modify_hatchedit.svg" width="20" alt=""> | `HATCHEDIT` | `HE` | Modifies an existing hatch pattern, angle, scale, origin point, or boundary associativity. |
|  | `HATCHTOBACK` | `HB` | Sends all hatch objects behind all other drawing geometry automatically. |
| <img src="images/icons/helix.svg" width="20" alt=""> | `HELIX` | — | Creates a 2D spiral or 3D spring/helix curve. |
| <img src="images/icons/ui/help.svg" width="20" alt=""> | `HELP` | — | Opens documentation or help viewer. |
| <img src="images/icons/hidden.svg" width="20" alt=""> | `HIDE` | `HI` | Shows the active viewport with hidden lines removed. |
|  | `HIDEOBJECTS` | — | Hides the selected objects temporarily; `UNISOLATEOBJECTS` shows them again. |
|  | `HORIZONTAL` | — | Arranges the open drawing windows one above the other. |
| <img src="images/icons/ui/arrow_long_right.svg" width="20" alt=""> | `-HYPERLINK` | — | Command-line (no dialog) form of `HYPERLINK`. |
| <img src="images/icons/ui/arrow_long_right.svg" width="20" alt=""> | `HYPERLINK` | — | Attaches a link to a web page or file to the selected objects. |
|  | `HYPERLINKBASE` | — | Sets the base path for relative hyperlinks. |
|  | `HYPERLINKOPTIONS` | — | Sets hyperlink cursor and tooltip display. |

## I

| | Command | Aliases | What it does |
|---|---|---|---|
|  | `ID` | `ID` | Displays the precise World Coordinate System (X, Y, Z) coordinates of a selected point. |
|  | `IM` | — | Same as `IMAGE`. |
|  | `IMAGE` | — | Attaches or manages raster images (alias of IMAGEATTACH). |
|  | `-IMAGEADJUST` | — | Command-line (no dialog) form of `IMAGEADJUST`. |
|  | `IMAGEADJUST` | `IAD` | IMAGEADJUST: chosen images (pickfirst first), then the dialog. |
|  | `IMAGEATTACH` | `IAT` | Attaches a raster image as a reference. |
|  | `IMAGECLIP` | `ICL` | Clips an image to a boundary. |
|  | `IMAGEEMBED` | — | Embeds an attached image in the drawing. |
|  | `IMPORT` | — | Imports a file of another format into the drawing. |
|  | `IMPORTOBJ` | — | Imports a polygon mesh from an OBJ file. |
|  | `INSBASE` | — | Sets the drawing insertion base point (alias of BASE). |
|  | `-INSERT` | — | Command-line (no dialog) form of `INSERT`. |
|  | `INSERT` | `I` | Inserts a named block or drawing file into the current drawing via the Blocks palette or classic dialog. |
| <img src="images/icons/paste.svg" width="20" alt=""> | `INSERTOBJ` | `IO` | Inserts an embedded or linked OLE object. |
|  | `INSNAME` | — | Sets the default block name for INSERT. |
| <img src="images/icons/model/interfere.svg" width="20" alt=""> | `INTERFERE` | `INF` | Clash detection between structural and mechanical parts. |
| <img src="images/icons/model/intersect.svg" width="20" alt=""> | `INTERSECT` | `IN` | Creates a composite solid, surface, or region from the intersecting volume of two or more overlapping entities. |
|  | `ISAVEBAK` | — | Dispatched all along, but absent from the registry, so command-line completion never offered them. |
|  | `ISODRAFT` | — | Enable or disable isometric drafting. |
|  | `ISOLATEOBJECTS` | — | Hide every object except the current selection. |
|  | `ISOPLANE` | — | Cycle the isometric drafting axis pair (F5). |

## J

| | Command | Aliases | What it does |
|---|---|---|---|
| <img src="images/icons/modify_join.svg" width="20" alt=""> | `JOIN` | `J` | Combines collinear lines, arcs, polylines, and splines into a single unified object. |
| <img src="images/icons/mt_align_justify.svg" width="20" alt=""> | `JUSTIFYTEXT` | — | Changes the justification point of text without moving the text. |

## L

| | Command | Aliases | What it does |
|---|---|---|---|
| <img src="images/icons/landxml.svg" width="20" alt=""> | `LANDXMLIMPORT` | — | Reads the coordinate text content (northing easting elevation) → Point at (easting, northing, elev). |
| <img src="images/icons/layers/panel.svg" width="20" alt=""> | `LAS` | — | Attaches a LAS point cloud. |
| <img src="images/icons/layers/laycur.svg" width="20" alt=""> | `LAYCUR` | — | Changes the layer property of selected objects to the currently active layer. |
| <img src="images/icons/layers/panel.svg" width="20" alt=""> | `LAYDEL` | — | Deletes an un-purgeable layer and all objects residing on it, even if referenced in blocks. |
| <img src="images/icons/layers/panel.svg" width="20" alt=""> | `-LAYER` | — | Script forms of the table commands. |
| <img src="images/icons/layers/panel.svg" width="20" alt=""> | `LAYER` | `LA`, `LAYERS` | Opens the Layer Properties Manager palette to manage layer colors, linetypes, lineweights, transparency, and viewport overrides. |
| <img src="images/icons/layers/panel.svg" width="20" alt=""> | `LAYERS` | `LA` | Same as `LAYER`. |
| <img src="images/icons/layers/panel.svg" width="20" alt=""> | `LAYERSTATE` | — | Opens the Layer States Manager: save, restore and share layer settings. |
| <img src="images/icons/layers/layfrz.svg" width="20" alt=""> | `LAYFRZ` | — | Freezes the layers of selected objects, suppressing them from regenerating and improving performance. |
| <img src="images/icons/layers/layiso.svg" width="20" alt=""> | `LAYISO` | — | Isolates the layers of selected objects by turning off, freezing, or locking/fading all other layers in the drawing. |
| <img src="images/icons/layers/laylck.svg" width="20" alt=""> | `LAYLCK` | — | Locks the layer of a selected object. |
| <img src="images/icons/layers/laymatch.svg" width="20" alt=""> | `LAYMATCH` | — | Moves selected objects to the layer of an object you pick. |
| <img src="images/icons/layers/laymatch.svg" width="20" alt=""> | `LAYMCH` | — | Changes the layer of selected objects to match the layer of a destination object. |
| <img src="images/icons/layers/laymcur.svg" width="20" alt=""> | `LAYMCUR` | — | Makes the layer of a selected object the current layer. |
| <img src="images/icons/layers/panel.svg" width="20" alt=""> | `LAYMRG` | — | Merges all objects on selected layers into a single target layer and automatically deletes the source layers. |
| <img src="images/icons/layers/layoff.svg" width="20" alt=""> | `LAYOFF` | — | Turns off the layer of any object you click directly in the viewport. |
| <img src="images/icons/layers/layon.svg" width="20" alt=""> | `LAYON` | — | Turns on all layers in the drawing. |
| <img src="images/icons/layout_tabs.svg" width="20" alt=""> | `-LAYOUT` | — | Command-line (no dialog) form of `LAYOUT`. |
| <img src="images/icons/layout_tabs.svg" width="20" alt=""> | `LAYOUTMANAGER` | — | Opens the layout manager. |
| <img src="images/icons/layout_tabs.svg" width="20" alt=""> | `LAYOUTPANEL` | — | Toggles visibility of Paper Space layout management panel. |
|  | `LAYOUTTAB` | — | Toggles display of bottom layout tab strip. |
| <img src="images/icons/layers/laythw.svg" width="20" alt=""> | `LAYTHW` | — | Thaws all frozen layers in the drawing. |
| <img src="images/icons/layers/panel.svg" width="20" alt=""> | `LAYTRANS` | — | Translates layer names and standards in the current drawing to match another company or AIA layer standard file. |
| <img src="images/icons/layers/layulk.svg" width="20" alt=""> | `LAYULK` | — | Unlocks the layer of a selected object. |
| <img src="images/icons/layers/layuniso.svg" width="20" alt=""> | `LAYUNISO` | — | Restores all layers that were turned off, frozen, or locked by the most recent LAYISO command. |
| <img src="images/icons/layers/laywalk.svg" width="20" alt=""> | `LAYWALK` | — | Opens an interactive layer inspector dialog to quickly walk through and view objects on individual layers. |
| <img src="images/icons/constrain/colinear.svg" width="20" alt=""> | `LCONSTRAINT` | — | Same as `GCCOLLINEAR`. |
| <img src="images/icons/leader.svg" width="20" alt=""> | `LEADER` | `LEAD` | Draws a leader line with an annotation. |
| <img src="images/icons/modify_lengthen.svg" width="20" alt=""> | `LENGTHEN` | `LEN` | Changes the length of objects and the included angle of arcs. |
|  | `LIMITS` | — | Sets the drawing limits that grid display and limit checking use. |
| <img src="images/icons/line.svg" width="20" alt=""> | `LINE` | `L` | Creates a series of contiguous straight 2D or 3D line segments. |
| <img src="images/icons/bylayer.svg" width="20" alt=""> | `LINETYPE` | `LT` | Opens the Linetype Manager: load linetypes and set the current one and the scale. |
|  | `LIST` | `LI` | Displays complete database property data for selected objects in the OCS text window (also alias LS). |
| <img src="images/icons/layers/panel.svg" width="20" alt=""> | `LMAN` | — | Same as `LAYERSTATE`. |
| <img src="images/icons/model/loft.svg" width="20" alt=""> | `LOFT` | — | Creates a 3D solid or surface in the space between several cross- section profiles. |
|  | `LOGFILEOFF` | — | Stops writing the command line to the log file and shows where the file is. |
|  | `LOGFILEON` | — | Writes everything the command line shows to a log file in LOGFILEPATH, one file per session. |

## M

| | Command | Aliases | What it does |
|---|---|---|---|
|  | `M2P` | — | Object snap: midpoint between two points. |
| <img src="images/icons/area.svg" width="20" alt=""> | `MASSPROP` | — | Calculates the mass, volume, bounding box, center of gravity (centroid), and moments of inertia for 3D solids or regions. |
| <img src="images/icons/match_prop.svg" width="20" alt=""> | `MATCHPROP` | `MA` | Applies the properties (layer, color, linetype, text style, dimension style) of a selected source object to other target objects. |
| <img src="images/icons/measure.svg" width="20" alt=""> | `MEASURE` | `ME` | Places point objects or blocks at specified distance intervals along an entity. |
|  | `MEASUREANGLE` | — | Measures an angle (MEASUREGEOM option). |
| <img src="images/icons/line.svg" width="20" alt=""> | `MEASUREGEOM` | `MEA` | Interactive measurement suite with Quick Mode to display dimensions, distances, and angles dynamically as cursor hovers. |
|  | `MEASURERADIUS` | — | Measures a radius (MEASUREGEOM option). |
| <img src="images/icons/blocks/insert.svg" width="20" alt=""> | `MINSERT` | — | Inserts a block as a rectangular array in a single reference. |
| <img src="images/icons/mirror.svg" width="20" alt=""> | `MIRROR` | `MI` | Creates a mirrored duplicate of selected objects across a 2-point reflection axis. |
| <img src="images/icons/mirror.svg" width="20" alt=""> | `MIRROR3D` | — | Same as `3DMIRROR`. |
| <img src="images/icons/mleader.svg" width="20" alt=""> | `MLEADER` | `MLD` | Creates a multileader object connecting text or block callouts to geometry with an arrow and landing. |
|  | `MLEADERALIGN` | `MLA` | Lines up selected multileaders along a line. |
|  | `MLEADERCOLLECT` | `MLC` | Gathers several block-content multileaders into one leader. |
|  | `MLEADEREDIT` | `MLE` | Adds leader lines to or removes leader lines from an existing multileader object. |
| <img src="images/icons/mleader.svg" width="20" alt=""> | `MLEADERSTYLE` | `MLS` | Opens the Multileader Style manager. |
|  | `MLEDIT` | — | Edits multiline intersections, corners and vertices. |
|  | `MLINE` | `ML` | Draws multiple parallel lines at once, following a multiline style. |
| <img src="images/icons/mleader.svg" width="20" alt=""> | `MLSTYLE` | — | Opens the Multiline Style manager. |
| <img src="images/icons/move.svg" width="20" alt=""> | `MOVE` | `M` | Moves selected objects a specified distance in a specified direction. |
| <img src="images/icons/constrain/midpoint.svg" width="20" alt=""> | `MPCONSTRAINT` | — | Constrains a point to the midpoint of a line or arc. |
|  | `MSOLESCALE` | — | Sets the scale of OLE objects pasted in model space. |
| <img src="images/icons/viewport.svg" width="20" alt=""> | `MSPACE` | `MS` | Switches from paper space to model space through a layout viewport. |
| <img src="images/icons/mtext.svg" width="20" alt=""> | `MTEXT` | `T`, `MT` | Creates a multiline text object with full paragraph formatting, columns, bullets, and fractions (also alias T). |
|  | `MTP` | — | Object snap: midpoint between two points (alias of M2P). |
|  | `MULTIPLE` | — | Repeats the next specified command automatically without needing to press Spacebar or Enter between repetitions. |
| <img src="images/icons/multipoint.svg" width="20" alt=""> | `MULTIPOINT` | — | Draws several points without leaving the command. |
| <img src="images/icons/viewport.svg" width="20" alt=""> | `MVIEW` | `MV` | Creates and controls rectangular, polygonal, or object-based layout viewports in Paper Space. |
| <img src="images/icons/viewport.svg" width="20" alt=""> | `MVSETUP` | — | Sheet border in model space, viewports on a layout. |

## N

| | Command | Aliases | What it does |
|---|---|---|---|
|  | `NAVVCUBE` | `CUBE` | Shows or hides the ViewCube. |
| <img src="images/icons/modify_ncopy.svg" width="20" alt=""> | `NCOPY` | — | Copies nested objects out of an Xref, DWF, DGN, or Block directly into the current drawing without exploding. |
| <img src="images/icons/modify_ncopy.svg" width="20" alt=""> | `NCOPYALL` | — | Copies nested objects from xrefs/blocks into the current drawing. |
|  | `NEW` | — | Creates a new drawing document from default template. |
| <img src="images/icons/sheetset.svg" width="20" alt=""> | `NEWSHEETSET` | — | Creates a new sheet set. |
| <img src="images/icons/constrain/normal.svg" width="20" alt=""> | `NRCONSTRAINT` | — | Constrains a line to stay normal to a curve. |

## O

| | Command | Aliases | What it does |
|---|---|---|---|
| <img src="images/icons/add_scale.svg" width="20" alt=""> | `OBJECTSCALE` | — | Adds annotation scales to, or removes them from, annotative objects. |
|  | `OBJIMPORT` | — | Imports a polygon mesh from an OBJ file. |
| <img src="images/icons/constrain/point_on_curve.svg" width="20" alt=""> | `OCCONSTRAINT` | — | Constrains a point to lie on a curve. |
| <img src="images/icons/offset.svg" width="20" alt=""> | `OFFSET` | `O` | Creates concentric circles, parallel lines, and parallel curves at a designated offset distance. |
|  | `OLEFRAME` | — | Controls whether frames around OLE objects show and plot. |
|  | `OLEHIDE` | — | Controls in which spaces OLE objects show. |
|  | `OLELINKS` | — | Updates, changes or breaks the links of OLE objects. |
|  | `OLEQUALITY` | — | Sets the plot quality of OLE objects. |
|  | `OLESTARTUP` | — | Sets whether OLE source apps start for plotting. |
|  | `OOPS` | — | Restores objects erased by the most recent ERASE command without undoing other subsequent drawing commands. |
|  | `OP` | — | Same as `OPTIONS`. |
|  | `OPEN` | — | Opens an existing DXF/DWG file from storage. |
| <img src="images/icons/sheetset.svg" width="20" alt=""> | `OPENSHEETSET` | — | Opens a sheet set file. |
| <img src="images/icons/options_tool.svg" width="20" alt=""> | `OPTIONS` | — | Opens the comprehensive OCS Options dialog to configure file paths, display colors, crosshair size, open/save defaults, and plotting. |
| <img src="images/icons/ortho.svg" width="20" alt=""> | `ORTHO` | — | Turns Ortho mode on or off: the cursor moves only horizontally or vertically. |
|  | `OSNAP` | `OS` | OSNAP opens it on the Object Snap tab. |
| <img src="images/icons/overkill.svg" width="20" alt=""> | `-OVERKILL` | — | Command-line (no dialog) form of `OVERKILL`. |
| <img src="images/icons/overkill.svg" width="20" alt=""> | `OVERKILL` | — | Removes duplicate or overlapping lines, arcs, and polylines, and combines partially overlapping or collinear segments. |

## P

| | Command | Aliases | What it does |
|---|---|---|---|
| <img src="images/icons/pagesetup.svg" width="20" alt=""> | `PAGESETUP` | — | Configures paper sheet sizes, plot device drivers, CTB/STB pen tables, and orientation for each layout. |
| <img src="images/icons/pan.svg" width="20" alt=""> | `PAN` | `P` | Shifts the display view without changing the magnification level. |
|  | `PAPERUPDATE` | — | Updates paper size in the current layout. |
| <img src="images/icons/constrain/parameters.svg" width="20" alt=""> | `-PARAMETERS` | — | Command-line (no dialog) form of `PARAMETERS`. |
| <img src="images/icons/constrain/parameters.svg" width="20" alt=""> | `PARAMETERS` | — | Opens the Parameters Manager, where named constraint values and expressions are edited. |
| <img src="images/icons/constrain/parameters.svg" width="20" alt=""> | `PARAMETERSCLOSE` | — | Closes the Parameters Manager. |
|  | `PASTE` | — | Pastes clipboard geometry into drawing at active cursor coordinate. |
|  | `PASTEBLOCK` | — | Pastes copied entities grouped as an anonymous block reference (*A###). |
|  | `PASTECLIP` | `PC` | Pastes clipboard contents into the active space (Model or Layout). |
|  | `PASTEORIG` | — | Pastes clipboard geometry at the exact original XYZ coordinates from which it was copied. |
|  | `PASTESPEC` | — | Pastes clipboard content in a format you choose. |
|  | `PCEXTRACTCENTERLINE` | — | Point cloud: extracts a centreline. |
|  | `PCEXTRACTCORNER` | — | Extracts a corner point from a point cloud. |
|  | `PCEXTRACTEDGE` | — | Extracts an edge line from a point cloud. |
|  | `-PCEXTRACTSECTION` | — | Command-line (no dialog) form of `PCEXTRACTSECTION`. |
|  | `PCEXTRACTSECTION` | — | Extracts the section of a point cloud on a plane as lines. |
| <img src="images/icons/constrain/parallel.svg" width="20" alt=""> | `PCONSTRAINT` | — | Same as `GCPARALLEL`. |
|  | `PDFADJUST` | — | Adjusts the fade, contrast and monochrome display of a PDF underlay. |
|  | `-PDFATTACH` | — | Command-line (no dialog) form of `PDFATTACH`. |
|  | `PDFATTACH` | — | Attaches a PDF page as an underlay. |
|  | `PDFCLIP` | — | Clips a PDF underlay to a boundary. |
|  | `-PDFIMPORT` | — | Command-line (no dialog) form of `PDFIMPORT`. |
|  | `PDFIMPORT` | — | Imports vector geometry, TrueType text fonts, and raster images from a vector PDF file directly into OCS DWG entities. |
| <img src="images/icons/text.svg" width="20" alt=""> | `PDFSHXTEXT` | — | Recognises text in imported PDF geometry that was drawn with SHX fonts and turns it back into text objects. |
|  | `PDMODE` | — | Sets how point objects are drawn (dot, cross, circle and so on). |
|  | `PDSIZE` | — | Sets the size of point objects. |
| <img src="images/icons/modify_pedit.svg" width="20" alt=""> | `PEDIT` | `PE` | Edits 2D polylines, joined 3D polylines, and 3D polygon meshes. |
|  | `PERF` | — | Toggles rendering performance HUD (FPS, draw calls, GPU memory). |
|  | `PERSP` | — | Switches the current view between parallel and perspective projection. |
|  | `PERSPECTIVE` | — | Switches the current view between parallel and perspective projection. |
| <img src="images/icons/view_top.svg" width="20" alt=""> | `PLAN` | — | Displays an orthogonal plan view of the drawing relative to the Current UCS or World Coordinate System (WCS). |
| <img src="images/icons/polyline.svg" width="20" alt=""> | `PLINE` | `PL` | Creates a 2D polyline, a single compound object composed of joined line and arc segments with uniform or tapering width. |
|  | `-PLOT` | — | Command-line (no dialog) form of `PLOT`. |
|  | `PLOT` | — | Plots or prints the current layout or model view, or saves it as a PDF. |
|  | `PLOTOFFSET` | — | Plot preferences and the current-layout variables (commands/plotvars.rs). |
|  | `PLOTROTMODE` | — | Sets how a rotated plot is placed on the paper. |
| <img src="images/icons/pagesetup.svg" width="20" alt=""> | `PLOTSTYLE` | — | Sets the plot style of the selected objects, or of new objects. |
| <img src="images/icons/pagesetup.svg" width="20" alt=""> | `PLOTSTYLEEDITOR` | — | Opens the plot style table editor. |
| <img src="images/icons/pagesetup.svg" width="20" alt=""> | `PLOTSTYLEPANEL` | — | Opens the plot style panel. |
|  | `PLOTTRANSPARENCYOVERRIDE` | — | Controls whether plots use object transparency. |
|  | `PLOTWINDOW` | `PW` | Plots a window selected in the drawing. |
|  | `PLUGINMANAGER` | — | Opens plugin and extension management window. |
|  | `PLUGINS` | — | Shorthand alias for PLUGINMANAGER. |
| <img src="images/icons/point.svg" width="20" alt=""> | `POINT` | `PO` | Creates a single point marker object at specified XYZ coordinates. |
|  | `-POINTCLOUDATTACH` | — | Command-line (no dialog) form of `POINTCLOUDATTACH`. |
|  | `POINTCLOUDATTACH` | — | Attaches a point cloud file. |
|  | `POINTCLOUDCOLORMAP` | — | Sets how a point cloud is coloured: true colour, intensity, elevation or classification. |
|  | `POINTCLOUDCROP` | — | Crops a point cloud to a boundary. |
|  | `POINTCLOUDMANAGER` | — | The Point Cloud Manager docks on the right like External References and opens expanded. |
|  | `POINTCLOUDMANAGERCLOSE` | — | Closes the Point Cloud Manager. |
|  | `POINTCLOUDSTYLIZE` | — | Point cloud: sets the display style. |
| <img src="images/icons/xclip_remove.svg" width="20" alt=""> | `POINTCLOUDUNCROP` | — | Removes the cropping of a point cloud. |
|  | `POLAR` | — | Turns polar tracking on or off. |
|  | `POLY` | — | Same as `POLYGON`. |
|  | `POLYGON` | `POL` | Creates an equilateral closed polyline with 3 to 1024 sides. |
| <img src="images/icons/model/polysolid.svg" width="20" alt=""> | `POLYSOLID` | `PSOLID` | Creates a wall-like 3D solid from a path, width and height. |
| <img src="images/icons/model/presspull.svg" width="20" alt=""> | `PRESSPULL` | — | Dynamically pulls or presses bounded areas and faces to extrude or hollow out 3D solid geometry. |
|  | `PRINT` | — | Plots the current layout (alias of PLOT). |
| <img src="images/icons/plot.svg" width="20" alt=""> | `PRINTALL` | — | Triggers batch print sequence for all sheets in drawing. |
|  | `PRINTERS` | — | What the system reports about printing, on the command line: the default printer, every printer it lists (or why it could not), and how a plot will reach them. |
| <img src="images/icons/properties.svg" width="20" alt=""> | `PROPERTIES` | `CH`, `MO`, `PR`, `PROPS` | Opens the Properties palette (Ctrl+1) to inspect and modify all geometric and styling parameters of selected objects. |
| <img src="images/icons/pagesetup.svg" width="20" alt=""> | `-PSETUPIN` | — | Command-line (no dialog) form of `PSETUPIN`. |
| <img src="images/icons/pagesetup.svg" width="20" alt=""> | `PSETUPIN` | — | Imports a page setup from another drawing. |
| <img src="images/icons/viewport.svg" width="20" alt=""> | `PSPACE` | `PS` | Switches from a layout viewport to paper space. |
|  | `PTYPE` | — | Opens the point style dialog. |
|  | `PUBLISH` | — | Batch plots and publishes multi-sheet drawing sets to PDF, DWF, or physical plotters. |
| <img src="images/icons/purge.svg" width="20" alt=""> | `-PURGE` | — | Command-line (no dialog) form of `PURGE`. |
| <img src="images/icons/purge.svg" width="20" alt=""> | `PURGE` | `PU` | Removes unused named items (blocks, layers, linetypes, dimension styles, materials) to reduce file size. |
| <img src="images/icons/model/pyramid.svg" width="20" alt=""> | `PYR` | — | Same as `PYRAMID`. |
| <img src="images/icons/model/pyramid.svg" width="20" alt=""> | `PYRAMID` | — | Creates a solid pyramid with three to 32 sides. |

## Q

| | Command | Aliases | What it does |
|---|---|---|---|
| <img src="images/icons/constrain/perpendicular.svg" width="20" alt=""> | `QCONSTRAINT` | — | Same as `GCPERPENDICULAR`. |
| <img src="images/icons/qdim.svg" width="20" alt=""> | `QDIM` | — | Quickly creates a complete chain or baseline string of dimensions from a group of selected objects in one action. |
| <img src="images/icons/leader.svg" width="20" alt=""> | `QL` | — | Same as `QLEADER`. |
|  | `QLAYER` | `VV` | Quick layer toggle for the selected object. |
| <img src="images/icons/leader.svg" width="20" alt=""> | `QLEADER` | `LE` | Draws a leader with an annotation, with settings you can set beforehand. |
|  | `QNEW` | — | QNEW starts from the default template (Options > Files); NEW asks which template to start from (#1635). |
|  | `QPLOCATION` | — | Sets where the Quick Properties panel appears. |
|  | `QPMODE` | — | Sets Quick Properties display mode. |
|  | `QSAVE` | `QS` | Quick saves current drawing without prompting for file path. |
| <img src="images/icons/blocks/quick_select.svg" width="20" alt=""> | `QSELECT` | `QS` | Quick Select: builds a filtered selection set based on object type, color, layer, linetype, or attribute value. |
| <img src="images/icons/quickcalc/quickcalc.svg" width="20" alt=""> | `QUICKCALC` | `QC` | Opens the QuickCalc interactive scientific and geometric calculator palette (Ctrl+8). |
|  | `QUICKPRINT` | `QP` | Sends active display window directly to default printer driver. |
|  | `QUICKPROPERTIES` | — | Toggle the floating quick-properties readout. |
|  | `QUIT` | — | Same as `EXIT`. |

## R

| | Command | Aliases | What it does |
|---|---|---|---|
| <img src="images/icons/ray.svg" width="20" alt=""> | `RAY` | `RAY` | Creates a semi-infinite construction line extending infinitely in one direction from a starting point. |
|  | `RECOVER` | — | Repairs and opens a severely damaged or corrupted DWG drawing file that refuses to open normally. |
|  | `RECOVERALL` | — | Repairs and opens a corrupted drawing file and all of its nested attached external references (Xrefs). |
|  | `RECT` | `REC` | Draws a rectangle from two opposite corners. |
|  | `RECTANG` | `REC` | Creates a rectangular closed polyline from two opposing corner points. |
|  | `REDO` | — | Redoes what the last UNDO undid. |
|  | `REDRAW` | `R` | Force a full re-rasterize of the current viewport next frame, WITHOUT touching the DB (never bumps geometry_epoch / block_epoch, never pushes undo). |
|  | `REDRAWALL` | `RA` | Refreshes the display in every viewport. |
|  | `REFCLOSE` | — | Closes in-place reference editing. |
| <img src="images/icons/edit_block.svg" width="20" alt=""> | `-REFEDIT` | — | Command-line (no dialog) form of `REFEDIT`. |
| <img src="images/icons/edit_block.svg" width="20" alt=""> | `REFEDIT` | — | Edits a block reference or external reference in place, in the drawing. |
|  | `REFSET` | — | Adds or removes objects from the working set of an in-place edit. |
| <img src="images/icons/region.svg" width="20" alt=""> | `REG` | — | Same as `REGION`. |
|  | `REGEN` | `RE` | Regenerates the entire drawing to recompute screen coordinates, smoothing faceted circles and updating linetypes. |
|  | `REGENALL` | `REA` | Regenerates the entire drawing across all open tiled viewports and paper space viewports. |
| <img src="images/icons/region.svg" width="20" alt=""> | `REGION` | — | Converts closed 2D shapes (lines, polylines, circles) into a 2D surface region object. |
|  | `-RENAME` | — | Command-line (no dialog) form of `RENAME`. |
|  | `RENAME` | `REN` | Renames layers, blocks, styles, views and other named items. |
| <img src="images/icons/report.svg" width="20" alt=""> | `REPORT` | — | Opens a new bug report on the project issue tracker, with the version and platform filled in. |
|  | `RESETBLOCK` | — | Resets a dynamic block to its default definition. |
| <img src="images/icons/revcloud.svg" width="20" alt=""> | `REVCLOUD` | — | Creates a revision cloud composed of contiguous arc segments to highlight drawing changes. |
| <img src="images/icons/modify_reverse.svg" width="20" alt=""> | `REVERSE` | — | Reverses the direction of lines, polylines, splines and helices. |
| <img src="images/icons/model/revolve.svg" width="20" alt=""> | `REVOLVE` | `REV` | Creates a 3D solid or surface by sweeping a 2D profile around an axis. |
|  | `RIBBON` | — | Shows the ribbon (RIBBONCLOSE hides it). |
|  | `RIBBONCLOSE` | — | Hides the ribbon. |
| <img src="images/icons/rotate.svg" width="20" alt=""> | `ROTATE` | `RO` | Rotates objects around a base point by angle or reference angle. |
| <img src="images/icons/rotate.svg" width="20" alt=""> | `ROTATE3D` | — | Rotates objects in 3D space around any arbitrary two-point line. |

## S

| | Command | Aliases | What it does |
|---|---|---|---|
|  | `SAVE` | — | Saves the current drawing to disk. |
|  | `SAVEALL` | — | Saves all currently open drawing windows and tabs simultaneously without closing them. |
|  | `SAVEAS` | `SA` | Saves current drawing with a new file name or location. |
| <img src="images/icons/scale.svg" width="20" alt=""> | `SCALE` | `SC` | Enlarges or reduces selected objects proportionally in X, Y, and Z axes. |
| <img src="images/icons/scale_list.svg" width="20" alt=""> | `SCALELISTEDIT` | — | Edits the list of scales offered for viewports, plotting and annotation. |
| <img src="images/icons/scale.svg" width="20" alt=""> | `SCALETEXT` | — | Scales text objects about their own insertion points. |
|  | `SCR` | — | Same as `SCRIPT`. |
|  | `SCRIPT` | — | Executes a sequential command script (.scr) file for batch automated tasks. |
| <img src="images/icons/model/sectionplane.svg" width="20" alt=""> | `SECTION` | `SEC` | Uses the intersection of a plane and 3D solids to generate a 2D cross- sectional Region object. |
| <img src="images/icons/model/sectionplane.svg" width="20" alt=""> | `SECTIONCULL` | — | Erase what lies outside a section object. |
| <img src="images/icons/model/sectionplane.svg" width="20" alt=""> | `SECTIONPLANE` | — | Creates a section object that acts as a cutting plane through 3D solids, surfaces, and point clouds. |
| <img src="images/icons/blocks/select_objects.svg" width="20" alt=""> | `SELECTALL` | `SA` | Selects all unlocked visible objects in the current drawing space. |
| <img src="images/icons/blocks/select_objects.svg" width="20" alt=""> | `SELECTSIMILAR` | — | Finds and selects all objects in the drawing that match the properties (layer, color, type, block name) of chosen object. |
|  | `SELH` | — | Same as `SELHANDLES`. |
|  | `SELHANDLES` | — | Report the current selection for diagnostics: the active space (Model / which paper layout), a per-type and per-block breakdown, and the raw comma-separated hex handle list (so what renders on screen can be compared against the file). |
| <img src="images/icons/blocks/select_objects.svg" width="20" alt=""> | `SELSIM` | — | Same as `SELECTSIMILAR`. |
| <img src="images/icons/modify_setbylayer.svg" width="20" alt=""> | `-SETBYLAYER` | — | Command-line (no dialog) form of `SETBYLAYER`. |
| <img src="images/icons/modify_setbylayer.svg" width="20" alt=""> | `SETBYLAYER` | — | Changes the property overrides of selected objects to ByLayer (color, linetype, lineweight, material). |
|  | `SETBYLAYERMODE` | — | Clear color/linetype/lineweight overrides Resets the selected entities' direct property overrides back to ByLayer so they follow their layer again. |
|  | `SETVAR` | `SET` | Lists or changes the value of OCS system variables directly from the command prompt. |
|  | `SHADEMODE` | `SHA` | Sets the shading mode (legacy; see VISUALSTYLES). |
| <img src="images/icons/sheetset.svg" width="20" alt=""> | `SHEETSET` | `SSM` | Opens the Sheet Set Manager palette (Ctrl+4) to manage multi-sheet drawing projects, automated callout numbers, and sheet lists. |
| <img src="images/icons/sheetset.svg" width="20" alt=""> | `SHEETSETHIDE` | — | Hides the Sheet Set Manager. |
| <img src="images/icons/model/shell.svg" width="20" alt=""> | `SHELL` | — | Hollows a 3D solid to a given wall thickness. |
|  | `SHORTCUTS` | — | Opens shortcut manager and keyboard keybindings dialog. |
| <img src="images/icons/line.svg" width="20" alt=""> | `SKETCH` | — | Creates a series of freehand line segments as you drag the cursor. |
| <img src="images/icons/model/slice.svg" width="20" alt=""> | `SL` | — | Same as `SLICE`. |
| <img src="images/icons/model/slice.svg" width="20" alt=""> | `SLICE` | — | Slice/section + interference + press-pull/thicken + 3D transforms + wall/pyramid. |
|  | `SNAP` | `SN` | Toggle cursor snapping to the grid. |
| <img src="images/icons/line.svg" width="20" alt=""> | `SOLID` | `SO` | Draws a filled triangle or quadrilateral. |
| <img src="images/icons/line.svg" width="20" alt=""> | `SOLID2D` | — | Draws filled planar polygons with triangular or bow-tie vertice Creates solid-filled polygonal triangular and quadrilateral pla faces. |
|  | `SOLIDCHAMFER` | — | Same as `CHAMFEREDGE`. |
| <img src="images/icons/model/solidedit.svg" width="20" alt=""> | `SOLIDEDIT` | — | Edits faces, edges and bodies of a 3D solid. |
|  | `SOLIDFILLET` | — | Same as `FILLETEDGE`. |
|  | `SPACEMOUSE` | — | Opens the 3D mouse settings. |
|  | `SPACEMOUSE3D` | — | 3D mouse: pan, zoom and orbit. |
|  | `SPACEMOUSEAUTO` | — | 3D mouse: follow the context (2D navigation on sheets, 3D in model views). |
|  | `SPACEMOUSEPAN` | — | 3D mouse: pan only. |
|  | `SPACEMOUSEPANZOOM` | — | 3D mouse: pan and zoom. |
|  | `SPACEMOUSEPAUSE` | — | 3D mouse: pauses or resumes its input. |
| <img src="images/icons/ui/check.svg" width="20" alt=""> | `SPELL` | `SP` | Checks spelling of text, dimensions, block attributes, and table cells in the drawing. |
| <img src="images/icons/sphere3d.svg" width="20" alt=""> | `SPHERE` | — | Creates a solid sphere. |
| <img src="images/icons/spline.svg" width="20" alt=""> | `SPLINE` | `SPL` | Creates a smooth curve that passes through or near a sequence of control points (NURBS curve). |
| <img src="images/icons/spline_cv.svg" width="20" alt=""> | `SPLINECV` | — | Draws a spline by placing its control vertices. |
| <img src="images/icons/modify_splinedit.svg" width="20" alt=""> | `SPLINEDIT` | `SPE` | Edits a spline: fit points, control vertices, closing, smoothness and more. |
| <img src="images/icons/spline.svg" width="20" alt=""> | `SPLINEFIT` | — | Fit a smooth spline through the selected polyline's points. |
|  | `SSFOUND` | — | Sheet set: shows the matches that were found. |
|  | `SSLOCATE` | — | Sheet set: locates a sheet file. |
|  | `SSMAUTOOPEN` | — | Sheet set: opens the manager automatically. |
|  | `SSMPOLLTIME` | — | Sheet set: status polling interval. |
|  | `SSMSHEETSTATUS` | — | Sheet set: controls how sheet status is checked. |
|  | `SSMSTATE` | — | Sheet set: manager visibility state. |
|  | `STEPOUT` | — | Export 3D meshes to STEP AP203 format. |
|  | `STLOUT` | — | Exports selected 3D solids to binary or ASCII Stereolithography (.stl) mesh files for 3D printing and toolpath CAM. |
|  | `STPOUT` | — | Short token for STLOUT/STEP output. |
| <img src="images/icons/stretch.svg" width="20" alt=""> | `STRETCH` | `S`, `SS` | Stretches lines, polylines, dimensions, and curves crossing a crossing window. |
| <img src="images/icons/text_style.svg" width="20" alt=""> | `-STYLE` | — | Command-line (no dialog) form of `STYLE`. |
| <img src="images/icons/text_style.svg" width="20" alt=""> | `STYLE` | `ST`, `TS` | Creates, modifies, or sets named text styles (fonts, height, oblique angle, true-type vs SHX). |
| <img src="images/icons/text_style.svg" width="20" alt=""> | `STYLESMANAGER` | — | Opens the Plot Style Manager. |
| <img src="images/icons/model/subtract.svg" width="20" alt=""> | `SUBTRACT` | `SU` | Subtracts the volume of one set of 3D solids or regions from another. |
| <img src="images/icons/model/sweep.svg" width="20" alt=""> | `SWEEP` | — | Creates a 3D solid or surface by sweeping an open or closed 2D profile along an open or closed 2D/3D path curve. |
| <img src="images/icons/constrain/symmetric.svg" width="20" alt=""> | `SYCONSTRAINT` | — | Same as `GCSYMMETRIC`. |
|  | `SYNCPVIEWPORTS` | — | Copy the first selected viewport's display settings (view direction/target, scale, snap/grid, frozen layers) to the rest. |

## T

| | Command | Aliases | What it does |
|---|---|---|---|
| <img src="images/icons/table.svg" width="20" alt=""> | `-TABLE` | — | Command-line (no dialog) form of `TABLE`. |
| <img src="images/icons/table.svg" width="20" alt=""> | `TABLE` | `TB` | Creates an empty table object in the drawing with rows, columns, formulas, and spreadsheet data links. |
| <img src="images/icons/table_cell_contents.svg" width="20" alt=""> | `TABLEDIT` | — | Edits the contents of a table cell (alias of TABLEEDIT). |
| <img src="images/icons/table.svg" width="20" alt=""> | `TABLESTYLE` | `TS` | Opens the Table Style manager. |
| <img src="images/icons/text.svg" width="20" alt=""> | `TCASE` | — | Text tools: case, mask, width fit, sequential numbering, arc layout. |
| <img src="images/icons/constrain/tangent.svg" width="20" alt=""> | `TCONSTRAINT` | — | Same as `GCTANGENT`. |
| <img src="images/icons/text.svg" width="20" alt=""> | `TCOUNT` | — | Express Tool that automatically numbers or re-numbers selected text entities sequentially (1, 2, 3...). |
| <img src="images/icons/ddedit.svg" width="20" alt=""> | `TEDIT` | — | Same as `TEXTEDIT`. |
| <img src="images/icons/text.svg" width="20" alt=""> | `TEXT` | `T`, `DT` | Creates single-line text objects where each line is an independent entity. |
| <img src="images/icons/align_left.svg" width="20" alt=""> | `TEXTALIGN` | — | Aligns text objects to each other. |
| <img src="images/icons/ddedit.svg" width="20" alt=""> | `TEXTEDIT` | `ED` | Edits a text, multiline text or dimension text in place. |
|  | `TEXTEDITMODE` | — | Sets whether the text editor repeats for each text object. |
| <img src="images/icons/text.svg" width="20" alt=""> | `TEXTFIT` | — | (text width fit) TEXTFIT <width> — adjust the width factor of selected single-line text so its rendered width matches the target. |
| <img src="images/icons/wipeout.svg" width="20" alt=""> | `TEXTMASK` | — | Express Tool that creates a background mask behind single-line or multi-line text to hide underlying linework. |
|  | `TEXTTOBACK` | — | Sends all text to the back of the draw order. |
| <img src="images/icons/modify_draworder.svg" width="20" alt=""> | `TEXTTOFRONT` | — | Brings all text, dimensions, and leaders to the front of all other drawing objects across the drawing. |
| <img src="images/icons/model/thicken.svg" width="20" alt=""> | `THICKEN` | — | Turns a surface into a 3D solid by thickening it. |
|  | `TILEMODE` | — | 1: model space; 0: the paper layout that was last current (the drawing's own `CTAB`), else the first one. |
|  | `TIME` | — | Displays drawing creation date, last saved date, total elapsed editing time, and session timer. |
| <img src="images/icons/tolerance.svg" width="20" alt=""> | `TOLERANCE` | `TOL` | Creates a geometric tolerance feature control frame. |
| <img src="images/icons/tool_palettes.svg" width="20" alt=""> | `TOOLPALETTES` | `TP` | Opens the Tool Palettes window. |
| <img src="images/icons/tool_palettes.svg" width="20" alt=""> | `TOOLPALETTESCLOSE` | — | Closes the Tool Palettes window. |
|  | `TORIENT` | — | Rotates text, multiline text and attributes so they read upright. |
| <img src="images/icons/model/torus.svg" width="20" alt=""> | `TORUS` | `TOR` | Creates a solid torus (ring). |
| <img src="images/icons/line.svg" width="20" alt=""> | `TRACE` | — | Legacy precursor to wide polylines (PLINE). |
|  | `TRANSPARENCY` | — | Sets the transparency of selected objects, or of new objects. |
| <img src="images/icons/trim.svg" width="20" alt=""> | `TRIM` | `TR` | Trims objects to meet the cutting edges of other objects. |
| <img src="images/icons/mtext.svg" width="20" alt=""> | `TXT2MTXT` | — | Converts multiple single-line text (TEXT/DTEXT) objects into a single cohesive MTEXT paragraph block. |
|  | `TXTEXP` | — | Text becomes the polylines of its character outlines. |

## U

| | Command | Aliases | What it does |
|---|---|---|---|
|  | `UCS` | — | Bare UCS → interactive front-end (option then value as steps), so `UCS Z 90` is typable in the command line and works headlessly. |
|  | `UCSFOLLOW` | — | Toggles UCS follow: the view follows the UCS. |
|  | `UNDERLAY` | — | Edit properties of selected PDF/DWF/DGN underlay entities. |
|  | `UNDO` | `U` | Undoes the last action; with options, undoes several or back to a mark. |
| <img src="images/icons/ungroup.svg" width="20" alt=""> | `UNGROUP` | `UG` | Disbands an object selection group into independent entities. |
| <img src="images/icons/model/union.svg" width="20" alt=""> | `UNION` | `UNI` | Combines two or more 3D solids, surfaces, or 2D regions into a single composite object by boolean addition. |
|  | `UNISOLATEOBJECTS` | `UNHIDE` | Bring back everything hidden by Isolate / Hide, including objects the drawing was saved with as invisible (e.g. hidden by another CAD program's HIDEOBJECTS). |
| <img src="images/icons/options_tool.svg" width="20" alt=""> | `UNITS` | `UN` | Controls coordinate and angle display formats (Architectural, Decimal, Engineering) and precision. |
|  | `UOSNAP0` | — | Turns the user object-snap option off. |
|  | `UOSNAP1` | — | Turns the user object-snap option on. |
| <img src="images/icons/ui/refresh.svg" width="20" alt=""> | `UPDATEFIELD` | — | Manually recalculates and updates fields in selected objects to reflect latest drawing values. |
|  | `USERI` | — | Five integer variables (USERI1 to USERI5) stored in the drawing for your own use. |
|  | `USERR` | — | Five real-number variables (USERR1 to USERR5) stored in the drawing for your own use. |

## V

| | Command | Aliases | What it does |
|---|---|---|---|
| <img src="images/icons/constrain/vertical.svg" width="20" alt=""> | `VCONSTRAINT` | — | Same as `GCVERTICAL`. |
|  | `VERTICAL` | — | Arranges the open drawing windows side by side. |
|  | `-VIEW` | — | -VIEW: the command-line form of VIEW (modules/view/view_cmd.rs). |
|  | `VIEW` | `V` | Saves and restores named Model and Paper Space views, cameras, 3D visual styles, and background settings. |
|  | `VISUALSTYLES` | `VSM` | Creates and modifies 3D visual styles (2D Wireframe, Conceptual, Hidden, Realistic, Shaded, X-Ray). |
|  | `VPCLIP` | — | Clips a layout viewport to a polygon or object, or removes the clip. |
|  | `VPJOIN` | — | Joins two adjacent model viewports into one. |
| <img src="images/icons/layers/layvpfrz.svg" width="20" alt=""> | `VPLAYER` | — | Sets viewport-specific layer visibility (VP Freeze, VP Thaw, VP Color) without affecting other viewports. |
|  | `VPORTS` | — | Divides the model space display into multiple tiled viewing windows (e.g., Plan, Front, Isometric simultaneously). |
|  | `VPSYNC` | — | Synchronises layout viewport settings. |
|  | `VS` | — | Same as `VSCURRENT`. |
|  | `VSCURRENT` | — | Visual styles (mapped to the wireframe / shaded view). |
|  | `VW` | — | Same as `VIEW`. |

## W

| | Command | Aliases | What it does |
|---|---|---|---|
| <img src="images/icons/blocks/insert.svg" width="20" alt=""> | `-WB` | — | Command-line (no dialog) form of `WB`. |
| <img src="images/icons/blocks/insert.svg" width="20" alt=""> | `-WBLOCK` | `-W` | Command-line (no dialog) form of `WBLOCK`. |
| <img src="images/icons/blocks/insert.svg" width="20" alt=""> | `WBLOCK` | `W`, `WB` | Writes selected objects or an internal block to a separate external DWG drawing file on disk (Write Block). |
|  | `WEBVERSION` | — | Opens the web version of the program in a browser. |
| <img src="images/icons/model/wedge.svg" width="20" alt=""> | `WEDGE` | `WE` | Creates a solid wedge. |
| <img src="images/icons/wipeout.svg" width="20" alt=""> | `WIPEOUT` | `WO` | Creates a polygonal background mask object that conceals underlying objects with the current background color. |
|  | `WMFIN` | — | Imports a Windows metafile (WMF) as objects. |

## X

| | Command | Aliases | What it does |
|---|---|---|---|
| <img src="images/icons/blocks/insert.svg" width="20" alt=""> | `XATTACH` | `XA` | Directly opens the file browser to select and attach an external DWG drawing as an Xref. |
|  | `XCLIP` | `XC` | Clips the visible boundary of an external reference (Xref) or block using a rectangular or polygonal border. |
|  | `XDATA` | — | Read/write extended entity data XDATA LIST — show all xdata records on selected entities XDATA SET <app> <str> — append a string xdata value for <app> XDATA CLEAR — remove all xdata from selected entities XDATA CLEAR <app> — remove xdata for a specific application. |
| <img src="images/icons/xline.svg" width="20" alt=""> | `XLINE` | `XL` | Creates an infinite construction line in both directions. |
|  | `XOPEN` | — | Select an externally referenced drawing (Xref) and opens its source DWG file directly in a new tab. |
| <img src="images/icons/blocks/insert.svg" width="20" alt=""> | `-XREF` | `-XR` | Command-line (no dialog) form of `XREF`. |
| <img src="images/icons/blocks/insert.svg" width="20" alt=""> | `XREF` | `XR` | Opens the External References palette to attach, reload, unload, detach, or bind external DWG, PDF, DWF, and image files. |
|  | `XRELOAD` | — | Reloads attached external references. |

## Z

| | Command | Aliases | What it does |
|---|---|---|---|
|  | `ZOOM` | `Z`, `ZS` | Increases or decreases the apparent magnification of the active viewport drawing window. |
