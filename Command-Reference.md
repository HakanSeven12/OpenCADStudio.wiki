# Command Reference

Every command, in alphabetical order. Each name opens the command's own page; **F1** inside a running command opens the same page. A command that starts with `-` is the command-line form of a dialog command and is described on the command's page.

Aliases are the short names from the default alias file; see [Customization](Customization#command-aliases) to change them. Type an apostrophe before a command to run it inside another one, for example `'ZOOM`.

Jump to: [3](#3) · [A](#a) · [B](#b) · [C](#c) · [D](#d) · [E](#e) · [F](#f) · [G](#g) · [H](#h) · [I](#i) · [J](#j) · [L](#l) · [M](#m) · [N](#n) · [O](#o) · [P](#p) · [Q](#q) · [R](#r) · [S](#s) · [T](#t) · [U](#u) · [V](#v) · [W](#w) · [X](#x) · [Z](#z)

## 3

| | Command | Aliases | What it does |
|---|---|---|---|
|  | [`3DALIGN`](3DALIGN-Command) | — | Moves and turns one selected 3D solid so that three source points land on three destination points, typed as 18 numbers. |
|  | [`3DARRAY`](3DARRAY-Command) | — | Copies the selected objects into a 3D grid of rows, columns and levels. |
|  | [`3DFACE`](3DFACE-Command) | — | Draws three- or four-sided 3D faces from points anywhere in space, with optional invisible edges. |
|  | [`3DMESH`](3DMESH-Command) | — | Creates a polygon mesh from an M by N grid of vertices that you place one by one. |
| <img src="images/icons/mirror.svg" width="20" alt=""> | [`3DMIRROR`](3DMIRROR-Command) | — | Adds a mirrored copy of one selected 3D solid across the X, Y or Z plane through its center. |
| <img src="images/icons/move.svg" width="20" alt=""> | [`3DMOVE`](3DMOVE-Command) | — | Same as `MOVE`, which already moves objects in 3D. |
|  | [`3DORBIT`](3DORBIT-Command) | `3O`, `ORBIT` | Turns on orbit mode so that dragging in the drawing area rotates the 3D view. |
| <img src="images/icons/line.svg" width="20" alt=""> | [`3DPOLY`](3DPOLY-Command) | — | Draws a 3D polyline of straight segments whose vertices can each have their own Z value. |
| <img src="images/icons/rotate.svg" width="20" alt=""> | [`3DROTATE`](3DROTATE-Command) | — | Rotates objects about an axis through a base point, with the axis set by X, Y, Z or a second point. |
|  | [`3O`](3O-Command) | — | Same as `3DORBIT`. |

## A

| | Command | Aliases | What it does |
|---|---|---|---|
| <img src="images/icons/about.svg" width="20" alt=""> | [`ABOUT`](ABOUT-Command) | — | Opens the About dialog with the version, build and system details of the program. |
|  | [`ACISIN`](ACISIN-Command) | — | Imports the solids from an ACIS text file (.sat) into the current drawing. |
| <img src="images/icons/constrain/angle.svg" width="20" alt=""> | [`ACONSTRAINT`](ACONSTRAINT-Command) | — | Adds an angular dimensional constraint between two lines, to an arc, or from three points. |
|  | [`ADC`](ADC-Command) | — | Same as `ADCENTER`. |
|  | [`ADCENTER`](ADCENTER-Command) | `ADC` | Lists the block and layer names of the current drawing on the command line. |
|  | [`ADDSELECTED`](ADDSELECTED-Command) | — | Starts the drawing command for the type of the selected object, using that object's layer, color, linetype and other general properties. |
|  | [`ADJUST`](ADJUST-Command) | — | Changes the brightness, contrast or fade of raster images, or the fade, contrast or monochrome display of PDF, DWF and DGN underlays. |
|  | [`AIMLEADEREDITADD`](AIMLEADEREDITADD-Command) | — | Adds leader lines to an existing multileader. |
|  | [`AIMLEADEREDITREMOVE`](AIMLEADEREDITREMOVE-Command) | — | Removes leader lines from an existing multileader. |
|  | [`ALIASEDIT`](ALIASEDIT-Command) | — | Opens the Command Aliases dialog to view, add, edit, delete, import and export command aliases. |
|  | [`ALIGN`](ALIGN-Command) | `AL` | Moves, rotates and optionally scales objects by matching one, two or three pairs of source and destination points. |
|  | [`ALIGN3D`](ALIGN3D-Command) | — | Same as `3DALIGN`. |
|  | [`ALIGNBOTTOM`](ALIGNBOTTOM-Command) | — | Moves the selected objects up or down so their bottom edges line up with the lowest edge of the selection. |
|  | [`ALIGNHCENTER`](ALIGNHCENTER-Command) | — | Moves the selected objects left or right so their centers line up on one vertical line through the center of the selection. |
|  | [`ALIGNLEFT`](ALIGNLEFT-Command) | — | Moves the selected objects left or right so their left edges line up with the leftmost edge of the selection. |
|  | [`ALIGNRIGHT`](ALIGNRIGHT-Command) | — | Moves the selected objects left or right so their right edges line up with the rightmost edge of the selection. |
|  | [`ALIGNTOP`](ALIGNTOP-Command) | — | Moves the selected objects up or down so their top edges line up with the topmost edge of the selection. |
|  | [`ALIGNVCENTER`](ALIGNVCENTER-Command) | — | Moves the selected objects up or down so their centers line up on one horizontal line through the center of the selection. |
| <img src="images/icons/sync.svg" width="20" alt=""> | [`ANNORESET`](ANNORESET-Command) | — | Moves the other scale representations of annotative objects back to the position they have at the current annotation scale. |
| <img src="images/icons/scale_list.svg" width="20" alt=""> | [`ANNOSCALE`](ANNOSCALE-Command) | — | Sets the current annotation scale, which controls the size of annotative objects in model space. |
| <img src="images/icons/scale_list.svg" width="20" alt=""> | [`ANNOUPDATE`](ANNOUPDATE-Command) | — | Updates annotative objects so they match the current properties of their text, dimension or multileader style. |
|  | [`ARC`](ARC-Command) | `A` | Draws an arc from three points, or from a start point, center, end point, angle, chord length, direction or radius. |
|  | [`ARCHIVE`](ARCHIVE-Command) | — | Copies the drawing file and the files it references (external references, raster images and underlays) into a folder named after the drawing. |
|  | [`ARCTEXT`](ARCTEXT-Command) | — | Places text along a selected arc, one single-line text object per character, each turned to follow the arc. |
|  | [`AREA`](AREA-Command) | `AA` | Measures the area and perimeter of a region you pick point by point, or of selected objects, with running totals for added and subtracted areas. |
|  | [`ARRAY`](ARRAY-Command) | `AR` | Same as `ARRAYRECT`. |
|  | [`ARRAY3D`](ARRAY3D-Command) | — | Same as `3DARRAY`. |
|  | [`ARRAYEDIT`](ARRAYEDIT-Command) | — | Edits an associative array: its source objects, single items, or all items back to their places. |
|  | [`ARRAYPATH`](ARRAYPATH-Command) | — | Copies the selected objects along a path curve, aligned to the path, as an associative array or as separate copies. |
|  | [`ARRAYPOLAR`](ARRAYPOLAR-Command) | — | Copies the selected objects around a center point, as an associative array or as separate rotated copies. |
|  | [`ARRAYRECT`](ARRAYRECT-Command) | — | Copies the selected objects in rows and columns, as an associative array or as separate copies. |
| <img src="images/icons/blocks/insert.svg" width="20" alt=""> | [`ATTACH`](ATTACH-Command) | — | Picks a file and attaches it to the drawing as a reference: a drawing, raster image, PDF, DWF, DGN or point cloud. |
|  | [`ATTDEF`](ATTDEF-Command) | `ATT` | Creates an attribute definition: a tag, prompt and default value that becomes a fill-in text field when the definition is part of a block. |
|  | [`ATTEDIT`](ATTEDIT-Command) | `ATE` | Opens the attribute editor for a block reference, where you change its attribute values, text options and properties. |
|  | [`ATTEXT`](ATTEXT-Command) | — | Same as `DATAEXTRACTION`. |
|  | [`ATTMAN`](ATTMAN-Command) | — | Opens the Block Attribute Manager, where you edit, reorder, remove and synchronize the attribute definitions of a block. |
|  | [`ATTREDEF`](ATTREDEF-Command) | — | Redefines the attribute definitions of a block from the attributes of one of its references, then updates every reference of the block. |
|  | [`ATTSYNC`](ATTSYNC-Command) | — | Updates the block references of a block so their attributes match the block's current attribute definitions. |
|  | [`AUDIT`](AUDIT-Command) | — | Checks the drawing for errors in its internal structure and, if you ask, repairs them. |
|  | [`AUTOCONSTRAIN`](AUTOCONSTRAIN-Command) | — | Adds geometric constraints to the selected objects automatically, based on how the objects already meet and line up. |

## B

| | Command | Aliases | What it does |
|---|---|---|---|
|  | [`BACKGROUND`](BACKGROUND-Command) | — | Sets the background color of the drawing area for model space or for the current layout. |
|  | [`BACTION`](BACTION-Command) | — | In the Block Editor, adds an action to a parameter of a dynamic block and chooses the objects the action changes. |
|  | [`BACTIONBAR`](BACTIONBAR-Command) | — | In the Block Editor, shows, hides or resets the action bars of dynamic-block parameters. |
|  | [`BACTIONSET`](BACTIONSET-Command) | — | In the Block Editor, changes which objects an existing action of a dynamic block acts on. |
|  | [`BACTIONTOOL`](BACTIONTOOL-Command) | — | Same as `BACTION`. |
|  | [`BARRAY`](BARRAY-Command) | — | In the Block Editor, adds an array action to a parameter of a dynamic block. |
|  | [`BASE`](BASE-Command) | — | Sets the insertion base point of the current drawing. |
|  | [`BASSOCIATE`](BASSOCIATE-Command) | — | In the Block Editor, links an action that has lost its parameter to a compatible parameter. |
|  | [`BATTMAN`](BATTMAN-Command) | — | Same as `ATTMAN`. |
|  | [`BAUTHORPALETTE`](BAUTHORPALETTE-Command) | — | Opens or closes the Authoring Palettes panel of the Block Editor. |
|  | [`BAUTHORPALETTECLOSE`](BAUTHORPALETTECLOSE-Command) | — | Closes the Authoring Palettes panel of the Block Editor. |
| <img src="images/icons/mt_cancel.svg" width="20" alt=""> | [`BCLOSE`](BCLOSE-Command) | `BC` | Closes the Block Editor, asking whether to save the changes first. |
| <img src="images/icons/mt_ok.svg" width="20" alt=""> | [`BCLOSETESTBLOCK`](BCLOSETESTBLOCK-Command) | — | Closes the Test Block window and returns to the Block Editor. |
|  | [`BCONSTRUCTION`](BCONSTRUCTION-Command) | — | In the Block Editor, turns geometry into construction geometry or back, and shows or hides all construction geometry. |
|  | [`BCYCLEORDER`](BCYCLEORDER-Command) | — | In the Block Editor, sets which parameter grips a block reference cycles through as its insertion point, and in what order. |
|  | [`BEDIT`](BEDIT-Command) | `BE` | Opens a block definition in the Block Editor so you can change its geometry and add dynamic parameters and actions. |
|  | [`BESETTINGS`](BESETTINGS-Command) | — | Opens the Block Editor Settings dialog for the colors, sizes and display options of parameters, actions and grips. |
|  | [`BGRIPSET`](BGRIPSET-Command) | — | In the Block Editor, sets how many grips a parameter shows, or moves its grips back to their default places. |
|  | [`BLE`](BLE-Command) | — | Same as `BLEND`. |
|  | [`BLEND`](BLEND-Command) | — | Creates a spline that joins the endpoints of two open curves smoothly. |
| <img src="images/icons/blocks/block.svg" width="20" alt=""> | [`BLOCK`](BLOCK-Command) | `B` | Creates a block definition from selected objects in the current drawing. |
|  | [`BLOCKPALETTE`](BLOCKPALETTE-Command) | — | Opens the Blocks palette, where you browse blocks and insert them into the drawing. |
|  | [`BLOCKREPLACE`](BLOCKREPLACE-Command) | — | — |
|  | [`BLOCKSPALETTE`](BLOCKSPALETTE-Command) | — | Same as `BLOCKPALETTE`. |
|  | [`BLOCKSPALETTECLOSE`](BLOCKSPALETTECLOSE-Command) | — | Closes the Blocks palette. |
|  | [`BLOOKUPTABLE`](BLOOKUPTABLE-Command) | — | In the Block Editor, opens the property lookup table of a Lookup parameter for editing. |
| <img src="images/icons/blocks/block.svg" width="20" alt=""> | [`BMAKE`](BMAKE-Command) | — | Same as `BLOCK`. |
|  | [`BOUNDARY`](BOUNDARY-Command) | `BO` | Creates a closed polyline or a region from the area around a point you pick inside it. |
| <img src="images/icons/box3d.svg" width="20" alt=""> | [`BOX`](BOX-Command) | — | Creates a 3D solid box or cube. |
|  | [`BPARAMETER`](BPARAMETER-Command) | — | In the Block Editor, adds a parameter to the block to make it dynamic. |
|  | [`BPARAMETERS`](BPARAMETERS-Command) | — | Opens or closes the Parameters Manager panel, which lists the parameters of the block open in the Block Editor. |
|  | [`BPARAMETERSCLOSE`](BPARAMETERSCLOSE-Command) | — | Closes the Parameters Manager panel. |
| <img src="images/icons/trim.svg" width="20" alt=""> | [`BREAK`](BREAK-Command) | `BR` | Removes the part of an object between two points, or splits it at one point. |
|  | [`BREAKATPOINT`](BREAKATPOINT-Command) | `BAP` | Splits an object into two at a point you pick, without removing any part. |
|  | [`BROWSER`](BROWSER-Command) | — | Opens or closes the Browser panel, an outline of the origin planes, the open sketch and the solid bodies of the drawing. |
| <img src="images/icons/mt_ok.svg" width="20" alt=""> | [`BSAVE`](BSAVE-Command) | `BS` | Saves the changes to the block that is open in the Block Editor. |
| <img src="images/icons/ui/save.svg" width="20" alt=""> | [`BSAVEAS`](BSAVEAS-Command) | — | Saves the block that is open in the Block Editor as a new block definition with a new name. |
|  | [`BTABLE`](BTABLE-Command) | — | Opens the Block Properties Table of the dynamic block that is open in the Block Editor. |
|  | [`BTESTBLOCK`](BTESTBLOCK-Command) | — | Opens a temporary Test Block window where you can try the block that is open in the Block Editor. |
|  | [`BURST`](BURST-Command) | — | Explodes the selected objects and turns the attribute values of block references into plain text. |
| <img src="images/icons/constrain/hide_all.svg" width="20" alt=""> | [`BVHIDE`](BVHIDE-Command) | — | In the Block Editor, makes the selected objects invisible in the current visibility state. |
| <img src="images/icons/constrain/show.svg" width="20" alt=""> | [`BVSHOW`](BVSHOW-Command) | — | In the Block Editor, makes the selected objects visible in the current visibility state. |
|  | [`BVSTATE`](BVSTATE-Command) | `BVS` | In the Block Editor, creates, sets current, renames or deletes the visibility states of a dynamic block. |
| <img src="images/icons/bylayer.svg" width="20" alt=""> | [`BYLAYER`](BYLAYER-Command) | — | Sets the current colour for new objects to ByLayer. |

## C

| | Command | Aliases | What it does |
|---|---|---|---|
|  | [`CAL`](CAL-Command) | — | Evaluates an arithmetic or geometric expression at the command line and prints the result. |
|  | [`CASCADE`](CASCADE-Command) | — | Splits the view into four equal viewports in a 2 × 2 grid. |
| <img src="images/icons/constrain/coincident.svg" width="20" alt=""> | [`CCONSTRAINT`](CCONSTRAINT-Command) | — | Adds a coincident constraint that keeps two points together, or keeps a point on a curve. |
| <img src="images/icons/line.svg" width="20" alt=""> | [`CENTERDISASSOCIATE`](CENTERDISASSOCIATE-Command) | — | Detaches center marks and centerlines from the objects they were created on, so they no longer follow them. |
| <img src="images/icons/line.svg" width="20" alt=""> | [`CENTERLINE`](CENTERLINE-Command) | — | Creates an associative centerline between two lines or straight polyline segments. |
| <img src="images/icons/line.svg" width="20" alt=""> | [`CENTERMARK`](CENTERMARK-Command) | — | Adds an associative center mark to circles and arcs. |
| <img src="images/icons/line.svg" width="20" alt=""> | [`CENTERREASSOCIATE`](CENTERREASSOCIATE-Command) | — | Attaches a center mark or centerline to a circle, arc or pair of lines that it should follow. |
| <img src="images/icons/line.svg" width="20" alt=""> | [`CENTERRESET`](CENTERRESET-Command) | — | Resets center marks and centerlines to the current center settings, undoing length changes made with grips. |
|  | [`CHAMFER`](CHAMFER-Command) | `CHA` | Bevels the corner between two lines, or between two adjacent segments of a polyline, by two distances. |
|  | [`CHAMFEREDGE`](CHAMFEREDGE-Command) | — | Bevels selected edges of a 3D solid by two distances. |
| <img src="images/icons/changelog.svg" width="20" alt=""> | [`CHANGELOG`](CHANGELOG-Command) | — | Opens the program's release notes page in your web browser. |
|  | [`CHPROP`](CHPROP-Command) | — | Changes the layer, colour, linetype, linetype scale or transparency of selected objects at the command line. |
| <img src="images/icons/viewport.svg" width="20" alt=""> | [`CHSPACE`](CHSPACE-Command) | — | Moves selected objects between model space and paper space through a layout viewport, keeping their size and position on the sheet. |
|  | [`CIRCLE`](CIRCLE-Command) | `C` | Draws a circle by center and radius or diameter, by two or three points, or tangent to two or three objects. |
|  | [`CLEANSCREEN`](CLEANSCREEN-Command) | — | Hides the ribbon and docked panels so the drawing fills the window; run it again to bring them back. |
| <img src="images/icons/clear_tool.svg" width="20" alt=""> | [`CLEAR`](CLEAR-Command) | — | Removes everything from the current drawing and resets it to an empty new drawing. |
|  | [`CLIP`](CLIP-Command) | — | Clips a block reference, underlay, raster image or layout viewport to a boundary. |
|  | [`CLOSE`](CLOSE-Command) | — | Closes the current drawing tab. |
| <img src="images/icons/clear_tool.svg" width="20" alt=""> | [`CLR`](CLR-Command) | — | Same as `CLEAR`. |
| <img src="images/icons/color_palette.svg" width="20" alt=""> | [`COLOR`](COLOR-Command) | `COL` | Sets the colour given to new objects. |
| <img src="images/icons/color_palette.svg" width="20" alt=""> | [`COLOUR`](COLOUR-Command) | — | Same as `COLOR`. |
|  | [`COMMANDHISTORY`](COMMANDHISTORY-Command) | — | Shows or hides the Command History pallet, which lists the text of the command line. |
|  | [`COMMANDLINE`](COMMANDLINE-Command) | — | Shows the command line. |
|  | [`COMMANDLINEHIDE`](COMMANDLINEHIDE-Command) | — | Hides the command line. |
|  | [`COMMANDLINETOGGLE`](COMMANDLINETOGGLE-Command) | — | Shows the command line if it is hidden, and hides it if it is shown. |
|  | [`COMPARE`](COMPARE-Command) | — | Shows what differs between the current drawing and another DWG or DXF file, and lets you step through each difference. |
|  | [`CONE`](CONE-Command) | — | Creates a 3D solid cone, or a truncated cone when you give a top radius. |
|  | [`CONSTRAINTBAR`](CONSTRAINTBAR-Command) | — | Shows, hides or resets the geometric constraint bars of the selected objects. |
|  | [`CONSTRAINTSETTINGS`](CONSTRAINTSETTINGS-Command) | — | Opens the Auto Constrain settings, which set the constraint types AUTOCONSTRAIN applies, their order and the tolerances. |
|  | [`CONSTRUCTIONLINE`](CONSTRUCTIONLINE-Command) | — | Same as `XLINE`. |
|  | [`CONTENTBROWSER`](CONTENTBROWSER-Command) | — | Lists the blocks and layers of the current drawing on the command line. |
|  | [`CONVTOSURFACE`](CONVTOSURFACE-Command) | — | Converts the selected 3D solids to surface objects. |
| <img src="images/icons/copy.svg" width="20" alt=""> | [`COPY`](COPY-Command) | `CO`, `CP` | Copies the selected objects to one or more new places, measured from a base point. |
| <img src="images/icons/copy_clip.svg" width="20" alt=""> | [`COPYBASE`](COPYBASE-Command) | — | Copies the selected objects to the clipboard with a base point you pick. |
| <img src="images/icons/copy_clip.svg" width="20" alt=""> | [`COPYCLIP`](COPYCLIP-Command) | `CC` | Copies the selected objects to the clipboard, with the lower-left corner of the selection as the base point. |
| <img src="images/icons/layers/copytolayer.svg" width="20" alt=""> | [`COPYTOLAYER`](COPYTOLAYER-Command) | — | Copies the selected objects onto the layer of an object you pick, then lets you move the copies. |
|  | [`COUNT`](COUNT-Command) | — | Counts block references or other selected objects, highlights them in the drawing and flags overlapping duplicates. |
|  | [`COUNTAREA`](COUNTAREA-Command) | — | Sets the area that count mode and the Count palette count in. |
|  | [`COUNTCLOSE`](COUNTCLOSE-Command) | — | Leaves count mode and returns the drawing to its normal display. |
|  | [`COUNTFIELD`](COUNTFIELD-Command) | — | Places a multiline text field that shows the current count and updates with the drawing. |
|  | [`COUNTLIST`](COUNTLIST-Command) | — | Opens the Count palette, which lists every block in the drawing with its count. |
|  | [`COUNTLISTCLOSE`](COUNTLISTCLOSE-Command) | — | Closes the Count palette. |
|  | [`COUNTTABLE`](COUNTTABLE-Command) | — | Inserts a table that lists blocks and their counts, with each count kept up to date by a field. |
| <img src="images/icons/constrain/center_point.svg" width="20" alt=""> | [`CPCONSTRAINT`](CPCONSTRAINT-Command) | — | Constrains a point to stay at the center of a circle or arc. |
|  | [`CREATESKETCH`](CREATESKETCH-Command) | — | Opens a sketch on a plane: sets the plane as the UCS, turns the view square-on and turns snapping on until you finish the sketch. |
|  | [`CUI`](CUI-Command) | — | Opens the Customize User Interface dialog, where you build your own ribbon panels and reach the keyboard shortcuts. |
|  | [`CUIEXPORT`](CUIEXPORT-Command) | — | Saves your keyboard shortcuts to a text file. |
|  | [`CUIIMPORT`](CUIIMPORT-Command) | — | Loads keyboard shortcuts from a text file into your shortcut list. |
|  | [`CUILOAD`](CUILOAD-Command) | — | Same as `CUIIMPORT`. |
| <img src="images/icons/cut.svg" width="20" alt=""> | [`CUTCLIP`](CUTCLIP-Command) | `CX` | Copies the selected objects to the clipboard and removes them from the drawing. |
| <img src="images/icons/cylinder3d.svg" width="20" alt=""> | [`CYLINDER`](CYLINDER-Command) | `CYL` | Creates a 3D solid cylinder with a circular or elliptical base. |

## D

| | Command | Aliases | What it does |
|---|---|---|---|
|  | [`DATAEXTRACTION`](DATAEXTRACTION-Command) | `DX` | Extracts object properties and block attribute values into a table in the drawing, an external file, or both. |
|  | [`DATALINK`](DATALINK-Command) | `DL` | Manages links between tables and external spreadsheet or CSV files, and inserts linked tables. |
| <img src="images/icons/sync.svg" width="20" alt=""> | [`DATALINKUPDATE`](DATALINKUPDATE-Command) | `DLU` | Updates linked tables from their source files, or writes linked tables back to their files. |
|  | [`DBLIST`](DBLIST-Command) | — | Lists basic data for every object in the drawing on the command line. |
| <img src="images/icons/constrain/distance.svg" width="20" alt=""> | [`DCALIGNED`](DCALIGNED-Command) | — | Adds a dimensional constraint for the true distance between two points, or between a point and a line, or between two lines. |
| <img src="images/icons/constrain/angle.svg" width="20" alt=""> | [`DCANGULAR`](DCANGULAR-Command) | — | Adds a dimensional constraint for the angle between two lines, the angle of an arc, or the angle between three points. |
|  | [`DCCONVERT`](DCCONVERT-Command) | — | Converts associative dimensions into dimensional constraints. |
| <img src="images/icons/constrain/distance.svg" width="20" alt=""> | [`DCDIAMETER`](DCDIAMETER-Command) | — | Adds a dimensional constraint for the diameter of a circle or arc. |
|  | [`DCDISPLAY`](DCDISPLAY-Command) | — | Shows or hides the dynamic dimensional constraints of the selected objects. |
|  | [`DCE`](DCE-Command) | — | Same as `DIMCENTER`. |
|  | [`DCFORM`](DCFORM-Command) | — | Switches dimensional constraints between the dynamic and annotational forms, or sets the form for new ones. |
|  | [`DCHIDE`](DCHIDE-Command) | — | Hides the dimensional constraints of the selected objects. |
|  | [`DCHIDEALL`](DCHIDEALL-Command) | — | Hides all dimensional constraints in the drawing. |
| <img src="images/icons/constrain/distance.svg" width="20" alt=""> | [`DCHORIZONTAL`](DCHORIZONTAL-Command) | — | Adds a dimensional constraint for the horizontal (X) distance between two points. |
| <img src="images/icons/constrain/distance.svg" width="20" alt=""> | [`DCLINEAR`](DCLINEAR-Command) | — | Adds a dimensional constraint for the horizontal or vertical distance between two points. |
| <img src="images/icons/constrain/distance.svg" width="20" alt=""> | [`DCONSTRAINT`](DCONSTRAINT-Command) | — | Constrains the length of a selected line or the size of a selected circle or arc to a value you enter. |
| <img src="images/icons/constrain/distance.svg" width="20" alt=""> | [`DCRADIUS`](DCRADIUS-Command) | — | Adds a dimensional constraint for the radius of a circle or arc. |
|  | [`DCSHOW`](DCSHOW-Command) | — | Shows the dimensional constraints of the selected objects. |
|  | [`DCSHOWALL`](DCSHOWALL-Command) | — | Shows all dimensional constraints in the drawing. |
| <img src="images/icons/constrain/distance.svg" width="20" alt=""> | [`DCVERTICAL`](DCVERTICAL-Command) | — | Adds a dimensional constraint for the vertical (Y) distance between two points. |
| <img src="images/icons/color_palette.svg" width="20" alt=""> | [`DDCOLOR`](DDCOLOR-Command) | — | Same as `COLOR`. |
|  | [`DDEDIT`](DDEDIT-Command) | `ED` | Edits the text of a single-line text, multiline text, attribute, dimension or leader in place. |
|  | [`DDIM`](DDIM-Command) | — | Same as `DIMSTYLE`. |
|  | [`DDPTYPE`](DDPTYPE-Command) | — | Same as `PTYPE`. |
| <img src="images/icons/options_tool.svg" width="20" alt=""> | [`DDUNITS`](DDUNITS-Command) | — | Same as `UNITS`. |
|  | [`DE`](DE-Command) | — | Same as `DESELECT`. |
|  | [`DELCONSTRAINT`](DELCONSTRAINT-Command) | — | Removes all geometric and dimensional constraints from the selected objects. |
|  | [`DESELALL`](DESELALL-Command) | — | Same as `DESELECT`. |
|  | [`DESELECT`](DESELECT-Command) | `DE` | Clears the current selection. |
|  | [`DGNADJUST`](DGNADJUST-Command) | — | Changes the fade, contrast and monochrome display of DGN underlays. |
|  | [`DGNATTACH`](DGNATTACH-Command) | — | Attaches a DGN file to the drawing as an underlay. |
|  | [`DGNCLIP`](DGNCLIP-Command) | — | Sets, turns on or off, or deletes the clipping boundary of a DGN underlay. |
|  | [`DGNIMPORT`](DGNIMPORT-Command) | — | Imports the elements of a DGN file as drawing objects. |
|  | [`DIM`](DIM-Command) | — | Creates many kinds of dimensions in one command; the kind follows the object or points you pick. |
|  | [`DIMALIGNED`](DIMALIGNED-Command) | `DAL` | Creates a linear dimension parallel to the line between its two extension line origins. |
|  | [`DIMANGULAR`](DIMANGULAR-Command) | `DAN` | Measures the angle between two lines, the angle of an arc, an angle on a circle, or an angle given by three points. |
|  | [`DIMARC`](DIMARC-Command) | — | Measures the length along an arc or a polyline arc segment. |
|  | [`DIMBASELINE`](DIMBASELINE-Command) | `DBA` | Creates a series of dimensions that all start from the same first extension line as a base dimension. |
|  | [`DIMBREAK`](DIMBREAK-Command) | `DBR` | Adds or removes breaks in dimension and extension lines where other objects cross them. |
|  | [`DIMCENTER`](DIMCENTER-Command) | `DCE` | Draws a simple cross of two lines at the center of a circle or an arc. |
| <img src="images/icons/constrain/distance.svg" width="20" alt=""> | [`DIMCONSTRAINT`](DIMCONSTRAINT-Command) | — | Asks for a dimensional constraint type and then runs the matching constraint command. |
|  | [`DIMCONTINUE`](DIMCONTINUE-Command) | `DCO` | Creates a chain of dimensions, each starting at the second extension line of the one before. |
|  | [`DIMDIAMETER`](DIMDIAMETER-Command) | `DDI` | Creates a diameter dimension for a circle or an arc. |
|  | [`DIMDISASSOCIATE`](DIMDISASSOCIATE-Command) | — | Removes the association between dimensions and the objects they measure. |
|  | [`DIMEDIT`](DIMEDIT-Command) | `DED` | Resets, replaces or rotates dimension text, or slants the extension lines of dimensions. |
|  | [`DIMINSPECT`](DIMINSPECT-Command) | — | Adds or removes an inspection frame, with a label and an inspection rate, on dimensions. |
|  | [`DIMJOG`](DIMJOG-Command) | — | Same as `DIMJOGGED`. |
|  | [`DIMJOGGED`](DIMJOGGED-Command) | `DJO`, `JOG` | Creates a jogged radius dimension, for arcs and circles whose center is far away or off the sheet. |
|  | [`DIMJOGLINE`](DIMJOGLINE-Command) | `DJL` | Adds a jog line to a linear or aligned dimension, or removes it. |
|  | [`DIMLINEAR`](DIMLINEAR-Command) | `DLI` | Creates a horizontal, vertical or rotated linear dimension. |
| <img src="images/icons/dim_ordinate.svg" width="20" alt=""> | [`DIMORDINATE`](DIMORDINATE-Command) | `DOR` | Creates an ordinate dimension that shows the X or Y distance of a point from the origin of the current UCS. |
|  | [`DIMOVERRIDE`](DIMOVERRIDE-Command) | — | Overrides dimension style settings on selected dimensions without changing the style, or clears those overrides. |
|  | [`DIMRADIUS`](DIMRADIUS-Command) | `DRA` | Creates a radius dimension for a circle or an arc. |
|  | [`DIMREASSOCIATE`](DIMREASSOCIATE-Command) | — | Ties selected dimensions to points or objects in the drawing, so they update when that geometry changes. |
|  | [`DIMSPACE`](DIMSPACE-Command) | — | Spaces linear and aligned dimensions evenly from a base dimension, or lines them up. |
|  | [`DIMSTYLE`](DIMSTYLE-Command) | `D` | Opens the Dimension Style Manager, where you create, edit, compare and set the current dimension style. |
|  | [`DIMTED`](DIMTED-Command) | — | Same as `DIMTEDIT`. |
|  | [`DIMTEDIT`](DIMTEDIT-Command) | — | Moves, justifies, resets or rotates the text of a dimension. |
|  | [`DIST`](DIST-Command) | `DI` | Measures the distance and angles between two points, and their X, Y and Z offsets. |
|  | [`DIVIDE`](DIVIDE-Command) | `DIV` | Places point objects or blocks at equal spacing along an object, splitting it into a given number of segments. |
|  | [`DJO`](DJO-Command) | — | Same as `DIMJOGGED`. |
| <img src="images/icons/donate.svg" width="20" alt=""> | [`DONATE`](DONATE-Command) | — | Opens the project's donation page in your web browser. |
|  | [`DONUT`](DONUT-Command) | `DO` | Draws filled rings or filled circles from an inside and an outside diameter. |
|  | [`DRAWORDER`](DRAWORDER-Command) | `DR` | Changes which overlapping objects are drawn on top: bring them to the front, send them to the back, or put them above or under other objects. |
|  | [`DSETTINGS`](DSETTINGS-Command) | `DS` | Opens the Drafting Settings dialog for snap and grid, polar tracking, object snaps, dynamic input, quick properties and selection cycling. |
|  | [`DSPACE`](DSPACE-Command) | — | Same as `DIMSPACE`. |
|  | [`DVIEW`](DVIEW-Command) | `DV` | Turns the view about its line of sight by a twist angle. |
|  | [`DWFADJUST`](DWFADJUST-Command) | — | Changes the fade, contrast and monochrome display of DWF underlays. |
|  | [`DWFATTACH`](DWFATTACH-Command) | — | Attaches a sheet of a DWF or DWFx file to the drawing as an underlay. |
|  | [`DWFCLIP`](DWFCLIP-Command) | — | Clips a DWF underlay to a rectangular or polygonal boundary, or turns its clipping on, off or removes it. |
|  | [`DWGPROP`](DWGPROP-Command) | — | Same as `DWGPROPS`. |
|  | [`DWGPROPS`](DWGPROPS-Command) | — | Shows file information for the current drawing and lets you edit its title, subject, author, keywords, comments, hyperlink base and custom properties. |
| <img src="images/icons/options_tool.svg" width="20" alt=""> | [`DWGUNITS`](DWGUNITS-Command) | — | Changes the unit the drawing is measured in and scales model space so every object keeps its real size. |

## E

| | Command | Aliases | What it does |
|---|---|---|---|
|  | [`EATTEXT`](EATTEXT-Command) | — | Same as `DATAEXTRACTION`. |
| <img src="images/icons/constrain/equal.svg" width="20" alt=""> | [`ECONSTRAINT`](ECONSTRAINT-Command) | — | Applies an equal constraint: lines and straight polyline segments get the same length, circles and arcs the same radius. |
| <img src="images/icons/constrain/equal_distance.svg" width="20" alt=""> | [`EDCONSTRAINT`](EDCONSTRAINT-Command) | — | Applies an equal-distance constraint, so the distance between two points stays the same as the distance between two other points. |
|  | [`EDGE`](EDGE-Command) | — | Shows or hides individual edges of 3D faces. |
|  | [`ELLIPSE`](ELLIPSE-Command) | `EL` | Draws an ellipse or an elliptical arc from its center, axis endpoints and minor axis. |
| <img src="images/icons/erase.svg" width="20" alt=""> | [`ERASE`](ERASE-Command) | `E` | Removes the selected objects from the drawing. |
|  | [`ETRANSMIT`](ETRANSMIT-Command) | `ZIP` | Same as `ARCHIVE`. |
|  | [`EXIT`](EXIT-Command) | — | Closes the program, asking first about drawings with unsaved changes. |
| <img src="images/icons/explode.svg" width="20" alt=""> | [`EXPLODE`](EXPLODE-Command) | `X` | Breaks compound objects such as polylines, blocks, dimensions and hatches into simple objects. |
|  | [`EXPORT`](EXPORT-Command) | `EXP` | Exports the current layout or model space straight to a PDF or SVG file, using the current plot settings. |
|  | [`EXPORTPDF`](EXPORTPDF-Command) | `EPDF` | Exports the current layout or model space straight to a PDF file, using the current plot settings. |
|  | [`EXPORTSTEP`](EXPORTSTEP-Command) | — | Exports the 3D objects of the drawing to a faceted STEP file. |
|  | [`EXPORTSTL`](EXPORTSTL-Command) | — | Exports the 3D objects of the drawing to a binary STL file. |
|  | [`EXPORTSVG`](EXPORTSVG-Command) | — | Exports the current layout or model space straight to an SVG file, using the current plot settings. |
|  | [`EXTEND`](EXTEND-Command) | `EX` | Extends lines, arcs, open polylines and other open curves to meet boundary edges. |
| <img src="images/icons/blocks/insert.svg" width="20" alt=""> | [`EXTERNALREFERENCES`](EXTERNALREFERENCES-Command) | `ER` | Opens the External References panel, which lists and manages the drawings, images and underlays attached to the drawing. |
| <img src="images/icons/blocks/insert.svg" width="20" alt=""> | [`EXTERNALREFERENCESCLOSE`](EXTERNALREFERENCESCLOSE-Command) | — | Closes the External References panel. |
|  | [`EXTRIM`](EXTRIM-Command) | — | Trims every object on one side of a cutting boundary in a single step. |
|  | [`EXTRUDE`](EXTRUDE-Command) | `EXT` | Creates a 3D solid or surface by extruding closed or open 2D profiles. |

## F

| | Command | Aliases | What it does |
|---|---|---|---|
|  | [`FBXEXPORT`](FBXEXPORT-Command) | — | Exports the 3D objects of the drawing to a binary FBX file for visualization tools. |
|  | [`FI`](FI-Command) | — | Same as `FILTER`. |
| <img src="images/icons/text.svg" width="20" alt=""> | [`FIELD`](FIELD-Command) | — | Opens the Field dialog and places the chosen field as multiline text that updates itself. |
|  | [`FILLET`](FILLET-Command) | `F` | Rounds the corner between two objects with an arc of a set radius, or rounds every corner of a polyline. |
|  | [`FILLETEDGE`](FILLETEDGE-Command) | — | Rounds the edges of a 3D solid with a fillet of a set radius. |
|  | [`FILTER`](FILTER-Command) | `FI` | Opens the Filter dialog to select objects that match a set of conditions, combined with all/any logic and groups. |
|  | [`FIND`](FIND-Command) | — | Opens the Find and Replace dialog to search for text in the drawing and replace it. |
|  | [`FINDNONPURGEABLE`](FINDNONPURGEABLE-Command) | — | Lists on the command line the layers, linetypes, text styles and blocks that are in use and so cannot be purged. |
|  | [`FINISHSKETCH`](FINISHSKETCH-Command) | — | Ends the sketch started with CREATESKETCH and restores the UCS and snap setting it changed. |
| <img src="images/icons/spline.svg" width="20" alt=""> | [`FITSPLINE`](FITSPLINE-Command) | — | Same as `SPLINEFIT`. |
|  | [`FLATSHOT`](FLATSHOT-Command) | `FSHOT` | Draws the edges of the selected 3D solids as 2D lines on the XY plane at Z=0. |
|  | [`FLATTEN`](FLATTEN-Command) | — | Moves the selected objects onto the XY plane at Z=0. |
|  | [`FROM`](FROM-Command) | — | Locates a point at an offset from a base point while another command asks for a point. |
| <img src="images/icons/constrain/fixed.svg" width="20" alt=""> | [`FXCONSTRAINT`](FXCONSTRAINT-Command) | — | Applies a fixed constraint that locks a point, or a whole object, at its current position. |

## G

| | Command | Aliases | What it does |
|---|---|---|---|
| <img src="images/icons/constrain/coincident.svg" width="20" alt=""> | [`GCCOINCIDENT`](GCCOINCIDENT-Command) | — | Applies a coincident constraint that keeps two points together, or keeps a point on a curve. |
| <img src="images/icons/constrain/colinear.svg" width="20" alt=""> | [`GCCOLLINEAR`](GCCOLLINEAR-Command) | — | Applies a collinear constraint that makes two lines lie on the same infinite line. |
| <img src="images/icons/constrain/concentric.svg" width="20" alt=""> | [`GCCONCENTRIC`](GCCONCENTRIC-Command) | — | Makes two circles, arcs, ellipses or polyline arc segments share the same center. |
| <img src="images/icons/constrain/equal.svg" width="20" alt=""> | [`GCEQUAL`](GCEQUAL-Command) | — | Makes lines or polyline segments the same length, or circles and arcs the same radius. |
| <img src="images/icons/constrain/fixed.svg" width="20" alt=""> | [`GCFIX`](GCFIX-Command) | — | Locks a point or a whole object in place so other constraints cannot move it. |
|  | [`GCHIDE`](GCHIDE-Command) | — | Hides the geometric constraint bars of the selected objects. |
|  | [`GCHIDEALL`](GCHIDEALL-Command) | — | Hides the geometric constraint bars of every object in the current space. |
| <img src="images/icons/constrain/horizontal.svg" width="20" alt=""> | [`GCHORIZONTAL`](GCHORIZONTAL-Command) | — | Makes a line, polyline segment, text or ellipse axis, or the line through two points, parallel to the X axis of the current coordinate system. |
| <img src="images/icons/constrain/parallel.svg" width="20" alt=""> | [`GCPARALLEL`](GCPARALLEL-Command) | — | Makes the second of two objects parallel to the first. |
| <img src="images/icons/constrain/perpendicular.svg" width="20" alt=""> | [`GCPERPENDICULAR`](GCPERPENDICULAR-Command) | — | Makes the second of two objects perpendicular to the first. |
|  | [`GCRESET`](GCRESET-Command) | — | Shows again the geometric constraint bars of the selected objects. |
|  | [`GCSHOW`](GCSHOW-Command) | — | Shows the geometric constraint bars of the selected objects. |
|  | [`GCSHOWALL`](GCSHOWALL-Command) | — | Shows the geometric constraint bars of every object in the current space. |
| <img src="images/icons/constrain/smooth.svg" width="20" alt=""> | [`GCSMOOTH`](GCSMOOTH-Command) | — | Joins the end of an open spline to the end of another curve with curvature continuity. |
| <img src="images/icons/constrain/symmetric.svg" width="20" alt=""> | [`GCSYMMETRIC`](GCSYMMETRIC-Command) | — | Makes two objects or two points symmetric about a line. |
| <img src="images/icons/constrain/tangent.svg" width="20" alt=""> | [`GCTANGENT`](GCTANGENT-Command) | — | Makes two curves tangent to each other. |
| <img src="images/icons/constrain/vertical.svg" width="20" alt=""> | [`GCVERTICAL`](GCVERTICAL-Command) | — | Makes a line, polyline segment, text or ellipse axis, or the line through two points, parallel to the Y axis of the current coordinate system. |
|  | [`GEOMCONSTRAINT`](GEOMCONSTRAINT-Command) | — | Asks which geometric constraint to apply, then runs that constraint command. |
|  | [`GRADIENT`](GRADIENT-Command) | `GD` | Fills enclosed areas or selected closed objects with a one-color or two-color gradient. |
|  | [`GRAPHICATTRIBUTES`](GRAPHICATTRIBUTES-Command) | — | Shows or hides the Graphic Attributes palette, which sets the line attributes and fill of the selected objects. |
|  | [`GRID`](GRID-Command) | — | Turns the reference grid on or off in the drawing area. |
| <img src="images/icons/group.svg" width="20" alt=""> | [`GROUP`](GROUP-Command) | `G` | Creates a named group from the selected objects, or lists, renames and edits groups. |

## H

| | Command | Aliases | What it does |
|---|---|---|---|
|  | [`HATCH`](HATCH-Command) | `BH`, `H` | Fills enclosed areas or selected closed objects with a hatch pattern, a solid fill or a gradient. |
|  | [`HATCHEDIT`](HATCHEDIT-Command) | `HE` | Changes the pattern, scale, angle, origin, style, properties or boundary of an existing hatch. |
|  | [`HATCHTOBACK`](HATCHTOBACK-Command) | `HB` | Sends every hatch in the current space behind all other objects. |
|  | [`HB`](HB-Command) | — | Same as `HATCHTOBACK`. |
| <img src="images/icons/line.svg" width="20" alt=""> | [`HELIX`](HELIX-Command) | — | Creates a 3D helix, or a flat spiral when the height is zero. |
|  | [`HELP`](HELP-Command) | — | Opens the wiki help in your web browser, at the page of the running command or of the name you type. |
|  | [`HI`](HI-Command) | — | Same as `HIDE`. |
|  | [`HIDE`](HIDE-Command) | `HI` | Shows the active viewport with hidden lines removed. |
|  | [`HIDEOBJECTS`](HIDEOBJECTS-Command) | — | Hides the selected objects for the current session until you run `UNISOLATEOBJECTS`. |
|  | [`HORIZONTAL`](HORIZONTAL-Command) | — | Splits the drawing area into two viewports. |
| <img src="images/icons/ui/arrow_long_right.svg" width="20" alt=""> | [`HYPERLINK`](HYPERLINK-Command) | — | Attaches a link to a file, a web page or a view of this drawing to the selected objects, or edits the link they have. |
|  | [`HYPERLINKOPTIONS`](HYPERLINKOPTIONS-Command) | — | Turns the hyperlink cursor, tooltip and shortcut menu on or off. |

## I

| | Command | Aliases | What it does |
|---|---|---|---|
|  | [`ID`](ID-Command) | — | Shows the X, Y and Z coordinates of a point you pick. |
|  | [`IM`](IM-Command) | — | Same as `IMAGEATTACH`. |
|  | [`IMAGE`](IMAGE-Command) | — | Same as `IMAGEATTACH`. |
|  | [`IMAGEADJUST`](IMAGEADJUST-Command) | `IAD` | Sets the brightness, contrast and fade of the selected raster images in a window with a preview. |
|  | [`IMAGEATTACH`](IMAGEATTACH-Command) | `IAT` | Places a raster image in the drawing as a reference to the image file. |
|  | [`IMAGECLIP`](IMAGECLIP-Command) | `ICL` | Clips a raster image to a rectangular or polygonal boundary, or turns its clipping on, off or removes it. |
|  | [`IMAGEEMBED`](IMAGEEMBED-Command) | — | Places a raster image inside the drawing, so the drawing carries the picture without the image file. |
|  | [`IMPORT`](IMPORT-Command) | — | Imports a file of another format (PDF, DGN, WMF, SVG, 3DS, SAT, IGES or STEP) into the drawing, choosing the importer by format. |
|  | [`IMPORTOBJ`](IMPORTOBJ-Command) | — | Imports the mesh from a Wavefront OBJ file into the drawing as a 3D object. |
|  | [`INF`](INF-Command) | — | Same as `INTERFERE`. |
|  | [`INSERT`](INSERT-Command) | `I` | Inserts a block into the drawing from the Blocks palette. |
| <img src="images/icons/paste.svg" width="20" alt=""> | [`INSERTOBJ`](INSERTOBJ-Command) | `IO` | Embeds a picture from a file in the drawing as an OLE object. |
|  | [`INTERFERE`](INTERFERE-Command) | `INF` | Creates a new solid from the overlap of two selected solids and keeps both originals. |
|  | [`INTERSECT`](INTERSECT-Command) | `IN` | Replaces two or more overlapping solids, regions or coplanar surfaces with the shape they have in common. |
|  | [`ISODRAFT`](ISODRAFT-Command) | — | Turns isometric drafting on or off. |
|  | [`ISOLATEOBJECTS`](ISOLATEOBJECTS-Command) | — | Hides every object except the selected ones for the current session, until you run `UNISOLATEOBJECTS`. |
|  | [`ISOPLANE`](ISOPLANE-Command) | — | Switches the isometric drafting plane between Left, Top and Right. |

## J

| | Command | Aliases | What it does |
|---|---|---|---|
|  | [`JOIN`](JOIN-Command) | `J` | Joins lines, arcs, open polylines and open splines that meet end to end into one object. |
|  | [`JUSTIFYTEXT`](JUSTIFYTEXT-Command) | — | Changes the justification point of text and multiline text without moving the text. |

## L

| | Command | Aliases | What it does |
|---|---|---|---|
|  | [`LA`](LA-Command) | — | Same as `LAYER`. |
|  | [`LANDXMLIMPORT`](LANDXMLIMPORT-Command) | — | Imports the survey points of a LandXML file as point objects. |
| <img src="images/icons/layers/panel.svg" width="20" alt=""> | [`LAS`](LAS-Command) | — | Same as `LAYERSTATE`. |
| <img src="images/icons/layers/laycur.svg" width="20" alt=""> | [`LAYCUR`](LAYCUR-Command) | — | Moves the selected objects to the current layer. |
| <img src="images/icons/layers/panel.svg" width="20" alt=""> | [`LAYDEL`](LAYDEL-Command) | — | Deletes a layer and erases every object on it. |
| <img src="images/icons/layers/panel.svg" width="20" alt=""> | [`LAYER`](LAYER-Command) | — | Lists the drawing's layers on the command line, or changes layers with a typed subcommand such as `LAYER NEW <name>`. |
| <img src="images/icons/layers/panel.svg" width="20" alt=""> | [`LAYERS`](LAYERS-Command) | `LA` | Opens the Layer Manager palette, where you create, rename, delete and change layers. |
| <img src="images/icons/layers/panel.svg" width="20" alt=""> | [`LAYERSTATE`](LAYERSTATE-Command) | — | Opens the Layer States Manager, where you save, restore, edit and delete named sets of layer settings. |
| <img src="images/icons/layers/layfrz.svg" width="20" alt=""> | [`LAYFRZ`](LAYFRZ-Command) | — | Freezes the layers of the objects you select. |
| <img src="images/icons/layers/layiso.svg" width="20" alt=""> | [`LAYISO`](LAYISO-Command) | — | Isolates the layers of the selected objects by turning off, or locking, every other layer. |
| <img src="images/icons/layers/laylck.svg" width="20" alt=""> | [`LAYLCK`](LAYLCK-Command) | — | Locks the layers of the objects you select. |
| <img src="images/icons/layers/laymatch.svg" width="20" alt=""> | [`LAYMATCH`](LAYMATCH-Command) | — | Moves the selected objects to the layer of an object you pick. |
| <img src="images/icons/layers/laymatch.svg" width="20" alt=""> | [`LAYMCH`](LAYMCH-Command) | — | Same as `LAYMATCH`. |
| <img src="images/icons/layers/laymcur.svg" width="20" alt=""> | [`LAYMCUR`](LAYMCUR-Command) | — | Makes the layer of an object you pick the current layer. |
| <img src="images/icons/layers/panel.svg" width="20" alt=""> | [`LAYMRG`](LAYMRG-Command) | — | Moves every object on the layers you choose onto a target layer, then deletes the emptied layers. |
| <img src="images/icons/layers/layoff.svg" width="20" alt=""> | [`LAYOFF`](LAYOFF-Command) | — | Turns off the layer of each object you pick. |
| <img src="images/icons/layers/layon.svg" width="20" alt=""> | [`LAYON`](LAYON-Command) | — | Turns on every layer in the drawing. |
|  | [`LAYOUT`](LAYOUT-Command) | — | Creates, copies, renames, deletes, lists or switches layouts from the command line. |
|  | [`LAYOUTMANAGER`](LAYOUTMANAGER-Command) | — | Opens the Layout Manager dialog, where you create, rename, delete, reorder and switch layouts. |
|  | [`LAYOUTPANEL`](LAYOUTPANEL-Command) | — | Same as `LAYOUTMANAGER`. |
| <img src="images/icons/layers/laythw.svg" width="20" alt=""> | [`LAYTHW`](LAYTHW-Command) | — | Thaws every frozen layer in the drawing. |
| <img src="images/icons/layers/panel.svg" width="20" alt=""> | [`LAYTRANS`](LAYTRANS-Command) | — | Translates the drawing's layers onto the layers of another drawing or standards file, moving every object across. |
| <img src="images/icons/layers/layulk.svg" width="20" alt=""> | [`LAYULK`](LAYULK-Command) | — | Unlocks the layers of the objects you select. |
| <img src="images/icons/layers/layuniso.svg" width="20" alt=""> | [`LAYUNISO`](LAYUNISO-Command) | — | Restores the layers that the last `LAYISO` turned off or locked. |
| <img src="images/icons/layers/laywalk.svg" width="20" alt=""> | [`LAYWALK`](LAYWALK-Command) | — | Opens the Layer Walk palette, where you pick layers in a list and see only the objects on them. |
| <img src="images/icons/constrain/colinear.svg" width="20" alt=""> | [`LCONSTRAINT`](LCONSTRAINT-Command) | — | Adds a collinear constraint, which makes a second object lie on the same line as the first. |
|  | [`LEADER`](LEADER-Command) | `LEAD` | Draws a leader line with an arrowhead, and an optional text annotation at its end. |
|  | [`LENGTHEN`](LENGTHEN-Command) | `LEN` | Changes the length of lines, arcs, elliptical arcs, splines and polylines, or the included angle of arcs. |
|  | [`LI`](LI-Command) | — | Same as `LIST`. |
|  | [`LIMITS`](LIMITS-Command) | — | Sets the drawing limits rectangle of the current space, and turns limits checking on or off. |
| <img src="images/icons/line.svg" width="20" alt=""> | [`LINE`](LINE-Command) | `L` | Draws a series of connected straight line segments; each segment is a separate line object. |
| <img src="images/icons/bylayer.svg" width="20" alt=""> | [`LINETYPE`](LINETYPE-Command) | `LT` | Lists the drawing's linetypes, loads linetypes from a file, or sets the current linetype. |
|  | [`LIST`](LIST-Command) | `LI` | Shows the type, handle, layer, color, linetype and main geometry of the selected objects on the command line. |
| <img src="images/icons/layers/panel.svg" width="20" alt=""> | [`LMAN`](LMAN-Command) | — | Same as `LAYERSTATE`. |
|  | [`LOFT`](LOFT-Command) | — | Creates a 3D solid or surface through a series of cross-section curves, optionally guided by guide curves or a path. |
|  | [`LOGFILEOFF`](LOGFILEOFF-Command) | — | Stops writing the command line to the log file and shows where the file is. |
|  | [`LOGFILEON`](LOGFILEON-Command) | — | Starts writing everything the command line shows to a log file. |

## M

| | Command | Aliases | What it does |
|---|---|---|---|
|  | [`M2P`](M2P-Command) | — | Same as `MTP`. |
|  | [`MASSPROP`](MASSPROP-Command) | — | Lists volume, centroid and inertia values of selected 3D solids, and area, perimeter and centroid of selected 2D curves. |
| <img src="images/icons/match_prop.svg" width="20" alt=""> | [`MATCHPROP`](MATCHPROP-Command) | `MA` | Copies properties such as layer, color, linetype, text, dimension and hatch settings from one source object to other objects. |
|  | [`MEA`](MEA-Command) | — | Same as `MEASUREGEOM`. |
|  | [`MEASURE`](MEASURE-Command) | `ME` | Places points or blocks along an object at a fixed distance from each other. |
|  | [`MEASUREANGLE`](MEASUREANGLE-Command) | — | Measures the angle at a vertex between two points, or the smaller angle between two lines. |
| <img src="images/icons/line.svg" width="20" alt=""> | [`MEASUREGEOM`](MEASUREGEOM-Command) | `MEA` | Measures distance, radius, angle, area or volume, or shows live measurements as you move the cursor over geometry. |
|  | [`MEASURERADIUS`](MEASURERADIUS-Command) | — | Shows the radius and diameter of an arc, circle or circular region edge. |
| <img src="images/icons/blocks/insert.svg" width="20" alt=""> | [`MINSERT`](MINSERT-Command) | — | Inserts a block as a rectangular array of rows and columns held in one block reference. |
| <img src="images/icons/mirror.svg" width="20" alt=""> | [`MIRROR`](MIRROR-Command) | `MI` | Creates a mirrored copy of selected objects across a line defined by two points, optionally erasing the originals. |
| <img src="images/icons/mirror.svg" width="20" alt=""> | [`MIRROR3D`](MIRROR3D-Command) | — | Same as `3DMIRROR`. |
|  | [`MLEADER`](MLEADER-Command) | `MLD` | Creates a multileader: an arrowhead, a leader line and a landing that point to text or a block. |
|  | [`MLEADERALIGN`](MLEADERALIGN-Command) | `MLA` | Lines up selected multileaders along a line, spreads them evenly, or makes their leader lines parallel. |
|  | [`MLEADERCOLLECT`](MLEADERCOLLECT-Command) | `MLC` | Gathers several block multileaders into one group with a single leader, in a row, a column or wrapped rows. |
|  | [`MLEADEREDIT`](MLEADEREDIT-Command) | `MLE` | Adds leader lines to, or removes leader lines from, an existing multileader. |
|  | [`MLEADERSTYLE`](MLEADERSTYLE-Command) | `MLS` | Opens the Multileader Style manager, where you create, edit and set the current multileader style. |
|  | [`MLEDIT`](MLEDIT-Command) | — | Edits multilines: cleans up crossings, tees and corners, adds or deletes vertices, and cuts or welds the lines. |
|  | [`MLINE`](MLINE-Command) | `ML` | Draws multilines, groups of parallel lines that follow a multiline style. |
|  | [`MLSTYLE`](MLSTYLE-Command) | — | Opens the Multiline Style manager, where you create, edit and set the current multiline style. |
| <img src="images/icons/move.svg" width="20" alt=""> | [`MOVE`](MOVE-Command) | `M` | Moves selected objects by a distance and direction you give with two points or a displacement. |
| <img src="images/icons/constrain/midpoint.svg" width="20" alt=""> | [`MPCONSTRAINT`](MPCONSTRAINT-Command) | — | Adds a geometric constraint that keeps a point at the midpoint of a line or arc. |
| <img src="images/icons/viewport.svg" width="20" alt=""> | [`MS`](MS-Command) | — | Same as `MSPACE`. |
| <img src="images/icons/viewport.svg" width="20" alt=""> | [`MSPACE`](MSPACE-Command) | `MS` | Switches from paper space to model space through a layout viewport. |
|  | [`MTEXT`](MTEXT-Command) | `MT` | Creates a multiline text object in a text box, with paragraphs, columns and rich formatting. |
|  | [`MTP`](MTP-Command) | — | Point-entry modifier that finds the point midway between two points you pick. |
|  | [`MULTIPOINT`](MULTIPOINT-Command) | — | Places point objects one after another until you press Enter or Esc. |
| <img src="images/icons/viewport.svg" width="20" alt=""> | [`MVIEW`](MVIEW-Command) | `MV` | Creates layout viewports on a paper space sheet: rectangular, polygonal, from an object, fitted to the sheet, or from a named view. |
| <img src="images/icons/viewport.svg" width="20" alt=""> | [`MVSETUP`](MVSETUP-Command) | — | Sets a drawing up for plotting: draws a sheet border in model space, or creates, deletes and scales viewports on a layout. |

## N

| | Command | Aliases | What it does |
|---|---|---|---|
|  | [`NAVVCUBE`](NAVVCUBE-Command) | `CUBE` | Shows or hides the ViewCube in the drawing area. |
|  | [`NCOPY`](NCOPY-Command) | — | Copies objects that are nested inside block references or xrefs into the current drawing, without exploding the reference. |
|  | [`NCOPYALL`](NCOPYALL-Command) | — | Same as `NCOPY`. |
|  | [`NEW`](NEW-Command) | — | Starts a new drawing from a template file that you choose. |
|  | [`NEWSHEETSET`](NEWSHEETSET-Command) | — | Opens the Create Sheet Set wizard to make a new sheet set data file (.dst). |
| <img src="images/icons/constrain/normal.svg" width="20" alt=""> | [`NRCONSTRAINT`](NRCONSTRAINT-Command) | — | Adds a normal constraint that keeps a line at right angles to a circle or arc, so the line passes through its center. |

## O

| | Command | Aliases | What it does |
|---|---|---|---|
| <img src="images/icons/add_scale.svg" width="20" alt=""> | [`OBJECTSCALE`](OBJECTSCALE-Command) | — | Opens a dialog where you add or remove annotation scales on one annotative object. |
|  | [`OBJIMPORT`](OBJIMPORT-Command) | — | Imports a polygon mesh from a Wavefront OBJ file into the current drawing. |
| <img src="images/icons/constrain/point_on_curve.svg" width="20" alt=""> | [`OCCONSTRAINT`](OCCONSTRAINT-Command) | — | Adds a point-on-curve constraint that keeps a point of one object on another object. |
| <img src="images/icons/offset.svg" width="20" alt=""> | [`OFFSET`](OFFSET-Command) | `O` | Creates a parallel copy of a line, arc, circle, ellipse, polyline, spline, ray or construction line at a set distance or through a point. |
|  | [`OLELINKS`](OLELINKS-Command) | — | Lists the linked OLE objects in the drawing and their source applications on the command line. |
|  | [`OOPS`](OOPS-Command) | — | Restores the objects removed by the most recent erase, without undoing anything done since. |
|  | [`OP`](OP-Command) | — | Same as `OPTIONS`. |
|  | [`OPEN`](OPEN-Command) | — | Opens an existing DWG, DXF or template drawing in a new tab. |
|  | [`OPENSHEETSET`](OPENSHEETSET-Command) | — | Opens a sheet set data file (.dst) in the Sheet Set Manager. |
| <img src="images/icons/options_tool.svg" width="20" alt=""> | [`OPTIONS`](OPTIONS-Command) | — | Opens the Options dialog, where you set program preferences. |
|  | [`ORTHO`](ORTHO-Command) | — | Turns Ortho mode on or off, so the cursor moves only horizontally or vertically. |
|  | [`OSNAP`](OSNAP-Command) | `OS` | Opens the Drafting Settings dialog on the Object Snap tab, where you choose the running object snaps. |
|  | [`OVERKILL`](OVERKILL-Command) | — | Removes duplicate and overlapping objects from a selection and merges overlapping or end-to-end collinear lines and arcs. |

## P

| | Command | Aliases | What it does |
|---|---|---|---|
|  | [`P`](P-Command) | — | Same as `PAN`. |
| <img src="images/icons/pagesetup.svg" width="20" alt=""> | [`PAGESETUP`](PAGESETUP-Command) | — | Opens the plot dialog for the current layout, where you set the printer, paper size, orientation, plot area, scale and plot style table. |
|  | [`PAN`](PAN-Command) | `P` | Moves the view of the drawing by dragging, without changing the zoom. |
|  | [`PARAMETERS`](PARAMETERS-Command) | — | Opens the Parameters Manager, where you create and edit named parameters and their formulas. |
|  | [`PARAMETERSCLOSE`](PARAMETERSCLOSE-Command) | — | Closes the Parameters Manager. |
|  | [`PASTE`](PASTE-Command) | — | Same as `PASTECLIP`. |
|  | [`PASTEBLOCK`](PASTEBLOCK-Command) | — | Pastes the copied objects as one new block and places a reference to it at a point you pick. |
|  | [`PASTECLIP`](PASTECLIP-Command) | `PC` | Pastes the copied objects into the current space at a point you pick. |
|  | [`PASTEORIG`](PASTEORIG-Command) | — | Pastes the copied objects at the same coordinates they had when you copied them. |
|  | [`PASTESPEC`](PASTESPEC-Command) | — | Pastes the clipboard in a format you choose: as objects, as a block, or as multiline text. |
|  | [`PCEXTRACTCENTERLINE`](PCEXTRACTCENTERLINE-Command) | — | Draws a line along the axis of a cylindrical part of a point cloud, such as a pipe. |
|  | [`PCEXTRACTCORNER`](PCEXTRACTCORNER-Command) | — | Places a point where three planar surfaces of a point cloud meet. |
|  | [`PCEXTRACTEDGE`](PCEXTRACTEDGE-Command) | — | Draws a line where two planar surfaces of a point cloud meet. |
|  | [`PCEXTRACTSECTION`](PCEXTRACTSECTION-Command) | — | Traces the points of a point cloud on a live section plane and draws them as lines or polylines. |
| <img src="images/icons/constrain/parallel.svg" width="20" alt=""> | [`PCONSTRAINT`](PCONSTRAINT-Command) | — | Adds a parallel constraint that keeps one object parallel to another. |
|  | [`PDFADJUST`](PDFADJUST-Command) | — | Adjusts the fade, contrast and monochrome display of PDF underlays. |
|  | [`PDFATTACH`](PDFATTACH-Command) | — | Attaches one or more pages of a PDF file to the drawing as underlays. |
|  | [`PDFCLIP`](PDFCLIP-Command) | — | Clips a PDF underlay to a boundary, or turns, removes or replaces its clipping boundary. |
|  | [`PDFIMPORT`](PDFIMPORT-Command) | — | Turns the vector content of a PDF underlay or PDF file into drawing objects. |
| <img src="images/icons/text.svg" width="20" alt=""> | [`PDFSHXTEXT`](PDFSHXTEXT-Command) | — | Recognises text that was drawn as SHX font strokes in imported PDF geometry and replaces it with multiline text. |
|  | [`PEDIT`](PEDIT-Command) | `PE` | Edits 2D polylines and polygon meshes, and turns lines and arcs into polylines. |
|  | [`PERF`](PERF-Command) | — | Turns the performance panel on or off. |
|  | [`PERSP`](PERSP-Command) | — | Switches the current view to perspective projection. |
|  | [`PERSPECTIVE`](PERSPECTIVE-Command) | — | Sets whether the current view uses perspective (1) or parallel (0) projection. |
|  | [`PLAN`](PLAN-Command) | — | Shows the plan (top) view of the current UCS, a named UCS, or the world coordinate system. |
| <img src="images/icons/polyline.svg" width="20" alt=""> | [`PLINE`](PLINE-Command) | `PL` | Draws a 2D polyline: one object made of connected straight and arc segments, with constant or tapering width. |
|  | [`PLOT`](PLOT-Command) | — | Opens the Plot dialog to print the current layout or model view, or to save it as a PDF or SVG file. |
| <img src="images/icons/pagesetup.svg" width="20" alt=""> | [`PLOTSTYLE`](PLOTSTYLE-Command) | — | Loads, clears or reports the plot style table (CTB) used for plotting. |
| <img src="images/icons/pagesetup.svg" width="20" alt=""> | [`PLOTSTYLEEDITOR`](PLOTSTYLEEDITOR-Command) | — | Opens the plot style editor, where you change the plot colour, lineweight and screening of each colour in a CTB table. |
| <img src="images/icons/pagesetup.svg" width="20" alt=""> | [`PLOTSTYLEPANEL`](PLOTSTYLEPANEL-Command) | — | Same as `PLOTSTYLEEDITOR`. |
|  | [`PLOTWINDOW`](PLOTWINDOW-Command) | `PW` | Sets the plot area to a window you pick in the drawing and opens the Plot dialog. |
|  | [`PLUGINMANAGER`](PLUGINMANAGER-Command) | — | Opens the Plugin Manager, where you install, enable, disable, update and remove plugins. |
|  | [`PLUGINS`](PLUGINS-Command) | — | Same as `PLUGINMANAGER`. |
| <img src="images/icons/point.svg" width="20" alt=""> | [`POINT`](POINT-Command) | `PO` | Places a single point object at the location you pick, then ends. |
|  | [`POINTCLOUDATTACH`](POINTCLOUDATTACH-Command) | — | Attaches a point cloud scan (.rcs) or scan project (.rcp) to the drawing and places it with an insertion point, scale and rotation. |
|  | [`POINTCLOUDCOLORMAP`](POINTCLOUDCOLORMAP-Command) | — | Opens the Point Cloud Color Map dialog, where you edit the color schemes and ranges used to color point clouds by intensity or elevation. |
|  | [`POINTCLOUDCROP`](POINTCLOUDCROP-Command) | — | Crops a point cloud to a rectangle, polygon or circle drawn on the current view, keeping the points inside or outside it. |
|  | [`POINTCLOUDMANAGER`](POINTCLOUDMANAGER-Command) | — | Opens the Point Cloud Manager palette, which lists the scans of the drawing's point clouds and lets you show or hide them. |
|  | [`POINTCLOUDMANAGERCLOSE`](POINTCLOUDMANAGERCLOSE-Command) | — | Closes the Point Cloud Manager palette. |
|  | [`POINTCLOUDSTYLIZE`](POINTCLOUDSTYLIZE-Command) | — | Sets how the selected point clouds are colored: by scan color, object color, intensity, elevation or normal. |
|  | [`POINTCLOUDUNCROP`](POINTCLOUDUNCROP-Command) | — | Removes all crops from a point cloud. |
|  | [`POLAR`](POLAR-Command) | — | Turns polar tracking on or off. |
|  | [`POLY`](POLY-Command) | — | Same as `POLYGON`. |
|  | [`POLYGON`](POLYGON-Command) | `POL` | Draws a regular closed polyline with 3 to 1024 equal sides, sized by a circle or by one edge. |
|  | [`POLYSOLID`](POLYSOLID-Command) | `PSOLID` | Creates a wall-like 3D solid of a set height and width, along a path you draw or along an existing line, arc, circle, ellipse, polyline or spline. |
|  | [`PR`](PR-Command) | — | Same as `PROPERTIES`. |
|  | [`PRESSPULL`](PRESSPULL-Command) | — | Pulls or pushes a bounded area, a planar curve or a planar solid face to create or change 3D solids and surfaces. |
|  | [`PRINT`](PRINT-Command) | — | Same as `PLOT`. |
| <img src="images/icons/plot.svg" width="20" alt=""> | [`PRINTALL`](PRINTALL-Command) | — | Opens the Print All dialog, which outputs several paper layouts at once to one multi-page PDF or to the printer. |
|  | [`PRINTERS`](PRINTERS-Command) | — | Lists on the command line what the system reports about printing: the default printer, every printer it finds, and how a plot reaches them. |
|  | [`PROPERTIES`](PROPERTIES-Command) | `CH`, `MO`, `PR` | Shows or hides the Properties palette, where you view and change the properties of the selected objects. |
|  | [`PROPS`](PROPS-Command) | — | Same as `PROPERTIES`. |
|  | [`PSELECT`](PSELECT-Command) | — | Same as `SELECT`. |
| <img src="images/icons/pagesetup.svg" width="20" alt=""> | [`PSETUPIN`](PSETUPIN-Command) | — | Imports named page setups from another drawing or template into the current drawing. |
| <img src="images/icons/viewport.svg" width="20" alt=""> | [`PSPACE`](PSPACE-Command) | `PS` | Leaves the active layout viewport and returns to paper space on the layout sheet. |
|  | [`PTYPE`](PTYPE-Command) | — | Same as `DDPTYPE`. |
|  | [`PUBLISH`](PUBLISH-Command) | — | Same as `PRINTALL`: outputs several paper layouts at once to one multi-page PDF or to the printer. |
|  | [`PURGE`](PURGE-Command) | `PU` | Removes unused blocks, layers, linetypes and text styles from the drawing. |
|  | [`PYR`](PYR-Command) | — | Same as `PYRAMID`. |
|  | [`PYRAMID`](PYRAMID-Command) | — | Creates a 3D solid pyramid with 3 to 32 sides, pointed or with a flat top. |

## Q

| | Command | Aliases | What it does |
|---|---|---|---|
|  | [`QC`](QC-Command) | — | Same as `QUICKCALC`. |
| <img src="images/icons/constrain/perpendicular.svg" width="20" alt=""> | [`QCONSTRAINT`](QCONSTRAINT-Command) | — | Same as `GCPERPENDICULAR`. |
|  | [`QDIM`](QDIM-Command) | — | Creates a series of dimensions for the selected objects in one step: continuous, staggered, baseline, ordinate, radius or diameter. |
|  | [`QLAYER`](QLAYER-Command) | `VV` | Finds a layer by typing part of its name, then makes it current or moves the selected objects to it. |
|  | [`QLEADER`](QLEADER-Command) | `LE` | Same as `LEADER`. |
|  | [`QNEW`](QNEW-Command) | — | Opens a new drawing tab from the default template, without asking for a template. |
|  | [`QP`](QP-Command) | — | Same as `QUICKPRINT`. |
|  | [`QS`](QS-Command) | — | Same as `QSELECT`. |
|  | [`QSAVE`](QSAVE-Command) | — | Saves the current drawing to its file, without asking for a name. |
|  | [`QSELECT`](QSELECT-Command) | `QS` | Selects objects by type and property values, through the Quick Select panel or a one-line condition. |
|  | [`QUICKCALC`](QUICKCALC-Command) | — | Shows or hides the QuickCalc calculator panel. |
|  | [`QUICKPRINT`](QUICKPRINT-Command) | `QP` | Prints the selected objects to a PDF file with no dialog, framing their extents. |
|  | [`QUICKPROPERTIES`](QUICKPROPERTIES-Command) | — | Turns the Quick Properties panel on or off; when on, it shows the main properties of the selected objects next to the cursor. |
|  | [`QUIT`](QUIT-Command) | — | Same as `EXIT`. |

## R

| | Command | Aliases | What it does |
|---|---|---|---|
|  | [`RAY`](RAY-Command) | — | Draws rays, lines that start at a point and run endlessly in one direction. |
|  | [`RECT`](RECT-Command) | `REC` | Draws a rectangle as a closed polyline from two opposite corners, with optional chamfers, fillets, rotation, width, elevation and thickness. |
|  | [`RECTANG`](RECTANG-Command) | — | Same as `RECT`. |
|  | [`REDO`](REDO-Command) | — | Reverses the last `UNDO`. |
|  | [`REDRAW`](REDRAW-Command) | `R` | Refreshes the display of the current viewport without changing the drawing. |
|  | [`REDRAWALL`](REDRAWALL-Command) | `RA` | Refreshes the display of every viewport without changing the drawing. |
|  | [`REFCLOSE`](REFCLOSE-Command) | — | Ends in-place reference editing, saving or discarding the changes. |
|  | [`REFEDIT`](REFEDIT-Command) | — | Edits a block reference or an external reference in place, in the current drawing. |
|  | [`REFSET`](REFSET-Command) | — | Moves objects into or out of the working set while a reference is being edited in place. |
|  | [`REG`](REG-Command) | — | Same as `REGION`. |
|  | [`REGEN`](REGEN-Command) | `RE` | Rebuilds the display geometry of the drawing from the drawing data. |
|  | [`REGENALL`](REGENALL-Command) | `REA` | Regenerates the drawing; currently does the same as `REGEN`. |
|  | [`REGION`](REGION-Command) | — | Turns closed planar shapes, or connected planar edges that form closed loops, into region objects. |
|  | [`RENAME`](RENAME-Command) | `REN` | Renames layers, blocks, text styles, dimension styles, linetypes, UCSs and views. |
| <img src="images/icons/report.svg" width="20" alt=""> | [`REPORT`](REPORT-Command) | — | Opens a new bug report form on the project's issue tracker in your web browser, with the program version and platform already filled in. |
|  | [`RESETBLOCK`](RESETBLOCK-Command) | — | Resets selected dynamic block references to the default state of their block definition. |
|  | [`REVCLOUD`](REVCLOUD-Command) | — | Draws a revision cloud along a rectangle, a polygon or a freehand path, turns an existing object into a cloud, or reshapes part of a cloud. |
| <img src="images/icons/line.svg" width="20" alt=""> | [`REVERSE`](REVERSE-Command) | — | Reverses the direction of lines, polylines, splines and helices. |
|  | [`REVOLVE`](REVOLVE-Command) | `REV` | Creates a 3D solid or surface by sweeping 2D profiles around an axis. |
|  | [`RIBBON`](RIBBON-Command) | — | Shows the ribbon. |
|  | [`RIBBONCLOSE`](RIBBONCLOSE-Command) | — | Hides the ribbon. |
| <img src="images/icons/rotate.svg" width="20" alt=""> | [`ROTATE`](ROTATE-Command) | `RO` | Rotates selected objects about a base point by an angle or by a reference angle. |
| <img src="images/icons/rotate.svg" width="20" alt=""> | [`ROTATE3D`](ROTATE3D-Command) | — | Same as `3DROTATE`. |

## S

| | Command | Aliases | What it does |
|---|---|---|---|
|  | [`SA`](SA-Command) | — | Same as `SELECTALL`. |
|  | [`SAVE`](SAVE-Command) | — | Saves the current drawing to its file. |
|  | [`SAVEALL`](SAVEALL-Command) | — | Saves every open drawing that already has a file, without closing any of them. |
|  | [`SAVEAS`](SAVEAS-Command) | — | Saves the current drawing under a new file name, location, format or version. |
| <img src="images/icons/scale.svg" width="20" alt=""> | [`SCALE`](SCALE-Command) | `SC` | Enlarges or reduces selected objects about a base point by a scale factor or by reference lengths. |
| <img src="images/icons/scale_list.svg" width="20" alt=""> | [`SCALELISTEDIT`](SCALELISTEDIT-Command) | — | Lists, adds and deletes the annotation scales of the drawing from the command line. |
|  | [`SCALETEXT`](SCALETEXT-Command) | — | Changes the height of selected text and multiline text, each about its own base point. |
|  | [`SCR`](SCR-Command) | — | Same as `SCRIPT`. |
|  | [`SCRIPT`](SCRIPT-Command) | — | Runs the commands in a script (.scr) file, one row after another. |
|  | [`SECTION`](SECTION-Command) | `SEC` | Draws section lines where an axis-aligned plane cuts one selected 3D solid. |
|  | [`SECTIONCULL`](SECTIONCULL-Command) | — | Keeps only what lies inside a section object and removes the rest of the drawing space for good. |
|  | [`SECTIONPLANE`](SECTIONPLANE-Command) | — | Creates a section object that acts as a cutting plane through 3D solids, surfaces and regions, without changing them. |
|  | [`SELECT`](SELECT-Command) | — | Builds a selection set that stays selected and becomes the Previous set for the next command. |
|  | [`SELECTALL`](SELECTALL-Command) | `SA` | Selects every visible object in the current space. |
|  | [`SELECTPREVIOUS`](SELECTPREVIOUS-Command) | — | Selects again the set of objects that the last command started with. |
|  | [`SELECTSIMILAR`](SELECTSIMILAR-Command) | — | Adds to the selection every object of the same type that also matches the chosen properties, such as layer and name. |
|  | [`SELH`](SELH-Command) | — | Same as `SELHANDLES`. |
|  | [`SELHANDLES`](SELHANDLES-Command) | — | Prints a report of the current selection: the space, a count by object type and by block, and the list of object handles. |
|  | [`SELSIM`](SELSIM-Command) | — | Same as `SELECTSIMILAR`. |
|  | [`SETBYLAYER`](SETBYLAYER-Command) | — | Resets the color, linetype, lineweight, transparency, material and plot style of selected objects to ByLayer. |
|  | [`SETVAR`](SETVAR-Command) | `SET` | Reads or changes the value of a system variable from the command line. |
|  | [`SHEETSET`](SHEETSET-Command) | `SSM` | Opens the Sheet Set Manager palette, where you organize the layouts of several drawings into one sheet set. |
|  | [`SHEETSETHIDE`](SHEETSETHIDE-Command) | — | Closes the Sheet Set Manager palette. |
|  | [`SHELL`](SHELL-Command) | — | Hollows a 3D solid into a thin-walled shell of a given thickness, with optional open faces. |
|  | [`SHORTCUTS`](SHORTCUTS-Command) | — | Opens the Keyboard Shortcuts dialog, where you view, add, change and remove key bindings. |
| <img src="images/icons/line.svg" width="20" alt=""> | [`SKETCH`](SKETCH-Command) | — | Draws freehand lines, polylines or splines that follow the cursor while the pen is down. |
|  | [`SL`](SL-Command) | — | Same as `SLICE`. |
|  | [`SLICE`](SLICE-Command) | — | Cuts 3D solids, surfaces or meshes with a plane or a surface, and keeps one side or both. |
|  | [`SNAP`](SNAP-Command) | `SN` | Turns snapping the cursor to the grid on or off. |
| <img src="images/icons/line.svg" width="20" alt=""> | [`SO`](SO-Command) | — | Same as `SOLID`. |
| <img src="images/icons/line.svg" width="20" alt=""> | [`SOLID`](SOLID-Command) | `SO` | Draws filled triangles and quadrilaterals from three or four corner points. |
| <img src="images/icons/line.svg" width="20" alt=""> | [`SOLID2D`](SOLID2D-Command) | — | Same as `SOLID`. |
|  | [`SOLIDCHAMFER`](SOLIDCHAMFER-Command) | — | Same as `CHAMFEREDGE`. |
|  | [`SOLIDEDIT`](SOLIDEDIT-Command) | — | Edits 3D solids; in this version it offers only the Body › Shell option. |
|  | [`SOLIDFILLET`](SOLIDFILLET-Command) | — | Same as `FILLETEDGE`. |
|  | [`SPACEMOUSE`](SPACEMOUSE-Command) | — | Opens the Options dialog on the User Preferences page, where you set up the 3D mouse. |
|  | [`SPACEMOUSE3D`](SPACEMOUSE3D-Command) | — | Sets the 3D mouse to pan, zoom and orbit model views. |
|  | [`SPACEMOUSEAUTO`](SPACEMOUSEAUTO-Command) | — | Sets the 3D mouse to follow the context: pan and zoom on paper sheets, full navigation in model views. |
|  | [`SPACEMOUSEPAN`](SPACEMOUSEPAN-Command) | — | Sets the 3D mouse to pan only. |
|  | [`SPACEMOUSEPANZOOM`](SPACEMOUSEPANZOOM-Command) | — | Sets the 3D mouse to pan and zoom. |
|  | [`SPACEMOUSEPAUSE`](SPACEMOUSEPAUSE-Command) | — | Pauses 3D mouse input, or resumes it when it is paused. |
|  | [`SPELL`](SPELL-Command) | `SP` | Checks the spelling of text, multiline text, block attributes and dimension text in the drawing. |
| <img src="images/icons/sphere3d.svg" width="20" alt=""> | [`SPHERE`](SPHERE-Command) | — | Creates a 3D solid sphere. |
| <img src="images/icons/spline.svg" width="20" alt=""> | [`SPLINE`](SPLINE-Command) | `SPL` | Draws a smooth spline through fit points or from control vertices. |
|  | [`SPLINECV`](SPLINECV-Command) | — | Draws a spline by placing its control vertices. |
| <img src="images/icons/spline.svg" width="20" alt=""> | [`SPLINEDIT`](SPLINEDIT-Command) | `SPE` | Edits a spline: fit points, control vertices, closing, joining, direction, and conversion to a polyline. |
| <img src="images/icons/spline.svg" width="20" alt=""> | [`SPLINEFIT`](SPLINEFIT-Command) | — | Replaces a selected polyline with a smooth spline that passes through its vertices. |
|  | [`SSM`](SSM-Command) | — | Same as `SHEETSET`. |
|  | [`STEPOUT`](STEPOUT-Command) | — | Exports all 3D objects of the drawing to a faceted STEP file. |
|  | [`STLOUT`](STLOUT-Command) | — | Exports all 3D objects of the drawing to a binary STL file. |
|  | [`STPOUT`](STPOUT-Command) | — | Same as `STEPOUT`. |
| <img src="images/icons/stretch.svg" width="20" alt=""> | [`STRETCH`](STRETCH-Command) | `S`, `SS` | Moves the points of objects that fall inside one or more crossing windows, so the objects stretch while points outside stay put. |
|  | [`STYLE`](STYLE-Command) | `ST` | Opens the text style manager, where you create, edit, copy, import and delete text styles and set the current one. |
|  | [`STYLESMANAGER`](STYLESMANAGER-Command) | — | Opens the plot style table editor, where you set the plot color, lineweight and screening for each color index. |
|  | [`SUBTRACT`](SUBTRACT-Command) | `SU` | Removes the volume of one set of solids, regions, surfaces or meshes from another set. |
|  | [`SVGIN`](SVGIN-Command) | — | Imports an SVG file as a new block and lets you place it in the drawing. |
|  | [`SWEEP`](SWEEP-Command) | — | Creates a 3D solid or surface by sweeping one or more profiles along a path curve. |
| <img src="images/icons/constrain/symmetric.svg" width="20" alt=""> | [`SYCONSTRAINT`](SYCONSTRAINT-Command) | — | Same as `GCSYMMETRIC`. |
|  | [`SYNCPVIEWPORTS`](SYNCPVIEWPORTS-Command) | — | Copies the view, scale, snap, grid and frozen layers of the first selected layout viewport to the other selected viewports. |

## T

| | Command | Aliases | What it does |
|---|---|---|---|
|  | [`TABLE`](TABLE-Command) | `TB` | Inserts a table, either empty, from a table style's starting table, from a data link, or from a data extraction. |
|  | [`TABLEDIT`](TABLEDIT-Command) | — | Edits the text of a table cell that you pick. |
|  | [`TABLESTYLE`](TABLESTYLE-Command) | `TS` | Opens the table style manager, where you create, edit, rename and delete table styles. |
|  | [`TCASE`](TCASE-Command) | — | Changes the letter case of selected single-line and multiline text. |
| <img src="images/icons/constrain/tangent.svg" width="20" alt=""> | [`TCONSTRAINT`](TCONSTRAINT-Command) | — | Same as `GCTANGENT`. |
|  | [`TCOUNT`](TCOUNT-Command) | — | Numbers selected single-line text in reading order, replacing the text or adding the number before or after it. |
|  | [`TEDIT`](TEDIT-Command) | — | Same as `TEXTEDIT`. |
|  | [`TEXT`](TEXT-Command) | `DT`, `T` | Creates single-line text; each line you type becomes a separate text object. |
|  | [`TEXTALIGN`](TEXTALIGN-Command) | — | Lines up several text objects along a line, with even, fixed or current spacing. |
|  | [`TEXTEDIT`](TEXTEDIT-Command) | — | Edits the text of a single-line text, multiline text, attribute, dimension, tolerance or multileader in place. |
|  | [`TEXTEDITMODE`](TEXTEDITMODE-Command) | — | Sets whether TEXTEDIT ends after one object or keeps asking for more. |
|  | [`TEXTFIT`](TEXTFIT-Command) | — | Changes the width factor of selected single-line text so each text is exactly as wide as the width you enter. |
|  | [`TEXTMASK`](TEXTMASK-Command) | — | Puts a wipeout mask behind selected text so lines under the text are hidden, or removes such masks. |
|  | [`TEXTTOBACK`](TEXTTOBACK-Command) | — | Sends all text, multiline text and dimensions in the current space to the back of the draw order. |
|  | [`TEXTTOFRONT`](TEXTTOFRONT-Command) | — | Brings all text, multiline text and dimensions in the current space to the front of the draw order. |
|  | [`THICKEN`](THICKEN-Command) | — | Turns surfaces into 3D solids by giving them a thickness. |
|  | [`TOLERANCE`](TOLERANCE-Command) | `TOL` | Opens the Geometric Tolerance dialog and places a feature control frame in the drawing. |
|  | [`TOOLBAR`](TOOLBAR-Command) | — | Lists the ribbon panels you can show as floating toolbars, and shows or hides one by name. |
| <img src="images/icons/tool_palettes.svg" width="20" alt=""> | [`TOOLPALETTES`](TOOLPALETTES-Command) | `TP` | Opens the Tool Palettes panel, where you keep blocks on palette tabs and insert them with one click. |
| <img src="images/icons/tool_palettes.svg" width="20" alt=""> | [`TOOLPALETTESCLOSE`](TOOLPALETTESCLOSE-Command) | — | Closes the Tool Palettes panel. |
|  | [`TORIENT`](TORIENT-Command) | — | Rotates text, multiline text, attribute definitions and block attributes to an angle you give, or flips them so they read upright. |
|  | [`TORUS`](TORUS-Command) | `TOR` | Creates a solid torus (a ring) from a center, a ring radius and a tube radius. |
|  | [`TP`](TP-Command) | — | Same as `TOOLPALETTES`. |
| <img src="images/icons/line.svg" width="20" alt=""> | [`TRACE`](TRACE-Command) | — | Draws a solid-filled band of constant width through the points you pick, stored as a wide polyline. |
|  | [`TRANSPARENCY`](TRANSPARENCY-Command) | — | Turns transparent pixels on or off for selected raster images. |
|  | [`TRIM`](TRIM-Command) | `TR` | Removes the part of an object you click, cut back to where it meets other objects. |
|  | [`TS`](TS-Command) | — | Same as `TABLESTYLE`. |
| <img src="images/icons/mtext.svg" width="20" alt=""> | [`TXT2MTXT`](TXT2MTXT-Command) | — | Combines selected single-line and multiline text into one multiline text object, or turns each text into its own multiline text. |
|  | [`TXTEXP`](TXTEXP-Command) | — | Replaces selected text with polylines that trace the outlines of its characters. |

## U

| | Command | Aliases | What it does |
|---|---|---|---|
|  | [`U`](U-Command) | — | Same as `UNDO`. |
|  | [`UCS`](UCS-Command) | — | Sets the user coordinate system (UCS) you draw in: move its origin, rotate it, align it to a face, object or the view, and save or restore it by name. |
|  | [`UCSICON`](UCSICON-Command) | — | Shows or hides the UCS icon, and sets whether it sits at the UCS origin or in the corner of the view. |
| <img src="images/icons/options_tool.svg" width="20" alt=""> | [`UN`](UN-Command) | — | Same as `UNITS`. |
|  | [`UNDERLAY`](UNDERLAY-Command) | — | Changes fade, contrast, visibility, monochrome and clipping of selected PDF, DWF and DGN underlays. |
|  | [`UNDO`](UNDO-Command) | `U` | Undoes the last action, or the given number of actions. |
| <img src="images/icons/ungroup.svg" width="20" alt=""> | [`UNGROUP`](UNGROUP-Command) | `UG` | Dissolves the groups that contain the selected objects; the objects themselves stay in the drawing. |
|  | [`UNION`](UNION-Command) | `UNI` | Joins two or more 3D solids, regions or surfaces into one object. |
|  | [`UNISOLATEOBJECTS`](UNISOLATEOBJECTS-Command) | `UNHIDE` | Shows again every object hidden by ISOLATEOBJECTS or HIDEOBJECTS, including objects the drawing was saved with as hidden. |
| <img src="images/icons/options_tool.svg" width="20" alt=""> | [`UNITS`](UNITS-Command) | `UN` | Opens the Drawing Units dialog, where you set how lengths and angles are written and what one drawing unit measures. |
| <img src="images/icons/ui/refresh.svg" width="20" alt=""> | [`UPDATEFIELD`](UPDATEFIELD-Command) | — | Recalculates the fields in the selected objects so they show current values. |

## V

| | Command | Aliases | What it does |
|---|---|---|---|
| <img src="images/icons/constrain/vertical.svg" width="20" alt=""> | [`VCONSTRAINT`](VCONSTRAINT-Command) | — | Same as `GCVERTICAL`. |
|  | [`VERTICAL`](VERTICAL-Command) | — | Splits the drawing area into two viewports. |
|  | [`VIEW`](VIEW-Command) | `V` | Saves the current view under a name, and restores, lists or deletes named views. |
|  | [`VISUALSTYLES`](VISUALSTYLES-Command) | `VSM` | Asks for one of the seven visual styles and applies it to the current viewport. |
|  | [`VPCLIP`](VPCLIP-Command) | — | Clips a layout viewport to a closed object or to a polygon you draw, or removes its clip. |
|  | [`VPJOIN`](VPJOIN-Command) | — | Joins the tiled viewports back into a single viewport. |
|  | [`VPLAYER`](VPLAYER-Command) | — | Freezes or thaws layers in the current layout viewport only, or in all viewports of the layout. |
|  | [`VPORTS`](VPORTS-Command) | — | Splits model space into tiled viewports, or creates, saves and restores viewport layouts on a paper layout. |
|  | [`VPSYNC`](VPSYNC-Command) | — | Same as `SYNCPVIEWPORTS`. |
|  | [`VS`](VS-Command) | — | Same as `VSCURRENT`. |

## W

| | Command | Aliases | What it does |
|---|---|---|---|
| <img src="images/icons/blocks/insert.svg" width="20" alt=""> | [`WB`](WB-Command) | — | Same as `WBLOCK`; `-WB` is the same as `-WBLOCK`. |
| <img src="images/icons/blocks/insert.svg" width="20" alt=""> | [`WBLOCK`](WBLOCK-Command) | `W` | Writes selected objects, a block definition or the whole drawing to a new drawing file. |
|  | [`WEBVERSION`](WEBVERSION-Command) | — | Opens the web version of Open CAD Studio in your browser. |
|  | [`WEDGE`](WEDGE-Command) | `WE` | Creates a solid wedge from a rectangular base and a height. |
|  | [`WIPEOUT`](WIPEOUT-Command) | — | Creates a wipeout, a polygon that masks the objects behind it with the background color. |
|  | [`WMFIN`](WMFIN-Command) | — | Imports a Windows metafile (WMF) as a block and places it in the drawing. |
|  | [`WSCURRENT`](WSCURRENT-Command) | — | Switches between the Classic workspace (menu bar and toolbars) and the Ribbon workspace, or shows which one is current. |

## X

| | Command | Aliases | What it does |
|---|---|---|---|
|  | [`XA`](XA-Command) | — | Same as `XATTACH`. |
| <img src="images/icons/blocks/insert.svg" width="20" alt=""> | [`XATTACH`](XATTACH-Command) | `XA` | Attaches a DWG or DXF drawing to the current drawing as an external reference. |
|  | [`XCLIP`](XCLIP-Command) | `XC` | Clips block references and external references to a boundary, or changes or removes an existing clip. |
|  | [`XDATA`](XDATA-Command) | — | Lists, adds or removes extended data (XDATA) on the selected objects. |
|  | [`XLINE`](XLINE-Command) | `XL` | Creates construction lines that run to infinity in both directions. |
|  | [`XOPEN`](XOPEN-Command) | — | Opens the drawing file of a selected external reference in a new tab. |
|  | [`XPLODE`](XPLODE-Command) | — | — |
|  | [`XR`](XR-Command) | — | Same as `XREF`. |
| <img src="images/icons/blocks/insert.svg" width="20" alt=""> | [`XREF`](XREF-Command) | `XR` | Opens the External References palette to attach, reload, unload, detach and bind references. |
|  | [`XRELOAD`](XRELOAD-Command) | — | Reloads all external references of the current drawing from their files. |

## Z

| | Command | Aliases | What it does |
|---|---|---|---|
|  | [`ZOOM`](ZOOM-Command) | `Z` | Enlarges or reduces the view of the drawing in the current viewport. |
|  | [`ZS`](ZS-Command) | — | Zooms by a scale factor given on the same line, same as the Scale option of `ZOOM`. |
