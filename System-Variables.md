# System Variables

System variables hold settings for the drawing and for the program. Type a variable's name at the command line to see its value and enter a new one, or use `SETVAR`. Each name opens the variable's own page.

| Variable | Default | What it controls |
|---|---|---|
| [`AFLAGS`](AFLAGS-System-Variable) | 16 (Lock position) | Sets the modes that new attribute definitions start with. |
| [`ANGBASE`](ANGBASE-System-Variable) | 0 (East) | Sets the direction of angle 0, which other directions are counted from. |
| [`ANGDIR`](ANGDIR-System-Variable) | 0 (Counterclockwise) | Sets whether positive angles run counterclockwise or clockwise. |
| [`ANNOALLVISIBLE`](ANNOALLVISIBLE-System-Variable) | 1 (On) in model space; 0 (Off) in a paper layout | Shows or hides annotative objects that do not support the current annotation scale. |
| [`ANNOAUTOSCALE`](ANNOAUTOSCALE-System-Variable) | -4 (Off; mode 4 is remembered) | Adds a newly set annotation scale to existing annotative objects, and selects which objects get it. |
| [`ANNOMONITOR`](ANNOMONITOR-System-Variable) | -2 (No badge) | Marks dimensions whose association to the drawing no longer resolves. |
| [`APERTURE`](APERTURE-System-Variable) | 25 (pixels) | Sets how close, in screen pixels, the cursor must be to a point for object snap to catch it. |
| [`APSTATE`](APSTATE-System-Variable) | 0 (Not shown) | Tells whether the Block Authoring Palettes are shown. |
| [`ATTDIA`](ATTDIA-System-Variable) | 1 (Dialog) | Sets whether inserting a block asks for attribute values in a dialog or on the command line. |
| [`ATTDISP`](ATTDISP-System-Variable) | Normal | Command that sets how block attributes are displayed in the drawing. |
| [`ATTMODE`](ATTMODE-System-Variable) | 1 (Normal) | Sets how block attributes are displayed in the drawing. |
| [`ATTMODE0`](ATTMODE0-System-Variable) | Not applicable | Hides all block attributes; it sets ATTMODE to 0. |
| [`ATTMODE1`](ATTMODE1-System-Variable) | Not applicable | Shows block attributes as defined (visible ones shown, invisible ones hidden); it sets ATTMODE to 1. |
| [`ATTMODE2`](ATTMODE2-System-Variable) | Not applicable | Shows all block attributes, including invisible ones; it sets ATTMODE to 2. |
| [`ATTREQ`](ATTREQ-System-Variable) | 1 (Ask) | Sets whether inserting a block asks for attribute values. |
| [`AUNITS`](AUNITS-System-Variable) | 0 (Decimal degrees) | Sets the format used to show and read angles. |
| [`AUPREC`](AUPREC-System-Variable) | 0 | Sets how many decimal places angles are shown with. |
| [`AUTOCOMPLETEMODE`](AUTOCOMPLETEMODE-System-Variable) | 5 (On) | Turns the list of matching commands under the command line on or off. |
| [`BACKGROUNDPLOT`](BACKGROUNDPLOT-System-Variable) | 1 (Single plots in the background) | Sets whether plots run in the background while you keep working. |
| [`BACTIONBARMODE`](BACTIONBARMODE-System-Variable) | 1 (Action bars) | Sets whether the Block Editor shows actions in action bars. |
| [`BACTIONCOLOR`](BACTIONCOLOR-System-Variable) | 7 | Sets the color of actions in the Block Editor. |
| [`BCONSTATUSMODE`](BCONSTATUSMODE-System-Variable) | 0 (Off) | Colors objects in the Block Editor by how far they are constrained. |
| [`BDEPENDENCYHIGHLIGHT`](BDEPENDENCYHIGHLIGHT-System-Variable) | 1 (On) | Highlights the objects that depend on the selected parameter, grip or action in the Block Editor. |
| [`BGRIPOBJCOLOR`](BGRIPOBJCOLOR-System-Variable) | 141 | Sets the color of parameter grips in the Block Editor. |
| [`BGRIPOBJSIZE`](BGRIPOBJSIZE-System-Variable) | 8 (pixels) | Sets the size, in screen pixels, of parameter grips in the Block Editor. |
| [`BLIPMODE`](BLIPMODE-System-Variable) | 0 (Off) | Stores the blip marker setting of the drawing. |
| [`BLOCKEDITLOCK`](BLOCKEDITLOCK-System-Variable) | 0 (Unlocked) | Locks the Block Editor so that blocks cannot be opened for editing. |
| [`BLOCKEDITOR`](BLOCKEDITOR-System-Variable) | 0 (Closed) | Tells whether the Block Editor is open in the current drawing. |
| [`BLOCKMRULIST`](BLOCKMRULIST-System-Variable) | 50 | Sets how many recently used blocks the Blocks palette keeps on its Recent tab. |
| [`BLOCKNAVIGATE`](BLOCKNAVIGATE-System-Variable) | . (None) | Sets the folder the Libraries tab of the Blocks palette opens first. |
| [`BLOCKREDEFINEMODE`](BLOCKREDEFINEMODE-System-Variable) | 1 | Sets whether a block taken from a palette replaces a block of the same name in the drawing. |
| [`BLOCKSTATE`](BLOCKSTATE-System-Variable) | 0 (No) | Tells whether a block or external reference is being edited in place. |
| [`BLOCKTESTWINDOW`](BLOCKTESTWINDOW-System-Variable) | 0 (No) | Tells whether the current drawing window is a block test window. |
| [`BPARAMETERCOLOR`](BPARAMETERCOLOR-System-Variable) | 170 | Sets the color of parameters in the Block Editor. |
| [`BPARAMETERFONT`](BPARAMETERFONT-System-Variable) | Simplex.shx | Sets the font of parameter and action labels in the Block Editor. |
| [`BPARAMETERSIZE`](BPARAMETERSIZE-System-Variable) | 12 (pixels) | Sets the size, in screen pixels, of parameter and action labels in the Block Editor. |
| [`BPTEXTHORIZONTAL`](BPTEXTHORIZONTAL-System-Variable) | 1 (Horizontal) | Keeps parameter labels in the Block Editor horizontal instead of aligned with the parameter. |
| [`BTMARKDISPLAY`](BTMARKDISPLAY-System-Variable) | 1 (On) | Shows value-set markers for the hovered or active parameter in the Block Editor. |
| [`BVMODE`](BVMODE-System-Variable) | 0 (Hide) | Sets how the Block Editor shows objects that are hidden in the current visibility state. |
| [`CAMERADISPLAY`](CAMERADISPLAY-System-Variable) | 0 (Hidden) | Shows or hides camera glyphs in the drawing. |
| [`CANNOSCALE`](CANNOSCALE-System-Variable) | 1:1 | Sets the current annotation scale, which sizes annotative objects. |
| [`CANNOSCALEVALUE`](CANNOSCALEVALUE-System-Variable) | 1 | Gives the value of the current annotation scale (read only). |
| [`CCONSTRAINTFORM`](CCONSTRAINTFORM-System-Variable) | 0 (Dynamic) | Sets whether new dimensional constraints are dynamic or annotational. |
| [`CDIMSTY`](CDIMSTY-System-Variable) | Standard | Sets the current dimension style, used by new dimensions. |
| [`CECOLOR`](CECOLOR-System-Variable) | ByLayer | Sets the color that new objects get. |
| [`CELTSCALE`](CELTSCALE-System-Variable) | 1.0 | Sets the linetype scale that new objects get. |
| [`CELTYPE`](CELTYPE-System-Variable) | ByLayer | Shows the linetype that new objects get. |
| [`CELWEIGHT`](CELWEIGHT-System-Variable) | -1 | Sets the lineweight that new objects get. |
| [`CENTERCROSSGAP`](CENTERCROSSGAP-System-Variable) | 0.05x | Sets the gap between the center cross and the extension lines of new center marks. |
| [`CENTERCROSSSIZE`](CENTERCROSSSIZE-System-Variable) | 0.1x | Sets the size of the center cross of new center marks. |
| [`CENTEREXE`](CENTEREXE-System-Variable) | 0.12 in imperial drawings; 3.5 in metric drawings | Sets how far new center lines and the extension lines of new center marks reach past the geometry. |
| [`CENTERLAYER`](CENTERLAYER-System-Variable) | . (use the current layer) | Sets the layer that new center lines and center marks are placed on. |
| [`CENTERLTSCALE`](CENTERLTSCALE-System-Variable) | 1.0 | Sets the linetype scale of new center lines and center marks. |
| [`CENTERLTYPE`](CENTERLTYPE-System-Variable) | Empty (the CENTER2 linetype) | Sets the linetype of new center lines and center marks. |
| [`CENTERLTYPEFILE`](CENTERLTYPEFILE-System-Variable) | the standard imperial linetype file in imperial drawings, the metric one in metric drawings | Sets the linetype file that center line and center mark linetypes are read from. |
| [`CENTERMARKEXE`](CENTERMARKEXE-System-Variable) | 1 (On) | Controls whether new center marks get extension lines. |
| [`CETRANSPARENCY`](CETRANSPARENCY-System-Variable) | ByLayer | Sets the transparency that new objects get. |
| [`CLAYER`](CLAYER-System-Variable) | 0 | Sets the current layer, the layer that new objects are placed on. |
| [`CLIPROMPTLINES`](CLIPROMPTLINES-System-Variable) | 3 | Sets how many temporary prompt lines of the running command are shown above the command line. |
| [`CMDDESCRIPTIONS`](CMDDESCRIPTIONS-System-Variable) | 1 (On) | Shows or hides the description beside each command in the list under the command line. |
| [`CMLJUST`](CMLJUST-System-Variable) | 0 (Top) | Sets the justification that new multilines are drawn with. |
| [`CMLSCALE`](CMLSCALE-System-Variable) | 1.0 | Sets the scale that new multilines are drawn with. |
| [`CMLSTYLE`](CMLSTYLE-System-Variable) | Standard | Shows the multiline style that new multilines use. |
| [`COLORSCHEME`](COLORSCHEME-System-Variable) | Oxocarbon | Sets the color theme of the program window. |
| [`COLORTHEME`](COLORTHEME-System-Variable) | 0 (Dark) | Switches the program window between the dark and the light theme. |
| [`COMMANDLINEFADETIME`](COMMANDLINEFADETIME-System-Variable) | 3000 (milliseconds) | Sets how long history lines stay visible above the command line before they fade out. |
| [`COMMANDLINEOPACITY`](COMMANDLINEOPACITY-System-Variable) | 80 (percent) | Sets the opacity of the command line panel. |
| [`COMPARECOLORADDED`](COMPARECOLORADDED-System-Variable) | 64,217,89 (green) | Sets the color that the drawing comparison uses to show added objects. |
| [`COMPARECOLORMODIFIED`](COMPARECOLORMODIFIED-System-Variable) | 242,166,38 (orange) | Sets the color that the drawing comparison uses to show changed objects. |
| [`COMPARECOLORREMOVED`](COMPARECOLORREMOVED-System-Variable) | 242,77,64 (red) | Sets the color that the drawing comparison uses to show removed objects. |
| [`COMPARETOLERANCE`](COMPARETOLERANCE-System-Variable) | 0.0001 | Sets how close two points must be for the drawing comparison to treat them as the same. |
| [`CONSTRAINTBARDISPLAY`](CONSTRAINTBARDISPLAY-System-Variable) | 3 (both) | Controls when constraint bars are shown for geometric constraints. |
| [`CONSTRAINTBARMODE`](CONSTRAINTBARMODE-System-Variable) | 4095 (all kinds) | Sets which kinds of geometric constraints show in constraint bars. |
| [`CONSTRAINTINFER`](CONSTRAINTINFER-System-Variable) | 0 (Off) | Controls whether geometric constraints are applied automatically while you draw and edit. |
| [`CONSTRAINTNAMEFORMAT`](CONSTRAINTNAMEFORMAT-System-Variable) | 2 (Name and value) | Sets what the text of dynamic dimensional constraints shows. |
| [`CONSTRAINTSOLVEMODE`](CONSTRAINTSOLVEMODE-System-Variable) | 1 (On) | Controls whether objects keep their size when constraints are solved after an edit. |
| [`COORDS`](COORDS-System-Variable) | 2 (Polar while picking) | Controls how the coordinate display on the status bar is updated. |
| [`CROSSINGAREACOLOR`](CROSSINGAREACOLOR-System-Variable) | 0 (Theme color) | Sets the color of the crossing selection area (dragged from right to left). |
| [`CTAB`](CTAB-System-Variable) | Model | Names the current layout tab and switches to another one. |
| [`CTABLESTYLE`](CTABLESTYLE-System-Variable) | Standard | Sets the table style that new tables use. |
| [`CURSORSIZE`](CURSORSIZE-System-Variable) | 5 | Sets the length of the crosshair arms. |
| [`CURSORTYPE`](CURSORTYPE-System-Variable) | 0 (Crosshair) | Sets the cursor shown over the drawing area. |
| [`CVPORT`](CVPORT-System-Variable) | 2 (the Model tab with one viewport) | Names the current viewport by its number and makes another viewport current. |
| [`DELOBJ`](DELOBJ-System-Variable) | 1 | Controls whether the source objects are deleted when you create solids or surfaces from them. |
| [`DGNFRAME`](DGNFRAME-System-Variable) | 0 (Hidden) | Controls whether the frame of attached DGN underlays is shown and plotted. |
| [`DGNIMPORTMODE`](DGNIMPORTMODE-System-Variable) | 0 (New drawing) | Sets where DGN import puts the imported content. |
| [`DGNOSNAP`](DGNOSNAP-System-Variable) | 1 (On) | Controls whether object snaps find the geometry inside attached DGN underlays. |
| [`DIMADEC`](DIMADEC-System-Variable) | The current dimension style's value | Sets the number of decimal places of angular dimensions. |
| [`DIMALT`](DIMALT-System-Variable) | The current dimension style's value | Shows alternate units beside the primary measurement. |
| [`DIMALTD`](DIMALTD-System-Variable) | The current dimension style's value | Sets the number of decimal places of alternate units. |
| [`DIMALTF`](DIMALTF-System-Variable) | The current dimension style's value | Sets the factor that turns measurements into alternate units. |
| [`DIMALTMZF`](DIMALTMZF-System-Variable) | The current dimension style's value | Sets the factor for alternate-unit values below one unit, shown in sub-units. |
| [`DIMALTMZS`](DIMALTMZS-System-Variable) | The current dimension style's value | Sets the suffix of alternate-unit values shown in sub-units. |
| [`DIMALTRND`](DIMALTRND-System-Variable) | The current dimension style's value | Rounds alternate-unit values to this increment; 0 does not round. |
| [`DIMALTTD`](DIMALTTD-System-Variable) | The current dimension style's value | Sets the number of decimal places of alternate-unit tolerances. |
| [`DIMALTTZ`](DIMALTTZ-System-Variable) | The current dimension style's value | Sets which zeros of alternate-unit tolerances are left out. |
| [`DIMALTU`](DIMALTU-System-Variable) | The current dimension style's value | Sets the unit format of alternate units (scientific, decimal, engineering, architectural, fractional, ...). |
| [`DIMALTZ`](DIMALTZ-System-Variable) | The current dimension style's value | Sets which zeros of alternate-unit values are left out. |
| [`DIMAPOST`](DIMAPOST-System-Variable) | The current dimension style's value | Sets the text written before and after alternate-unit measurements; [] stands for the value. |
| [`DIMARCSYM`](DIMARCSYM-System-Variable) | The current dimension style's value | Sets where the arc symbol of arc length dimensions goes: 0 before the text, 1 above it, 2 none. |
| [`DIMASO`](DIMASO-System-Variable) | 1 (On) | Older switch for associative dimensions, kept for file compatibility. |
| [`DIMASSOC`](DIMASSOC-System-Variable) | 2 (Associative) | Controls whether new dimensions are associative, plain dimension objects, or exploded into separate pieces. |
| [`DIMASZ`](DIMASZ-System-Variable) | The current dimension style's value | Sets the size of dimension arrowheads. |
| [`DIMATFIT`](DIMATFIT-System-Variable) | The current dimension style's value | Sets what moves outside the extension lines when text and arrowheads do not both fit between them. |
| [`DIMAUNIT`](DIMAUNIT-System-Variable) | The current dimension style's value | Sets the unit format of angular dimensions (degrees, degrees-minutes-seconds, grads, radians). |
| [`DIMAZIN`](DIMAZIN-System-Variable) | The current dimension style's value | Sets which zeros of angular values are left out. |
| [`DIMCEN`](DIMCEN-System-Variable) | The current dimension style's value | Sets the centre mark of radius and diameter dimensions: its size, with centre lines when negative, none when 0. |
| [`DIMCLRD`](DIMCLRD-System-Variable) | The current dimension style's value | Sets the colour of dimension lines and arrowheads, as a colour index. |
| [`DIMCLRE`](DIMCLRE-System-Variable) | The current dimension style's value | Sets the colour of extension lines, as a colour index. |
| [`DIMCLRT`](DIMCLRT-System-Variable) | The current dimension style's value | Sets the colour of dimension text, as a colour index. |
| [`DIMCONTINUEMODE`](DIMCONTINUEMODE-System-Variable) | 1 (On) | Controls whether continued and baseline dimensions take the layer and dimension style of the dimension they start from. |
| [`DIMDEC`](DIMDEC-System-Variable) | The current dimension style's value | Sets the number of decimal places of primary units. |
| [`DIMDLE`](DIMDLE-System-Variable) | The current dimension style's value | Sets how far the dimension line runs past the extension lines when ticks replace arrowheads. |
| [`DIMDLI`](DIMDLI-System-Variable) | The current dimension style's value | Sets the spacing between the dimension lines of baseline dimensions. |
| [`DIMDSEP`](DIMDSEP-System-Variable) | The current dimension style's value | Sets the decimal separator of decimal values, as a character code (46 is a full stop, 44 a comma). |
| [`DIMEXE`](DIMEXE-System-Variable) | The current dimension style's value | Sets how far extension lines run past the dimension line. |
| [`DIMEXO`](DIMEXO-System-Variable) | The current dimension style's value | Sets how far extension lines start from the points they measure. |
| [`DIMFRAC`](DIMFRAC-System-Variable) | The current dimension style's value | Sets how fractions are written: stacked horizontally, stacked diagonally, or not stacked. |
| [`DIMFXL`](DIMFXL-System-Variable) | The current dimension style's value | Sets the length of extension lines when fixed-length extension lines are on (DIMFXLON). |
| [`DIMFXLON`](DIMFXLON-System-Variable) | The current dimension style's value | Draws extension lines at the fixed length DIMFXL. |
| [`DIMGAP`](DIMGAP-System-Variable) | The current dimension style's value | Sets the gap between the dimension text and the dimension line. |
| [`DIMJOGANG`](DIMJOGANG-System-Variable) | The current dimension style's value | Sets the angle of the jog in jogged radius dimensions. |
| [`DIMJUST`](DIMJUST-System-Variable) | The current dimension style's value | Sets where text sits along the dimension line (centred, at either extension line, or above one). |
| [`DIMLAYER`](DIMLAYER-System-Variable) | "." (use the current layer) | Sets the layer that new dimensions are placed on. |
| [`DIMLFAC`](DIMLFAC-System-Variable) | The current dimension style's value | Sets the factor applied to linear measurements before they are shown. |
| [`DIMLIM`](DIMLIM-System-Variable) | The current dimension style's value | Shows measurements as an upper and a lower limit. |
| [`DIMLUNIT`](DIMLUNIT-System-Variable) | The current dimension style's value | Sets the unit format of linear dimensions (scientific, decimal, engineering, architectural, fractional, ...). |
| [`DIMLWD`](DIMLWD-System-Variable) | The current dimension style's value | Sets the lineweight of dimension lines. |
| [`DIMLWE`](DIMLWE-System-Variable) | The current dimension style's value | Sets the lineweight of extension lines. |
| [`DIMMZF`](DIMMZF-System-Variable) | The current dimension style's value | Sets the factor for primary values below one unit, shown in sub-units. |
| [`DIMMZS`](DIMMZS-System-Variable) | The current dimension style's value | Sets the suffix of primary values shown in sub-units. |
| [`DIMPOST`](DIMPOST-System-Variable) | The current dimension style's value | Sets the text written before and after primary measurements; <> stands for the value. |
| [`DIMRND`](DIMRND-System-Variable) | The current dimension style's value | Rounds measured distances to this increment; 0 does not round. |
| [`DIMSAH`](DIMSAH-System-Variable) | The current dimension style's value | Uses separate arrowhead blocks for the two ends of the dimension line. |
| [`DIMSCALE`](DIMSCALE-System-Variable) | The current dimension style's value | Scales every size of new dimensions (arrowheads, text, gaps and offsets) by one factor. |
| [`DIMSD1`](DIMSD1-System-Variable) | The current dimension style's value | Leaves out the first half of the dimension line. |
| [`DIMSD2`](DIMSD2-System-Variable) | The current dimension style's value | Leaves out the second half of the dimension line. |
| [`DIMSE1`](DIMSE1-System-Variable) | The current dimension style's value | Leaves out the first extension line. |
| [`DIMSE2`](DIMSE2-System-Variable) | The current dimension style's value | Leaves out the second extension line. |
| [`DIMSHO`](DIMSHO-System-Variable) | 1 (On) | Controls whether dimensions update while you drag them. |
| [`DIMSOXD`](DIMSOXD-System-Variable) | The current dimension style's value | Leaves out the dimension line outside the extension lines. |
| [`DIMTAD`](DIMTAD-System-Variable) | The current dimension style's value | Sets where text sits vertically against the dimension line (centred, above, outside, ...). |
| [`DIMTALN`](DIMTALN-System-Variable) | The current dimension style's value | Sets how stacked tolerance values line up: by their operators or by their decimal separators. |
| [`DIMTDEC`](DIMTDEC-System-Variable) | The current dimension style's value | Sets the number of decimal places of tolerance values. |
| [`DIMTFAC`](DIMTFAC-System-Variable) | The current dimension style's value | Sets the height of tolerance and fraction text relative to the dimension text. |
| [`DIMTFILL`](DIMTFILL-System-Variable) | The current dimension style's value | Sets the background of dimension text: 0 none, 1 the drawing background, 2 the colour DIMTFILLCLR. |
| [`DIMTFILLCLR`](DIMTFILLCLR-System-Variable) | The current dimension style's value | Sets the colour behind dimension text when DIMTFILL is 2, as a colour index. |
| [`DIMTIH`](DIMTIH-System-Variable) | The current dimension style's value | Keeps text between the extension lines horizontal. |
| [`DIMTIX`](DIMTIX-System-Variable) | The current dimension style's value | Places text between the extension lines even when it does not fit. |
| [`DIMTM`](DIMTM-System-Variable) | The current dimension style's value | Sets the lower (minus) tolerance shown when tolerances are on. |
| [`DIMTMOVE`](DIMTMOVE-System-Variable) | The current dimension style's value | Sets what happens when text is moved: the dimension line follows, a leader is added, or the text moves alone. |
| [`DIMTOFL`](DIMTOFL-System-Variable) | The current dimension style's value | Draws the dimension line between the extension lines even when the text is outside them. |
| [`DIMTOH`](DIMTOH-System-Variable) | The current dimension style's value | Keeps text outside the extension lines horizontal. |
| [`DIMTOL`](DIMTOL-System-Variable) | The current dimension style's value | Turns tolerances on new dimensions on or off. |
| [`DIMTOLJ`](DIMTOLJ-System-Variable) | The current dimension style's value | Sets the vertical alignment of tolerance values against the measurement (bottom, middle, top). |
| [`DIMTP`](DIMTP-System-Variable) | The current dimension style's value | Sets the upper (plus) tolerance shown when tolerances are on. |
| [`DIMTSZ`](DIMTSZ-System-Variable) | The current dimension style's value | Sets the size of the oblique ticks drawn instead of arrowheads; 0 draws arrowheads. |
| [`DIMTVP`](DIMTVP-System-Variable) | The current dimension style's value | Sets how far text sits above or below the dimension line when DIMTAD is 0. |
| [`DIMTXT`](DIMTXT-System-Variable) | The current dimension style's value | Sets the height of dimension text. |
| [`DIMTXTDIRECTION`](DIMTXTDIRECTION-System-Variable) | The current dimension style's value | Sets the reading direction of dimension text: 0 left to right, 1 right to left. |
| [`DIMTZIN`](DIMTZIN-System-Variable) | The current dimension style's value | Sets which zeros of tolerance values are left out. |
| [`DIMUPT`](DIMUPT-System-Variable) | The current dimension style's value | Lets the pick that places the dimension line place the text as well. |
| [`DIMZIN`](DIMZIN-System-Variable) | The current dimension style's value | Sets which zeros of primary values are left out (leading, trailing, zero feet or inches). |
| [`DISPSILH`](DISPSILH-System-Variable) | 1 (On) | Controls whether silhouette edges of 3D solids are shown in wireframe and edge display modes. |
| [`DIVMESHBOXHEIGHT`](DIVMESHBOXHEIGHT-System-Variable) | 3 | Sets the number of divisions along the height of a mesh box. |
| [`DIVMESHBOXLENGTH`](DIVMESHBOXLENGTH-System-Variable) | 3 | Sets the number of divisions along the length of a mesh box. |
| [`DIVMESHBOXWIDTH`](DIVMESHBOXWIDTH-System-Variable) | 3 | Sets the number of divisions along the width of a mesh box. |
| [`DIVMESHCONEAXIS`](DIVMESHCONEAXIS-System-Variable) | 8 | Sets the number of divisions around the base of a mesh cone. |
| [`DIVMESHCONEBASE`](DIVMESHCONEBASE-System-Variable) | 3 | Sets the number of divisions from the centre of a mesh cone's base to its edge. |
| [`DIVMESHCONEHEIGHT`](DIVMESHCONEHEIGHT-System-Variable) | 3 | Sets the number of divisions along the height of a mesh cone. |
| [`DIVMESHCYLAXIS`](DIVMESHCYLAXIS-System-Variable) | 8 | Sets the number of divisions around the base of a mesh cylinder. |
| [`DIVMESHCYLBASE`](DIVMESHCYLBASE-System-Variable) | 3 | Sets the number of divisions from the centre of a mesh cylinder's base to its edge. |
| [`DIVMESHCYLHEIGHT`](DIVMESHCYLHEIGHT-System-Variable) | 3 | Sets the number of divisions along the height of a mesh cylinder. |
| [`DIVMESHPYRBASE`](DIVMESHPYRBASE-System-Variable) | 3 | Sets the number of divisions from the centre of a mesh pyramid's base to its edge. |
| [`DIVMESHPYRHEIGHT`](DIVMESHPYRHEIGHT-System-Variable) | 3 | Sets the number of divisions along the height of a mesh pyramid. |
| [`DIVMESHPYRLENGTH`](DIVMESHPYRLENGTH-System-Variable) | 3 | Sets the number of divisions along each base side of a mesh pyramid. |
| [`DIVMESHSPHEREAXIS`](DIVMESHSPHEREAXIS-System-Variable) | 12 | Sets the number of divisions around the axis of a mesh sphere. |
| [`DIVMESHSPHEREHEIGHT`](DIVMESHSPHEREHEIGHT-System-Variable) | 6 | Sets the number of divisions from pole to pole of a mesh sphere. |
| [`DIVMESHTORUSPATH`](DIVMESHTORUSPATH-System-Variable) | 8 | Sets the number of divisions along the sweep path of a mesh torus. |
| [`DIVMESHTORUSSECTION`](DIVMESHTORUSSECTION-System-Variable) | 8 | Sets the number of divisions around the tube of a mesh torus. |
| [`DIVMESHWEDGEHEIGHT`](DIVMESHWEDGEHEIGHT-System-Variable) | 3 | Sets the number of divisions along the height of a mesh wedge. |
| [`DIVMESHWEDGELENGTH`](DIVMESHWEDGELENGTH-System-Variable) | 4 | Sets the number of divisions along the length of a mesh wedge. |
| [`DIVMESHWEDGESLOPE`](DIVMESHWEDGESLOPE-System-Variable) | 3 | Sets the number of divisions along the slope of a mesh wedge. |
| [`DIVMESHWEDGEWIDTH`](DIVMESHWEDGEWIDTH-System-Variable) | 3 | Sets the number of divisions along the width of a mesh wedge. |
| [`DONUTID`](DONUTID-System-Variable) | 0.5 | Sets the default inside diameter of new donuts. |
| [`DONUTOD`](DONUTOD-System-Variable) | 1.0 | Sets the default outside diameter of new donuts. |
| [`DRAGMODE`](DRAGMODE-System-Variable) | 2 (Auto) | Controls how objects are shown while you drag them. |
| [`DWFFRAME`](DWFFRAME-System-Variable) | 2 (Shown, not plotted) | Controls whether the frames of DWF underlays are shown and plotted. |
| [`DWFOSNAP`](DWFOSNAP-System-Variable) | 1 (On) | Controls whether object snaps find geometry inside attached DWF underlays. |
| [`DXEVAL`](DXEVAL-System-Variable) | 12 (Plot and Publish) | Controls when data extraction tables are checked against the drawing, and whether outdated tables are updated without asking. |
| [`DYNCONSTRAINTDISPLAY`](DYNCONSTRAINTDISPLAY-System-Variable) | 1 (On) | Controls whether dynamic dimensional constraints are shown. |
| [`DYNMODE`](DYNMODE-System-Variable) | 3 (On) | Turns Dynamic Input on or off. |
| [`DYNPICOORDS`](DYNPICOORDS-System-Variable) | 0 (Relative) | Sets whether a typed second point is relative to the last point or absolute. |
| [`DYNPIFORMAT`](DYNPIFORMAT-System-Variable) | 0 (Polar) | Sets whether a typed second point is polar or Cartesian. |
| [`DYNPIVIS`](DYNPIVIS-System-Variable) | 1 (When a point is asked for) | Sets when Dynamic Input shows its pointer input box. |
| [`DYNPROMPT`](DYNPROMPT-System-Variable) | 1 (At the crosshairs) | Sets whether Dynamic Input shows command prompts and typed input at the crosshairs. |
| [`ELEVATION`](ELEVATION-System-Variable) | 0.0 | Sets the current elevation, the height above the current UCS plane. |
| [`ERSTATE`](ERSTATE-System-Variable) | 0 (Closed) | Shows whether the External References palette is open. |
| [`EXPLMODE`](EXPLMODE-System-Variable) | 1 (On) | Controls whether EXPLODE and BURST break up block references that are not scaled evenly. |
| [`FACETERDEVNORMAL`](FACETERDEVNORMAL-System-Variable) | 40 | Sets the largest angle, in degrees, between neighbouring faces when MESHSMOOTH tessellates a solid, surface or region. |
| [`FACETERDEVSURFACE`](FACETERDEVSURFACE-System-Variable) | 0.001 | Sets how far a mesh made by MESHSMOOTH may stand off the original surface. |
| [`FACETERMESHTYPE`](FACETERMESHTYPE-System-Variable) | 0 | Sets the kind of faces MESHSMOOTH makes from solids, surfaces and regions. |
| [`FACETERSMOOTHLEV`](FACETERSMOOTHLEV-System-Variable) | 1 | Sets the smoothness level of meshes MESHSMOOTH makes. |
| [`FIELDDISPLAY`](FIELDDISPLAY-System-Variable) | 1 (On) | Controls whether fields are shown on a gray background. |
| [`FIELDEVAL`](FIELDEVAL-System-Variable) | 31 (all events) | Controls which events update the fields in the drawing. |
| [`FILEASSOC`](FILEASSOC-System-Variable) | 1 (On) | Controls whether Open CAD Studio is registered with the operating system as the program that opens DWG and DXF files. |
| [`FILEDIA`](FILEDIA-System-Variable) | 1 (On) | Controls whether file commands show a file dialog or ask for the file name on the command line. |
| [`FILETAB`](FILETAB-System-Variable) | File tabs shown | Shows or hides the file tabs at the top of the drawing area. |
| [`FILLMODE`](FILLMODE-System-Variable) | 1 (On) | Controls whether hatches, solid fills and wide polylines are drawn filled. |
| [`FRAME`](FRAME-System-Variable) | 3 (Mixed) in a new drawing | Sets the frame display of images, underlays, wipeouts, clipped references and point cloud clips all at once. |
| [`FRAMES0`](FRAMES0-System-Variable) | None (it is an action) | Hides the frames of images, underlays, wipeouts, clipped references and point cloud clips. |
| [`FRAMES1`](FRAMES1-System-Variable) | None (it is an action) | Shows and plots the frames of images, underlays, wipeouts, clipped references and point cloud clips. |
| [`FRAMES2`](FRAMES2-System-Variable) | None (it is an action) | Shows the frames of images, underlays, wipeouts, clipped references and point cloud clips without plotting them. |
| [`FRAMES3`](FRAMES3-System-Variable) | None (it is a state marker) | Marks the mixed state of the Frames list, when the frame variables have different values. |
| [`GEOMETRYCLEANUPSTATE`](GEOMETRYCLEANUPSTATE-System-Variable) | 0 (Closed) | Tells whether the Geometry Cleanup palette is open. |
| [`GEOMETRYCLEANUPZOOMPAN`](GEOMETRYCLEANUPZOOMPAN-System-Variable) | 1 (On) | Sets whether a pick of an error in the Geometry Cleanup palette zooms to it. |
| [`GRIDMODE`](GRIDMODE-System-Variable) | 0 (Off) | Turns the grid on or off in the current viewport. |
| [`GRIDUNIT`](GRIDUNIT-System-Variable) | 10,10 | Sets the X and Y spacing of the grid in the current viewport. |
| [`GRIPCOLOR`](GRIPCOLOR-System-Variable) | 0 (Theme color) | Sets the color of grips that are not selected. |
| [`GRIPDYNCOLOR`](GRIPDYNCOLOR-System-Variable) | 140 | Sets the color of the custom grips of dynamic blocks. |
| [`GRIPHOT`](GRIPHOT-System-Variable) | 0 (Theme color) | Sets the color of a selected (hot) grip. |
| [`GRIPHOVER`](GRIPHOVER-System-Variable) | 0 (Theme color) | Sets the color of a grip while the cursor is over it. |
| [`GRIPOBJLIMIT`](GRIPOBJLIMIT-System-Variable) | 100 | Sets the largest number of selected objects that still show grips. |
| [`GRIPSIZE`](GRIPSIZE-System-Variable) | 5 | Sets the size of grips in pixels. |
| [`GRIPTIPS`](GRIPTIPS-System-Variable) | 1 (On) | Controls whether tips are shown when the cursor is over a grip of a dynamic block or an associative array. |
| [`GROUPDISPLAYMODE`](GROUPDISPLAYMODE-System-Variable) | 2 (Center grip and box) | Controls how grips are shown when a whole group is selected. |
| [`HALOGAP`](HALOGAP-System-Variable) | 0 | Sets the gap shown where one object passes behind another in 3D views, as a percentage. |
| [`HATCHLAYER`](HATCHLAYER-System-Variable) | "." (use the current layer) | Sets the layer that new hatches are placed on. |
| [`HPANG`](HPANG-System-Variable) | 0 | Sets the angle a new hatch pattern starts with. |
| [`HPASSOC`](HPASSOC-System-Variable) | 1 (On) | Controls whether new hatches are associative and follow their boundaries. |
| [`HPDLGMODE`](HPDLGMODE-System-Variable) | 2 | Controls whether the Hatch settings panel is shown while HATCH runs. |
| [`HPGAPTOL`](HPGAPTOL-System-Variable) | 0 (the boundary must be closed) | Sets the largest gap a hatch boundary may bridge when you pick a point inside an area that is not fully closed. |
| [`HPLAYER`](HPLAYER-System-Variable) | "." (use the current layer) | Sets the layer that new hatches are placed on. |
| [`HPNAME`](HPNAME-System-Variable) | _SOLID (solid fill) | Sets the pattern a new hatch starts with. |
| [`HPSCALE`](HPSCALE-System-Variable) | 1.0 | Sets the scale a new hatch pattern starts with. |
| [`HYPERLINKBASE`](HYPERLINKBASE-System-Variable) | "" (empty: the folder of the drawing itself) | Sets the base folder or address that relative hyperlinks in the drawing are resolved against. |
| [`IMAGEFRAME`](IMAGEFRAME-System-Variable) | 1 (shown and plotted) | Controls whether the frames of raster images are shown and plotted. |
| [`INPUTSEARCHDELAY`](INPUTSEARCHDELAY-System-Variable) | 300 (milliseconds) | Sets how long the command line waits after a key before it lists the matching commands. |
| [`INSBASE`](INSBASE-System-Variable) | 0,0,0 | Sets the base point of the current space, used as the insertion point when this drawing is inserted into another drawing. |
| [`INSNAME`](INSNAME-System-Variable) | "" (none) | Holds the default block name offered by the command line form of INSERT. |
| [`INSUNITS`](INSUNITS-System-Variable) | 6 (Meters) for a new drawing; 0 (Unitless) for a file that does not store it | Sets the drawing units, used to scale blocks and drawings inserted from a drawing with other units. |
| [`INSUNITSDEFSOURCE`](INSUNITSDEFSOURCE-System-Variable) | 0 | Sets the units of an inserted block or drawing whose own insertion units are Unitless. |
| [`INSUNITSDEFTARGET`](INSUNITSDEFTARGET-System-Variable) | 0 | Sets the units of the current drawing, for the scale of inserted content, when its INSUNITS is 0. |
| [`ISAVEBAK`](ISAVEBAK-System-Variable) | 1 (On) | Controls whether a backup copy (.bak) of a file is made when you save over it. |
| [`ISOLINES`](ISOLINES-System-Variable) | 8 for a new drawing; 4 for a file that does not store it | Sets how many isolines are drawn on each curved face of 3D solids and surfaces in wireframe display. |
| [`LAYLOCKFADECTL`](LAYLOCKFADECTL-System-Variable) | 50 | Sets how much objects on locked layers fade, in percent. |
| [`LAYOUTCREATEVIEWPORT`](LAYOUTCREATEVIEWPORT-System-Variable) | 1 (On) | Controls whether a layout gets a viewport the first time it is opened. |
| [`LAYOUTTAB`](LAYOUTTAB-System-Variable) | 1 (tabs shown) | Shows or hides the Model and layout tabs. |
| [`LIMCHECK`](LIMCHECK-System-Variable) | 0 (Off) | Controls whether points outside the model space drawing limits are refused. |
| [`LINESMOOTHING`](LINESMOOTHING-System-Variable) | 1 (on) | Controls whether lines are drawn with soft edges or with sharp pixels. |
| [`LOGFILEMODE`](LOGFILEMODE-System-Variable) | 0 (Off) | Controls whether everything the command line shows is also written to a log file. |
| [`LOGFILEPATH`](LOGFILEPATH-System-Variable) | "" (the logs folder inside the settings folder) | Sets the folder that command line log files are written to. |
| [`LTSCALE`](LTSCALE-System-Variable) | 1.0 | Sets the global linetype scale for all objects in the drawing. |
| [`LUNITS`](LUNITS-System-Variable) | 2 (Decimal) | Sets the format used to show lengths and coordinates. |
| [`LUPREC`](LUPREC-System-Variable) | 4 | Sets the number of decimal places shown for lengths and coordinates. |
| [`LWDISPLAY`](LWDISPLAY-System-Variable) | 0 (Off) | Controls whether objects are drawn with their lineweights. |
| [`MATCHMODE`](MATCHMODE-System-Variable) | 261631 (every property except the plot style) | Sets which properties MATCHPROP copies from the source object, one bit for each property. |
| [`MAXACTVP`](MAXACTVP-System-Variable) | 64 | Sets the largest number of layout viewports that may be active at one time. |
| [`MBUTTONPAN`](MBUTTONPAN-System-Variable) | 1 (Pan) | Sets what the middle mouse button (or wheel button) does in the drawing area. |
| [`MEASUREMENT`](MEASUREMENT-System-Variable) | 1 (Metric) for a new drawing; 0 (Imperial) for a file that does not store it | Sets whether the drawing is imperial or metric, for the sizes of hatch patterns and linetypes from the program's library. |
| [`MEASUREMODE`](MEASUREMODE-System-Variable) | 0 | Sets whether MEASUREGEOM starts in quick measure. |
| [`MENUBAR`](MENUBAR-System-Variable) | 0 (hidden) | Shows or hides the menu bar. |
| [`MIRRTEXT`](MIRRTEXT-System-Variable) | 0 (Off) | Controls whether MIRROR reverses text or keeps it readable. |
| [`MLEADERLAYER`](MLEADERLAYER-System-Variable) | . (the current layer) | Sets the layer that new multileaders are placed on. |
| [`MODEMACRO`](MODEMACRO-System-Variable) | "" (nothing shown) | Shows your own text, worked out by a DIESEL string, at the left end of the status bar. |
| [`MSLTSCALE`](MSLTSCALE-System-Variable) | 1 (On) | Controls whether linetypes in model space are scaled by the current annotation scale. |
| [`MSOLESCALE`](MSOLESCALE-System-Variable) | 1.0 | Stores the scale value for OLE objects in model space that is kept in the drawing file. |
| [`NAVVCUBEOPACITY`](NAVVCUBEOPACITY-System-Variable) | 50 (percent) | Sets how opaque the ViewCube is while the cursor is away from it. |
| [`OFFSETGAPTYPE`](OFFSETGAPTYPE-System-Variable) | 0 (extend) | Sets how the corners are closed when a polyline is offset outward. |
| [`OLEFRAME`](OLEFRAME-System-Variable) | 2 (shown but not plotted) | Controls whether the frames of OLE objects are shown and plotted. |
| [`OLEHIDE`](OLEHIDE-System-Variable) | 0 (all shown) | Controls which OLE objects are shown. |
| [`OLEQUALITY`](OLEQUALITY-System-Variable) | 3 (automatic) | Sets the plot quality that new OLE objects get. |
| [`OLESTARTUP`](OLESTARTUP-System-Variable) | 0 (Off) | Stores the OLE startup switch that is kept in the drawing file. |
| [`ORTHOMODE`](ORTHOMODE-System-Variable) | 0 (Off) | Controls whether the cursor is limited to horizontal and vertical directions. |
| [`OSMODE`](OSMODE-System-Variable) | 63 (Endpoint, Midpoint, Center, Node, Quadrant and Intersection) | Sets the running object snap modes, one bit for each mode. |
| [`OSNAPZ`](OSNAPZ-System-Variable) | 0 (Off) | Controls whether object snaps use the Z value of the snapped object or the current elevation. |
| [`PAPERUPDATE`](PAPERUPDATE-System-Variable) | 0 (keep the sheet) | Controls what happens when the chosen printer does not support the paper size of the page setup. |
| [`PDFFRAME`](PDFFRAME-System-Variable) | 1 (shown and plotted) | Controls whether the frames of PDF underlays are shown and plotted. |
| [`PDFIMPORTFILTER`](PDFIMPORTFILTER-System-Variable) | 8 (raster images are left out) | Sets which kinds of PDF content PDFIMPORT leaves out, one bit for each kind. |
| [`PDFIMPORTIMAGEPATH`](PDFIMPORTIMAGEPATH-System-Variable) | PDF Images (a folder next to the PDF file) | Sets the folder that PDFIMPORT saves extracted raster images to. |
| [`PDFIMPORTLAYERS`](PDFIMPORTLAYERS-System-Variable) | 0 (PDF layers) | Sets which layers PDFIMPORT puts the imported objects on. |
| [`PDFIMPORTMODE`](PDFIMPORTMODE-System-Variable) | 6 (apply lineweights, join segments) | Sets how PDFIMPORT builds the imported objects, one bit for each option. |
| [`PDFOSNAP`](PDFOSNAP-System-Variable) | 1 (On) | Controls whether object snaps find the geometry inside PDF underlays. |
| [`PDFSHXBESTFONT`](PDFSHXBESTFONT-System-Variable) | 0 (Off) | Controls whether PDFSHXTEXT compares every font and keeps the one that matches best. |
| [`PDFSHXLAYER`](PDFSHXLAYER-System-Variable) | ON (1) | Sets which layer the text created by PDF text recognition goes on. |
| [`PDFSHXTEXTSETTINGS`](PDFSHXTEXTSETTINGS-System-Variable) | 0 (Off) | Makes the next PDF text recognition open its settings first. |
| [`PDMODE`](PDMODE-System-Variable) | 0 (Dot) | Sets the shape used to draw point objects. |
| [`PDSIZE`](PDSIZE-System-Variable) | 0 (5% of the viewport height) | Sets the display size of point objects. |
| [`PELLIPSE`](PELLIPSE-System-Variable) | 0 (True ellipse) | Sets whether the ELLIPSE command creates a true ellipse or a polyline. |
| [`PERSPECTIVE`](PERSPECTIVE-Command) | 0 (Parallel) | Switches the current view between parallel and perspective projection. |
| [`PICKADD`](PICKADD-System-Variable) | 2 (Add) | Sets whether clicking an object adds it to the selection or replaces the selection. |
| [`PICKAUTO`](PICKAUTO-System-Variable) | 5 | Sets how a press on empty space or on an object starts a selection window. |
| [`PICKBOX`](PICKBOX-System-Variable) | 3 | Sets the size of the pick box at the cursor and how close a click must be to select an object. |
| [`PICKDRAG`](PICKDRAG-System-Variable) | 2 | Chooses how to start and finish an automatic selection area. |
| [`PICKFIRST`](PICKFIRST-System-Variable) | 1 (On) | Sets whether objects can be selected before a command starts. |
| [`PICKLOCKED`](PICKLOCKED-System-Variable) | 1 (Selectable) | Sets whether objects on locked layers can be selected. |
| [`PICKSTYLE`](PICKSTYLE-System-Variable) | 1 (Group selection on) | Sets whether picking one member of a group selects the whole group. |
| [`PLANLOCK`](PLANLOCK-System-Variable) | 0 (Off), or the option "Open drawings with the 2D lock on" | Locks the model view to the drafting plane, so that it stays a 2D plan view. |
| [`PLIMCHECK`](PLIMCHECK-System-Variable) | 0 (Off) | Turns limits checking on or off for the current paper space layout. |
| [`PLINEGEN`](PLINEGEN-System-Variable) | 0 (Off) | Drawing default for how linetype patterns run around the vertices of 2D polylines. |
| [`PLINEWID`](PLINEWID-System-Variable) | 0.0000 | Sets the default width of new polylines. |
| [`PLOTOFFSET`](PLOTOFFSET-System-Variable) | 0 (Printable area) | Sets where the plot offset is measured from. |
| [`PLOTROTMODE`](PLOTROTMODE-System-Variable) | 2 | Plot rotation setting kept for page setups that use it. |
| [`PLOTTRANSPARENCYOVERRIDE`](PLOTTRANSPARENCYOVERRIDE-System-Variable) | 1 (Use the plot setting) | Sets whether object transparency is used when you plot. |
| [`POINTCLOUD2DVSDISPLAY`](POINTCLOUD2DVSDISPLAY-System-Variable) | 0 | Sets whether point clouds show a box and a message in the 2D Wireframe visual style. |
| [`POINTCLOUDAUTOUPDATE`](POINTCLOUDAUTOUPDATE-System-Variable) | 0 (Off) | Point cloud setting for regenerating clouds automatically after changes. |
| [`POINTCLOUDBOUNDARY`](POINTCLOUDBOUNDARY-System-Variable) | 1 | Point cloud setting for showing the cloud boundary. |
| [`POINTCLOUDCACHESIZE`](POINTCLOUDCACHESIZE-System-Variable) | 512 | Point cloud setting for the memory cache size. |
| [`POINTCLOUDCLIPFRAME`](POINTCLOUDCLIPFRAME-System-Variable) | 2 (Shown, not plotted) | Sets whether the crop boundary of point clouds is shown and plotted. |
| [`POINTCLOUDDENSITY`](POINTCLOUDDENSITY-System-Variable) | 15 | Sets the percentage of the point limit that point clouds show. |
| [`POINTCLOUDLIGHTING`](POINTCLOUDLIGHTING-System-Variable) | 0 (No lighting) | Sets how point clouds are lit in shaded visual styles. |
| [`POINTCLOUDLIGHTSOURCE`](POINTCLOUDLIGHTSOURCE-System-Variable) | 0 (Key and fill light) | Sets the light used to shade point clouds. |
| [`POINTCLOUDLOCK`](POINTCLOUDLOCK-System-Variable) | 0 (Unlocked) | Sets whether new point clouds are attached locked. |
| [`POINTCLOUDLOD`](POINTCLOUDLOD-System-Variable) | 10 (Full detail) | Sets the level of detail of point clouds in tenths. |
| [`POINTCLOUDPOINTMAX`](POINTCLOUDPOINTMAX-System-Variable) | 10000000 | Sets the largest number of points that a point cloud shows. |
| [`POINTCLOUDPOINTMAXLEGACY`](POINTCLOUDPOINTMAXLEGACY-System-Variable) | 1500000 | Point cloud setting for the point limit of older point cloud formats. |
| [`POINTCLOUDPOINTSIZE`](POINTCLOUDPOINTSIZE-System-Variable) | 2 | Sets the size in pixels of each point in a point cloud. |
| [`POINTCLOUDRTDENSITY`](POINTCLOUDRTDENSITY-System-Variable) | 5 | Sets the percentage of points shown while you zoom, pan or orbit. |
| [`POINTCLOUDSHADING`](POINTCLOUDSHADING-System-Variable) | 0 (Off) | Point cloud shading setting. |
| [`POINTCLOUDVISRETAIN`](POINTCLOUDVISRETAIN-System-Variable) | 1 (On) | Point cloud setting for keeping scan and region visibility. |
| [`PSLTSCALE`](PSLTSCALE-System-Variable) | 1 (On) | Sets whether linetypes in layout viewports keep the same dash size on the sheet at every viewport scale. |
| [`QPLOCATION`](QPLOCATION-System-Variable) | 0 (Follows the cursor) | Sets where the Quick Properties panel appears. |
| [`QPMODE`](QPMODE-System-Variable) | 0 (Off) | Turns the Quick Properties panel on or off for selected objects. |
| [`QTEXTMODE`](QTEXTMODE-System-Variable) | 0 (Off) | Drawing setting for showing text as simple boxes. |
| [`QUAD`](QUAD-System-Variable) | 0 (Off) | Turns the Quad cursor menu on or off. |
| [`QUADCOMMANDLAUNCH`](QUADCOMMANDLAUNCH-System-Variable) | 0 (Off) | Sets whether a right-click over an object runs its default command at once. |
| [`QUADWIDTH`](QUADWIDTH-System-Variable) | 6 | Sets the number of columns in the expanded Quad cursor menu. |
| [`REFEDITNAME`](REFEDITNAME-System-Variable) | "" (empty) | Shows the name of the block or reference being edited in place. |
| [`REGENMODE`](REGENMODE-System-Variable) | 1 (On) | Drawing setting for automatic regeneration of the drawing. |
| [`REVCLOUDAPPROXARCLEN`](REVCLOUDAPPROXARCLEN-System-Variable) | 0 (Based on the view) | Sets the approximate arc length of new revision clouds. |
| [`REVCLOUDARCVARIANCE`](REVCLOUDARCVARIANCE-System-Variable) | ON (1) | Sets whether the arcs of a revision cloud have different lengths. |
| [`REVCLOUDCREATEMODE`](REVCLOUDCREATEMODE-System-Variable) | 1 (Rectangular) | Sets the shape a new revision cloud starts from in REVCLOUD. |
| [`REVCLOUDGRIPS`](REVCLOUDGRIPS-System-Variable) | 1 (On) | Controls which grips a selected revision cloud shows. |
| [`REVCLOUDLAYER`](REVCLOUDLAYER-System-Variable) | "." (use the current layer) | Sets the layer that new revision clouds are placed on. |
| [`SAVEFILEPATH`](SAVEFILEPATH-System-Variable) | "" (empty: an autosave folder inside the program's settings folder) | Sets the folder where automatic save copies are written. |
| [`SAVETIME`](SAVETIME-System-Variable) | 10 (minutes) | Sets the automatic save interval in minutes; 0 turns automatic save off. |
| [`SCALEPICKMODE`](SCALEPICKMODE-System-Variable) | 0 | Sets how SCALE reads a point picked at its scale factor prompt. |
| [`SDI`](SDI-System-Variable) | 0 (Off) | Controls whether one drawing or several drawings can be open at a time. |
| [`SELECTIONANNODISPLAY`](SELECTIONANNODISPLAY-System-Variable) | 1 | Sets whether a selected annotative object shows its other scale representations. |
| [`SELECTIONAREA`](SELECTIONAREA-System-Variable) | 1 (On) | Controls whether selection windows are filled with a see-through color. |
| [`SELECTIONAREAOPACITY`](SELECTIONAREAOPACITY-System-Variable) | 12 (percent) | Sets how strong the fill of selection windows is. |
| [`SELECTIONCYCLING`](SELECTIONCYCLING-System-Variable) | 0 (Off) | Controls whether clicking where objects overlap opens a list to pick from. |
| [`SELECTIONEFFECT`](SELECTIONEFFECT-System-Variable) | 1 (On) | Sets how selected objects are highlighted. |
| [`SELECTIONEFFECTCOLOR`](SELECTIONEFFECTCOLOR-System-Variable) | 0 (theme color) | Sets the color of the highlight on selected objects. |
| [`SELECTIONPREVIEW`](SELECTIONPREVIEW-System-Variable) | 3 (both) | Controls when objects light up as the cursor moves over them. |
| [`SELECTIONPREVIEWLIMIT`](SELECTIONPREVIEWLIMIT-Command) | 20000 | Sets how many objects are highlighted at most while a selection box is open. |
| [`SELECTSIMILARMODE`](SELECTSIMILARMODE-System-Variable) | 130 (layer and name) | Sets which properties, besides the object type, SELECTSIMILAR must match. |
| [`SETBYLAYERMODE`](SETBYLAYERMODE-System-Variable) | 255 (all) | Sets which properties SETBYLAYER resets to ByLayer. |
| [`SHADEDGE`](SHADEDGE-System-Variable) | 3 | Stores how faces and edges are shaded; kept for file exchange. |
| [`SHADEMODE`](SHADEMODE-System-Variable) | — | Sets the visual style of the current view. |
| [`SHORTCUTMENU`](SHORTCUTMENU-System-Variable) | 11 (shortcut menu) | Controls what a right-click in the drawing area does. |
| [`SHORTCUTMENUDURATION`](SHORTCUTMENUDURATION-System-Variable) | 250 (milliseconds) | Sets how long the right mouse button must be held to open the shortcut menu with time-sensitive right-click. |
| [`SHOWHIST`](SHOWHIST-System-Variable) | 1 (per solid) | Controls whether the original shapes stored in the history of 3D solids are shown. |
| [`SKETCHINC`](SKETCHINC-System-Variable) | 0.1 | Sets the record increment of SKETCH, the smallest distance between recorded points. |
| [`SKPOLY`](SKPOLY-System-Variable) | 0 (lines) | Sets the kind of object SKETCH creates. |
| [`SKTOLERANCE`](SKTOLERANCE-System-Variable) | 0.5 | Sets how closely a sketched spline follows the sketched points. |
| [`SMOOTHMESHCONVERT`](SMOOTHMESHCONVERT-System-Variable) | 0 | Sets whether meshes converted to solids or surfaces are smooth or faceted, and whether flat faces are merged. |
| [`SMOOTHMESHMAXLEV`](SMOOTHMESHMAXLEV-System-Variable) | 4 | Sets the highest smoothness level MESHSMOOTHMORE goes to. |
| [`SNAPANG`](SNAPANG-System-Variable) | 0 (degrees) | Sets the rotation angle of snap, grid, crosshair and Ortho directions in the current UCS. |
| [`SOLIDHIST`](SOLIDHIST-System-Variable) | 0 (Off) | Controls whether new 3D solids keep a history of the shapes they were built from. |
| [`SORTENTS`](SORTENTS-System-Variable) | 127 | Stores which operations follow the draw order of objects; kept for file exchange. |
| [`SPLFRAME`](SPLFRAME-System-Variable) | 0 (Off) | Controls whether the control frame of spline-fit 3D polylines is drawn. |
| [`SPLINESEGS`](SPLINESEGS-System-Variable) | 8 | Sets how many segments each span of a spline-fit polyline is drawn with. |
| [`SPLINETYPE`](SPLINETYPE-System-Variable) | 6 | Stores the spline kind for spline-fit polylines; kept for file exchange. |
| [`SSFOUND`](SSFOUND-System-Variable) | "" (empty) | Shows the path of the sheet set found for the drawing that was opened last. |
| [`SSLOCATE`](SSLOCATE-System-Variable) | 1 (On) | Controls whether the sheet set of a drawing is found and opened when the drawing is opened. |
| [`SSMAUTOOPEN`](SSMAUTOOPEN-System-Variable) | 1 (On) | Controls whether the Sheet Set Manager opens when a drawing that belongs to a sheet set is opened. |
| [`SSMPOLLTIME`](SSMPOLLTIME-System-Variable) | 60 (seconds) | Sets how often, in seconds, the status of sheets in the Sheet Set Manager is checked again. |
| [`SSMSHEETSTATUS`](SSMSHEETSTATUS-System-Variable) | 2 (check regularly) | Controls how the Sheet Set Manager checks the status of sheets, such as a missing or already open drawing. |
| [`SSMSTATE`](SSMSTATE-System-Variable) | 0 (closed) | Shows whether the Sheet Set Manager is open. |
| [`STATUSBAR`](STATUSBAR-System-Variable) | 1 (Shown) | Shows or hides the status bar. |
| [`SURFACEASSOCIATIVITY`](SURFACEASSOCIATIVITY-System-Variable) | 1 (On) | Controls whether new surfaces stay linked to the objects they were made from. |
| [`SURFACEAUTOTRIM`](SURFACEAUTOTRIM-System-Variable) | 0 | Sets whether PROJECTGEOMETRY trims a surface with the curves it projects onto it. |
| [`SURFACEMODELINGMODE`](SURFACEMODELINGMODE-System-Variable) | 0 | Sets whether new surfaces are procedural or NURBS surfaces. |
| [`SURFTAB1`](SURFTAB1-System-Variable) | 6 | Sets the number of divisions in the M direction of meshes made by REVSURF, RULESURF, TABSURF and EDGESURF. |
| [`SURFTAB2`](SURFTAB2-System-Variable) | 6 | Sets the number of divisions in the N direction of meshes made by REVSURF and EDGESURF. |
| [`SURFTYPE`](SURFTYPE-System-Variable) | 6 (cubic B-spline) | Sets the kind of smoothing PEDIT Smooth surface applies to polygon meshes. |
| [`SURFU`](SURFU-System-Variable) | 6 | Sets the surface density in the M direction when PEDIT smooths a polygon mesh. |
| [`SURFV`](SURFV-System-Variable) | 6 | Sets the surface density in the N direction when PEDIT smooths a polygon mesh. |
| [`TABLELAYER`](TABLELAYER-System-Variable) | "." (use the current layer) | Sets the layer that new tables are placed on. |
| [`TEXTFILL`](TEXTFILL-System-Variable) | 1 (filled) | Controls whether TrueType text is drawn filled or as outlines. |
| [`TEXTLAYER`](TEXTLAYER-System-Variable) | "" (empty: the current layer) | Sets the layer that new text and multiline text are placed on. |
| [`TEXTQLTY`](TEXTQLTY-System-Variable) | 50 | Stores the smoothness of TrueType text outlines; kept for file exchange. |
| [`TEXTSIZE`](TEXTSIZE-System-Variable) | 2.5 | Sets the default height of new text drawn with a text style that has no fixed height. |
| [`TEXTSTYLE`](TEXTSTYLE-System-Variable) | Standard | Shows the name of the current text style. |
| [`THICKNESS`](THICKNESS-System-Variable) | 0 | Holds the default 3D thickness of new objects. |
| [`TILEMODE`](TILEMODE-System-Variable) | 1 (Model) | Switches between model space and the paper layouts. |
| [`TRACEWID`](TRACEWID-System-Variable) | 0.05 | Holds the default width of traces. |
| [`TRIMEXTENDMODE`](TRIMEXTENDMODE-System-Variable) | 1 (Quick) | Sets whether TRIM and EXTEND start in Quick or Standard mode. |
| [`TXT2MTXTCOMBINEMTEXT`](TXT2MTXTCOMBINEMTEXT-System-Variable) | 1 (Combine) | Sets whether TXT2MTXT combines the selected text into one multiline text object. |
| [`TXT2MTXTLINESPACING`](TXT2MTXTLINESPACING-System-Variable) | 1 (Uniform) | Sets whether TXT2MTXT gives the combined text uniform line spacing. |
| [`TXT2MTXTTEXTORDER`](TXT2MTXTTEXTORDER-System-Variable) | 0 (Top down) | Sets the order in which TXT2MTXT joins the selected text. |
| [`TXT2MTXTWORDWRAP`](TXT2MTXTWORDWRAP-System-Variable) | 1 (On) | Sets whether TXT2MTXT runs the combined lines on as one wrapped paragraph. |
| [`UCSDETECT`](UCSDETECT-System-Variable) | 1 (On) | Turns the dynamic UCS on or off. |
| [`UCSFOLLOW`](UCSFOLLOW-System-Variable) | 0 (Off) | Sets whether the view turns to the plan view of the UCS when the UCS changes. |
| [`UCSORTHO`](UCSORTHO-System-Variable) | 1 (On) | Sets whether an orthographic view preset also sets the matching orthographic UCS. |
| [`UCSVIEW`](UCSVIEW-System-Variable) | 1 (On) | Sets whether a saved named view keeps the current UCS. |
| [`UNITMODE`](UNITMODE-System-Variable) | 0 | Sets whether feet, inches and fractions are shown in the form they are typed. |
| [`UOSNAP`](UOSNAP-System-Variable) | 1 (On) | Turns object snaps to the geometry inside PDF, DWF and DGN underlays on or off, all at once. |
| [`UOSNAP0`](UOSNAP0-System-Variable) | Not applicable | Turns off object snaps to underlay geometry; it sets UOSNAP to 0. |
| [`UOSNAP1`](UOSNAP1-System-Variable) | Not applicable | Turns on object snaps to underlay geometry; it sets UOSNAP to 1. |
| [`USERI`](USERI-System-Variable) | 0 | Stores your own whole numbers in five registers, USERI1 to USERI5. |
| [`USERI1`](USERI1-System-Variable) | 0 | An integer kept in the drawing for your own use (scripts, macros, add-ons). |
| [`USERI2`](USERI2-System-Variable) | 0 | An integer kept in the drawing for your own use (scripts, macros, add-ons). |
| [`USERI3`](USERI3-System-Variable) | 0 | An integer kept in the drawing for your own use (scripts, macros, add-ons). |
| [`USERI4`](USERI4-System-Variable) | 0 | An integer kept in the drawing for your own use (scripts, macros, add-ons). |
| [`USERI5`](USERI5-System-Variable) | 0 | An integer kept in the drawing for your own use (scripts, macros, add-ons). |
| [`USERR`](USERR-System-Variable) | 0 | Stores your own real numbers in five registers, USERR1 to USERR5. |
| [`USERR1`](USERR1-System-Variable) | 0 | A real number kept in the drawing for your own use (scripts, macros, add-ons). |
| [`USERR2`](USERR2-System-Variable) | 0 | A real number kept in the drawing for your own use (scripts, macros, add-ons). |
| [`USERR3`](USERR3-System-Variable) | 0 | A real number kept in the drawing for your own use (scripts, macros, add-ons). |
| [`USERR4`](USERR4-System-Variable) | 0 | A real number kept in the drawing for your own use (scripts, macros, add-ons). |
| [`USERR5`](USERR5-System-Variable) | 0 | A real number kept in the drawing for your own use (scripts, macros, add-ons). |
| [`USERS1`](USERS1-System-Variable) | "" (empty) | A text kept for your own use (scripts, macros, add-ons) while the drawing is open. |
| [`USERS2`](USERS2-System-Variable) | "" (empty) | A text kept for your own use (scripts, macros, add-ons) while the drawing is open. |
| [`USERS3`](USERS3-System-Variable) | "" (empty) | A text kept for your own use (scripts, macros, add-ons) while the drawing is open. |
| [`USERS4`](USERS4-System-Variable) | "" (empty) | A text kept for your own use (scripts, macros, add-ons) while the drawing is open. |
| [`USERS5`](USERS5-System-Variable) | "" (empty) | A text kept for your own use (scripts, macros, add-ons) while the drawing is open. |
| [`USRTIMER`](USRTIMER-System-Variable) | 1 (On) | Turns the user elapsed timer on or off. |
| [`VIEWPORTLAYER`](VIEWPORTLAYER-System-Variable) | "." (use the current layer) | Sets the layer that new layout viewports are placed on. |
| [`VISRETAIN`](VISRETAIN-System-Variable) | 1 (On) | Sets whether your changes to external reference layers survive a reload. |
| [`VPCONTROL`](VPCONTROL-System-Variable) | 1 (Shown) | Shows or hides the viewport controls in the drawing's corner. |
| [`VPHIGHLIGHT`](VPHIGHLIGHT-System-Variable) | 1 (On) | Turns on or off the outline around the Model viewport under the cursor. |
| [`VPHIGHLIGHTOPACITY`](VPHIGHLIGHTOPACITY-System-Variable) | 50 | Sets how strong the hover outline of Model viewports is, in percent. |
| [`VSCURRENT`](VSCURRENT-System-Variable) | Wireframe 2D | Sets the visual style of the current view. |
| [`VSEDGECOLOR`](VSEDGECOLOR-System-Variable) | BLACK | Sets the edge color of the shaded-with-edges visual styles. |
| [`VSEDGESMOOTH`](VSEDGESMOOTH-System-Variable) | 1 | Sets the crease angle below which mesh edges are not drawn in the shaded-with-edges visual styles. |
| [`VSOCCLUDEDEDGES`](VSOCCLUDEDEDGES-System-Variable) | 0 | Shows the edges of 3D solids that faces hide as dashed lines in the Hidden visual style. |
| [`WINDOWAREACOLOR`](WINDOWAREACOLOR-System-Variable) | 0 (Theme color) | Sets the fill color of the window selection area (dragged left to right). |
| [`WINDOWSAREACOLOR`](WINDOWSAREACOLOR-System-Variable) | 0 (Theme color) | Sets the fill color of the window selection area (dragged left to right). |
| [`WIPEOUTFRAME`](WIPEOUTFRAME-System-Variable) | 1 (Shown and plotted) | Sets whether the frames of wipeouts are shown and plotted. |
| [`WORLDVIEW`](WORLDVIEW-System-Variable) | 1 (World) | Sets whether 3D view input is taken relative to the world coordinate system or the current UCS. |
| [`XCLIPFRAME`](XCLIPFRAME-System-Variable) | 2 (Shown, not plotted) | Sets whether the clip boundaries of clipped blocks and external references are shown and plotted. |
| [`XDWGFADECTL`](XDWGFADECTL-System-Variable) | 50 | Sets how much external references fade toward the background, in percent. |
| [`XEDIT`](XEDIT-System-Variable) | 1 (On) | Sets whether other drawings may edit this drawing in place when it is used as an external reference. |
| [`XFADECTL`](XFADECTL-System-Variable) | 70 | Sets how much objects outside the reference being edited fade, in percent. |
| [`XNOTIFYTIME`](XNOTIFYTIME-System-Variable) | 5 | Sets how many minutes pass between the checks for attached drawing references changed on disk. |
| [`XREFLAYER`](XREFLAYER-System-Variable) | . (Current layer) | Sets the layer that new external references go on. |
| [`XREFNOTIFY`](XREFNOTIFY-System-Variable) | 2 (Report changed references) | Sets whether you are told that an attached drawing reference changed on disk. |
| [`XREFOVERRIDE`](XREFOVERRIDE-System-Variable) | 0 (Their own properties) | Sets whether the objects of an attached drawing reference draw with the properties of their layer. |
| [`ZOOMFACTOR`](ZOOMFACTOR-System-Variable) | 60 | Sets how far one step of the mouse wheel zooms. |
| [`ZOOMWHEEL`](ZOOMWHEEL-System-Variable) | 0 (Normal) | Sets the direction in which the mouse wheel zooms. |
