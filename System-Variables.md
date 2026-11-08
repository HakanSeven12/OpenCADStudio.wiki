# System Variables

System variables hold settings for the drawing and for the program. Type a variable's name at the command line to see its value and enter a new one, or use `SETVAR`. Most of them are also set through dialogs (Options, Drafting Settings, Units and so on).

| Variable | Default | Type | What it controls |
|---|---|---|---|
| `ANGBASE` | 0.0 (East) | Real Read/Write | Sets the direction of angle 0.0 relative to the current UCS (0=East, 90=North, 180=West, 270=South). |
| `ANGDIR` | 0 (Counter- Clockwise) | Boolean Read/Write | Sets angle positive direction: 0=Counter-clockwise (mathematical standard), 1=Clockwise (survey standard). |
| `APERTURE` | 10 (Pixels) | Integer Read/Write | Sets the display size of the Object Snap target aperture box in pixels. |
| `AREA` | 0.0 | Real Read-Only | Stores the last calculated surface or perimeter area from AREA, MEASUREGEOM, or MASSPROP. |
| `ATTDIA` | — | — | — |
| `ATTMODE` | — | — | — |
| `ATTREQ` | — | — | — |
| `AUNITS` | 0 (Degrees) | Integer Read/Write | Sets angular units format: 0=Decimal degrees, 1=Degrees/minutes/seconds, 2=Gradians, 3=Radians, 4=Surveyor units (N 45d E). |
| `AUPREC` | 0 | Integer Read/Write | Sets angular units display precision decimal places (0 to 8). |
| `AUTOSNAP` | 63 | Bitmask Read/Write | Controls Osnap visual marker (1), tooltip (2), magnet (4), polar tracking (8), and extension paths (16/32). |
| `BLIPMODE` | — | — | — |
| `CAMERADISPLAY` | — | — | — |
| `CCONSTRAINTFORM` | — | — | — |
| `CDATE` | 20260912.0558 | Real Read-Only | Stores current calendar date and time in decimal format (YYYYMMDD.HHMMSSMSEC). |
| `CELTSCALE` | 1.0 | Real Read/Write | Sets the current entity linetype scale multiplier for newly created objects. |
| `CENTERCROSSGAP` | — | — | — |
| `CENTERCROSSSIZE` | — | — | — |
| `CENTEREXE` | — | — | — |
| `CENTERLAYER` | — | — | — |
| `CENTERLTSCALE` | — | — | — |
| `CENTERLTYPE` | — | — | — |
| `CENTERLTYPEFILE` | — | — | — |
| `CENTERMARKEXE` | — | — | — |
| `CLIPROMPTLINES` | — | — | — |
| `CMDDIA` | 1 (On) | Boolean Read/Write | Controls display of command dialog boxes (e.g. |
| `CMDECHO` | 1 (On) | Boolean Read/Write | Controls whether command prompts and echo outputs are printed to the command line during script execution. |
| `CMLJUST` | — | — | — |
| `CMLSCALE` | — | — | — |
| `CMLSTYLE` | — | — | — |
| `COLORTHEME` | — | — | — |
| `COMMANDLINEFADETIME` | 2 (Seconds) | Integer Read/Write | Sets number of seconds floating semi-transparent command lines remain visible before fading out. |
| `COMMANDLINEOPACITY` | — | — | — |
| `CONSTRAINTBARDISPLAY` | — | — | — |
| `CONSTRAINTBARMODE` | — | — | — |
| `CONSTRAINTINFER` | — | — | — |
| `CONSTRAINTNAMEFORMAT` | — | — | — |
| `CONSTRAINTSOLVEMODE` | — | — | — |
| `COORDS` | — | — | — |
| `CROSSINGAREACOLOR` | 90 (Green) | Integer Read/Write | Specifies the color of the right-to-left crossing selection window. |
| `CURSORSIZE` | 5 (Percent) | Integer Read/Write | Sets the size of the crosshairs as a percentage of the screen size (1 to 100). |
| `CURSORTYPE` | — | — | — |
| `DELOBJ` | 1 | Integer Read/Write | Controls whether source 2D profile linework is retained or deleted when creating 3D solids (0=retain all, 1=delete profiles/paths, 2=delete all source curves). |
| `DGNFRAME` | 1 | Integer Read/Write | Controls underlay frame visibility for attached DGN files. |
| `DGNIMPORTMODE` | — | — | — |
| `DGNOSNAP` | — | — | — |
| `DIMASO` | — | — | — |
| `DIMASSOC` | 2 | Integer Read/Write | Controls dimension associativity: 0=exploded lines/text, 1=non-associative unified dimension, 2=associative (updates automatically when geometry moves or stretches). |
| `DIMCLRD` | 0 (ByBlock) | Integer Read/Write | Assigns color to dimension lines, arrowheads, and leader lines. |
| `DIMCLRE` | 0 (ByBlock) | Integer Read/Write | Assigns color to dimension extension lines. |
| `DIMCLRT` | 0 (ByBlock) | Integer Read/Write | Assigns color to dimension annotation text. |
| `DIMCONTINUEMODE` | — | — | — |
| `DIMLFAC` | 1.0 | Real Read/Write | Sets a global linear scale factor multiplier for all measured dimension distances. |
| `DIMSCALE` | 1.0 | Real Read/Write | Sets overall scale factor applied to dimension variables that specify sizes, distances, or offsets. |
| `DIMSHO` | — | — | — |
| `DIMTXT` | 0.18 | Real Read/Write | Sets the height of dimension text when the active text style does not have a fixed height. |
| `DISPSILH` | 0 (Off) | Boolean Read/Write | Controls display of 3D solid silhouette outlines when in wireframe and hidden visual styles (0=Off, 1=On). |
| `DONUTID` | — | — | — |
| `DONUTOD` | — | — | — |
| `DRAGMODE` | — | — | — |
| `DWFFRAME` | 1 | Integer Read/Write | Controls underlay boundary frames for attached DWF/DWFx underlays. |
| `DWFOSNAP` | — | — | — |
| `DWGNAME` | Drawing1.dwg | String Read-Only | Stores the file name of the currently active drawing document. |
| `DWGPREFIX` | C:\Drawings\ | String Read-Only | Stores the drive and directory folder path of the active drawing document. |
| `DYNCONSTRAINTDISPLAY` | — | — | — |
| `DYNMODE` | — | — | — |
| `ELEVATION` | 0.0 | Real Read/Write | Sets default Z-elevation for newly drawn entities relative to the current UCS plane. |
| `FACETRES` | 0.5 | Real Read/Write | Adjusts smoothness of shaded 3D solids, curves, and rendered views (0.01 to 10.0). |
| `FIELDDISPLAY` | — | — | — |
| `FILEDIA` | 1 (On) | Boolean Read/Write | Controls display of file navigation dialog boxes (1=GUI file picker dialog, 0=command-line prompts only). |
| `FRAME` | 3 | Integer Read/Write | Master override variable that sets IMAGEFRAME, PDFFRAME, WIPEOUTFRAME, and XCLIPFRAME simultaneously in a single command. |
| `GRIDDISPLAY` | 2 | Bitmask Read/Write | Controls grid visual behavior: 1=display beyond drawing limits, 2=adaptive grid, 4=subdivision beyond limits. |
| `GRIDMODE` | 0 (Off) | Boolean Read/Write | Turns grid display on (1) or off (0) in the current viewport. |
| `GRIDUNIT` | 0.5, 0.5 | 2D/3D Point Read/Write | Specifies the grid X and Y spacing for the active viewport. |
| `GRIPCOLOR` | 160 (Blue) | Integer Read/Write | Controls the color of unselected (cold) grips (OCS ACI color index 1-255). |
| `GRIPHOT` | 1 (Red) | Integer Read/Write | Controls the color of selected (hot) active grips. |
| `GRIPHOVER` | 11 (Pink) | Integer Read/Write | Controls the color of a hovered grip before clicking. |
| `GRIPOBJLIMIT` | — | — | — |
| `GRIPS` | 2 | Integer Read/Write | Controls display of selection grips (0=No grips, 1=Grips displayed, 2=Midpoint grips on polyline segments). |
| `GRIPSIZE` | 5 (Pixels) | Integer Read/Write | Sets the size of the unselected grip box in pixels (1 to 255). |
| `HALOGAP` | — | — | — |
| `HIGHLIGHT` | 1 (On) | Boolean Read/Write | Controls whether selected objects are highlighted on screen (0=no highlight, 1=highlighted). |
| `HPASSOC` | — | — | — |
| `HPGAPTOL` | — | — | — |
| `IMAGEFRAME` | 1 | Integer Read/Write | Controls raster image border frames: 0=frame hidden & not plotted; 1=frame displayed & plotted; 2=frame displayed but NOT plotted. |
| `INSUNITS` | 1 (Inches) | Integer Read/Write | Specifies drawing unit value for automatic scaling when inserting blocks or Xrefs (0=Unspecified, 1=Inches, 2=Feet, 4=Millimeters, 5=Centimeters, 6=Meters). |
| `INSUNITSDEFSOURCE` | 1 | Integer Read/Write | Sets source content unit value when INSUNITS is set to 0 (unspecified). |
| `INSUNITSDEFTARGET` | 1 | Integer Read/Write | Sets target drawing unit value when INSUNITS is set to 0 (unspecified). |
| `ISOLINES` | 4 | Integer Read/Write | Specifies number of wireframe contour lines displayed on curved surfaces of 3D solids (0 to 2047). |
| `LAYOUTCREATEVIEWPORT` | — | — | — |
| `LIMCHECK` | — | — | — |
| `LOGFILEMODE` | 0 (Off) | Boolean Read/Write | Writes the command line to a log file (LOGFILEON / LOGFILEOFF). |
| `LOGFILEPATH` | (settings folder)/logs | String Read/Write | Folder the log files go to; `.` restores the default. |
| `LOGINNAME` | (Windows User) | String Read-Only | Stores the operating-system login name. |
| `LTSCALE` | 1.0 | Real Read/Write | Sets global linetype scale factor for all dotted, dashed, and patterned lines across the entire drawing. |
| `LUNITS` | 2 (Decimal) | Integer Read/Write | Sets linear coordinate display unit format: 1=Scientific, 2=Decimal, 3=Engineering (feet & decimal inches), 4=Architectural (feet & fractional inches), 5=Fractional. |
| `LUPREC` | 4 | Integer Read/Write | Sets linear units display precision (decimal places or fractional denominator 0 to 8). |
| `LWDEFAULT` | 25 (0.25mm) | Integer Read/Write | Sets the default lineweight value in hundredths of a millimeter for objects on Default lineweight. |
| `LWDISPLAY` | 0 (Off) | Boolean Read/Write | Controls whether real lineweights (thicknesses) are visually displayed in Model and Paper space. |
| `MAXACTVP` | 64 | Integer Read/Write | Sets maximum number of layout viewports that can be simultaneously active and regenerated. |
| `MENUBAR` | — | — | — |
| `MIRRTEXT` | 0 (Off) | Boolean Read/Write | Controls how the MIRROR command reflects text: 0=retains text reading direction (left-to- right), 1=mirrors text backwards like a mirror image. |
| `MSLTSCALE` | 1 (On) | Boolean Read/Write | Scales linetypes displayed on the model tab by the current annotation scale (CANNOSCALE). |
| `ORTHOMODE` | 0 (Off) | Boolean Read/Write | Constrains cursor movement strictly to horizontal and vertical axes (F8 toggle). |
| `OSMODE` | 4133 | Bitmask Read/Write | Sets running Object Snap (Osnap) modes using bitcode sum (1=Endpoint, 2=Midpoint, 4=Center, 8=Node, 16=Quadrant, 32=Intersection, 64=Insertion, 128=Perpendicular, 256=Tangent, 512=Nearest, 1024=Apparent, 2048=Extension, 4096=Parallel). |
| `OSNAPZ` | — | — | — |
| `PDFFRAME` | 1 | Integer Read/Write | Controls underlay boundary frame display for attached PDF documents (0=hidden, 1=plotted, 2=visible but not plotted). |
| `PDFIMPORTFILTER` | — | — | — |
| `PDFIMPORTIMAGEPATH` | — | — | — |
| `PDFIMPORTLAYERS` | — | — | — |
| `PDFIMPORTMODE` | — | — | — |
| `PDFOSNAP` | — | — | — |
| `PDFSHXBESTFONT` | — | — | — |
| `PDFSHXLAYER` | — | — | — |
| `PDFSHXTEXTSETTINGS` | — | — | — |
| `PELLIPSE` | — | — | — |
| `PERIMETER` | 0.0 | Real Read-Only | Stores the last calculated perimeter or boundary length computed by inquiry commands. |
| `PICKADD` | 2 | Integer Read/Write | Controls whether subsequent object selections replace or add to the current selection set (0=replace, 1=add, 2=add and retain selection after command ends). |
| `PICKAUTO` | 5 | Integer Read/Write | Controls automatic window selection when clicking open space (window, crossing, fence, lasso). |
| `PICKBOX` | 3 (Pixels) | Integer Read/Write | Sets the object selection target pickbox height in device pixels (0 to 50). |
| `PICKDRAG` | 2 | Boolean Read/Write | Controls how selection windows are drawn: 0=two clicks, 1=press and drag, 2=auto-detect both. |
| `PICKFIRST` | 1 (On) | Boolean Read/Write | Controls whether you can select objects before starting a command (Noun/Verb selection). |
| `PICKSTYLE` | — | — | — |
| `PLIMCHECK` | — | — | — |
| `PLINEGEN` | 1 (On) | Boolean Read/Write | Controls linetype dash generation around 2D polyline vertices: 1=continuous dash pattern throughout line, 0=restarts pattern at each vertex. |
| `POINTCLOUD2DVSDISPLAY` | — | — | — |
| `POINTCLOUDAUTOUPDATE` | — | — | — |
| `POINTCLOUDBOUNDARY` | — | — | — |
| `POINTCLOUDCACHESIZE` | — | — | — |
| `POINTCLOUDCLIPFRAME` | — | — | — |
| `POINTCLOUDDENSITY` | — | — | — |
| `POINTCLOUDLIGHTING` | — | — | — |
| `POINTCLOUDLIGHTSOURCE` | — | — | — |
| `POINTCLOUDLOCK` | — | — | — |
| `POINTCLOUDLOD` | — | — | — |
| `POINTCLOUDPOINTMAX` | — | — | — |
| `POINTCLOUDPOINTMAXLEGACY` | — | — | — |
| `POINTCLOUDPOINTSIZE` | — | — | — |
| `POINTCLOUDRTDENSITY` | — | — | — |
| `POINTCLOUDSHADING` | — | — | — |
| `POINTCLOUDVISRETAIN` | — | — | — |
| `POLARANG` | 90.0 | Real Read/Write | Sets polar tracking angle increment in degrees (e.g. 15, 30, 45, 90). |
| `POLARMODE` | 0 | Bitmask Read/Write | Controls polar and object snap tracking settings (relative vs. absolute angles). |
| `PRODUCT` | OCS | String Read-Only | Returns the official product name of the active CAD platform. |
| `PSLTSCALE` | 1 (On) | Boolean Read/Write | Controls Paper Space linetype scaling: 1=viewports scale dashed lines identical on paper regardless of zoom scale; 0=viewports show raw model scale. |
| `QTEXTMODE` | — | — | — |
| `REGENMODE` | 1 (On) | Boolean Read/Write | Controls automatic regeneration of drawings when zooming or panning beyond current display bounds. |
| `SAVETIME` | 10 (Minutes) | Integer Read/Write | Sets automatic backup save interval in minutes (0 to 120). 0 disables autosave. |
| `SDI` | — | — | — |
| `SELECTIONAREA` | 1 (On) | Boolean Read/Write | Controls whether selection windows and crossing windows are shaded with translucent color. |
| `SELECTIONAREAOPACITY` | 25 (Percent) | Integer Read/Write | Sets transparency percentage of selection area tint (0 to 100). |
| `SELECTIONCYCLING` | — | — | — |
| `SELECTIONEFFECT` | 1 (Glow) | Boolean Read/Write | Controls visual selection highlight style: 1=solid glowing line color, 0=classic dashed bounding highlight. |
| `SELECTIONEFFECTCOLOR` | 0 | Integer Read/Write | Sets the custom color used for object selection glow highlighting. |
| `SELECTIONPREVIEW` | 3 | Bitmask Read/Write | Controls object glow highlighting when cursor hovers over objects (1=when command active, 2=when no command active). |
| `SELECTSIMILARMODE` | — | — | — |
| `SHADEDGE` | — | — | — |
| `SHORTCUTMENU` | — | — | — |
| `SHORTCUTMENUDURATION` | — | — | — |
| `SHOWHIST` | — | — | — |
| `SKETCHINC` | — | — | — |
| `SKPOLY` | — | — | — |
| `SKTOLERANCE` | — | — | — |
| `SNAPANG` | 0.0 | Real Read/Write | Sets the snap and grid rotation angle for the current viewport relative to the current UCS. |
| `SNAPISOPAIR` | 0 (Left) | Integer Read/Write | Controls the current isometric plane when SNAPTYPE=1 (0=Left, 1=Top, 2=Right). |
| `SNAPMODE` | 0 (Off) | Boolean Read/Write | Turns Snap mode on (1) or off (0) — locks cursor movement to discrete grid increments. |
| `SNAPTYPE` | 0 (Standard) | Integer Read/Write | Sets snap style: 0 for standard rectangular grid, 1 for isometric snap. |
| `SNAPUNIT` | 0.5, 0.5 | 2D/3D Point Read/Write | Sets the X and Y snap spacing intervals for the current viewport. |
| `SOLIDHIST` | — | — | — |
| `SORTENTS` | — | — | — |
| `SPLFRAME` | — | — | — |
| `SPLINESEGS` | — | — | — |
| `SPLINETYPE` | — | — | — |
| `STARTUP` | 3 | Integer Read/Write | Controls startup behavior when launching OCS (0=blank drawing, 1=Startup dialog box, 2=no drawing, 3=Start tab screen). |
| `SURFACEASSOCIATIVITY` | — | — | — |
| `SURFTYPE` | 6 (Cubic B- spline) | Integer Read/Write | Surface fitting type for smoothed polygon meshes: 5=Quadratic B-spline, 6=Cubic B- spline, 8=Bezier surface. |
| `SURFU` | 6 | Integer Read/Write | Surface density in the M direction for 3D polygon meshes (2 to 200). |
| `SURFV` | 6 | Integer Read/Write | Surface density in the N direction for 3D polygon meshes (2 to 200). |
| `TEXTFILL` | 1 (Filled) | Boolean Read/Write | Controls whether TrueType (TTF) fonts are displayed and plotted as solid fills or hollow wireframe outlines. |
| `TEXTQLTY` | 50 (Percent) | Integer Read/Write | Sets resolution and smoothness of TrueType text outlines (0 to 100). |
| `THICKNESS` | 0.0 | Real Read/Write | Sets default 3D extrusion thickness applied to newly drawn 2D objects (lines, circles, arcs). |
| `TRACEWID` | — | — | — |
| `TRIMEXTENDMODE` | — | — | — |
| `TXT2MTXTCOMBINEMTEXT` | — | — | — |
| `TXT2MTXTLINESPACING` | — | — | — |
| `TXT2MTXTTEXTORDER` | — | — | — |
| `TXT2MTXTWORDWRAP` | — | — | — |
| `UCSDETECT` | — | — | — |
| `UCSICON` | 3 | Bitmask Read/Write | Controls coordinate system icon: 0=Off, 1=On, 2=Placed at Origin (0,0,0), 3=On at Origin. |
| `UCSORTHO` | — | — | — |
| `UCSVIEW` | — | — | — |
| `UCSVP` | 1 (On) | Boolean Read/Write | Controls whether viewport UCS remains locked or updates when switching between layout viewports. |
| `UOSNAP` | — | — | — |
| `USRTIMER` | — | — | — |
| `VIEWRES` | 1000 | Integer Read/Write | Sets resolution for circle, arc, and curve tessellation on screen (1 to 20000). |
| `VISRETAIN` | 1 (On) | Boolean Read/Write | Controls Xref layer property retention: 1=keeps layer colors/visibility overrides set in host drawing; 0=resets to external file values every time drawing opens. |
| `VSEDGECOLOR` | — | — | — |
| `WINDOWAREACOLOR` | 150 (Blue) | Integer Read/Write | Specifies the color of the standard left-to-right selection window. |
| `WINDOWSAREACOLOR` | — | — | — |
| `WIPEOUTFRAME` | 1 | Integer Read/Write | Controls wipeout boundary frames: 0=hidden & not plotted; 1=displayed & plotted; 2=displayed on screen but NOT plotted. |
| `WORLDVIEW` | — | — | — |
| `XCLIPFRAME` | 0 | Integer Read/Write | Controls clipping boundary frame visibility for clipped Xrefs (0=hidden, 1=plotted, 2=displayed not plotted). |
| `XDWGFADECTL` | — | — | — |
| `ZOOMFACTOR` | 60 (Percent) | Integer Read/Write | Controls mouse wheel zoom increment sensitivity (3 to 100). |
| `ZOOMWHEEL` | 0 | Boolean Read/Write | Toggles mouse wheel zoom direction: 0=forward zooms in, backward zooms out; 1=inverts wheel direction. |
