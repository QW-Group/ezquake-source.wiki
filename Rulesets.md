# Rulesets

Rulesets restrict or disable functionality in the client, to allow a player to ensure their settings are tournament legal.  The client has one ruleset active at all times, and cannot be changed when connected to the server.  The client will announce the currently active ruleset when replying to `f_ruleset` requests.

### Rulesets available

- `default` - most permissive, not valid for any tournaments
- `smackdown` - the most common, named after the 4v4 tournament
- `qcon` - strictest ruleset, created for the QuakeCon 2016 2v2 tournament
- `thunderdome` - more permissive than smackdown, named after the duel tournament
- `mtfl` - Moscow Team Fortress League, very Team Fortress specific
- `2024` -  [Unpublished] - clone of smackdown, with `cl_idrive` allowed

### Functionality

|Functionality|Smackdown|Qcon|Thunderdome|MTFL|Default|2024|
|-------------|---------|----|-----------|----|-------|----|
|Textured backpacks|&#9744; No|&#9744; No|&#9745; Yes|&#9745; Yes|&#9745; Yes|&#9744; No|
|Simple backpacks|&#9744; No|&#9744; No|&#9745; Yes|&#9745; Yes|&#9745; Yes|&#9744; No|
|Outline world|&#9744; No|&#9744; No|&#9744; No|&#9744; No|&#9744; No|&#9744; No|
|Outline backpacks|&#9744; No|&#9744; No|&#9744; No|&#9745; Yes|&#9745; Yes|&#9744; No|
|Outline eyes/lightning|&#9744; No|&#9744; No|&#9744; No|&#9744; No|&#9744; No|&#9744; No|
|Outline other models|&#9745; Yes|&#9744; No|&#9745; Yes|&#9745; Yes|&#9745; Yes|&#9745; Yes|
|Outline map edges|&#9745; Yes|&#9744; No|&#9745; Yes|&#9745; Yes|&#9745; Yes|&#9745; Yes|
|Allow timerefresh|&#9744; No|&#9744; No|&#9744; No|&#9745; Yes|&#9745; Yes|&#9744; No|
|Allow alternate player.mdl|&#9745; Yes|&#9744; No|&#9745; Yes|&#9745; Yes|&#9745; Yes|&#9745; Yes|
|Max network FPS|77|77|77|72|72|77|
|Message triggers|&#9744; No|&#9744; No|&#9744; No|&#9745; Yes|&#9745; Yes|&#9744; No|
|Packet command|&#9744; No|&#9744; No|&#9744; No|&#9745; Yes|&#9745; Yes|&#9744; No|
|Fancy particles/sparks|&#9744; No|&#9744; No|&#9745; Yes|&#9745; Yes|&#9745; Yes|&#9744; No|
|Transparent LG beam|&#9744; No|&#9744; No|&#9745; Yes|&#9745; Yes|&#9745; Yes|&#9744; No|
|Allow `gl_polygonoffset`|&#9745; Yes|&#9744; No|&#9745; Yes|&#9745; Yes|&#9745; Yes|&#9745; Yes|
|Allow hud picture changes|&#9745; Yes|&#9744; No|&#9745; Yes|&#9745; Yes|&#9745; Yes|&#9745; Yes|
|Movement scripts|&#9744; No|&#9744; No|&#9744; No|&#9745; Yes|&#9745; Yes|&#9744; No|
|Allow `cl_idrive`|&#9744; No|&#9744; No|&#9744; No|&#9745; Yes|&#9745; Yes|&#9745; Yes|
|Allow `cl_hud`|&#9744; No|&#9744; No|&#9744; No|&#9745; Yes|&#9745; Yes|&#9744; No|
|Allow `cl_rollalpha`|&#9744; No|&#9744; No|&#9745; Yes|&#9745; Yes|&#9745; Yes|&#9744; No|
|Limit `cl_rollangle`|&#9745; Yes|&#9745; Yes|&#9745; Yes|&#9744; No|&#9744; No|&#9745; Yes|
|Allow `r_shiftbeam`|&#9744; No|&#9744; No|&#9744; No|&#9745; Yes|&#9745; Yes|&#9744; No|
|Allow `cl_c2spps`|&#9744; No|&#9744; No|&#9744; No|&#9744; No|&#9745; Yes|&#9744; No|
|Flat textures|&#9745; Yes|&#9745; Yes|&#9745; Yes|&#9744; No|&#9745; Yes|&#9745; Yes|
|r_fullbrightskins|&#9745; Yes|&#9745; Yes|&#9745; Yes|&#9744; No|&#9745; Yes|&#9745; Yes|
|enemyforceskins|&#9745; Yes|&#9745; Yes|&#9745; Yes|&#9745; Yes|&#9745; Yes|&#9745; Yes|
|Allow %e/%o reporting|&#9745; Yes|&#9745; Yes|&#9745; Yes|&#9744; No|&#9745; Yes|&#9745; Yes|

(1) Allowable in 3.1/3.5, blocked since 3.2/3.6 until a replacement found

Notes
- `Max network FPS` only takes effect if the server doesn't specify a value
- `Flat textures`: `/r_drawflat`, `/gl_textureless`, `/gl_picmip`, `/gl_max_size` are restricted to block this

### Explanation

|Functionality|Reason for restriction|Examples|
|-------------|----------------------|--------|
|Simple backpacks|Enhances visibility of backpacks|[4v4](https://www.dropbox.com/s/46u1c6zdlvv268b/20200426_214610.mp4?dl=0), [other pov](https://www.dropbox.com/s/chsbw3gb44d0r6y/20200426_215909.mp4?dl=0)|
|Textured backpacks|Enhances visibility of backpacks||
|Flat textures|World/item visibility|
|Outline backpacks|Enhances visibility of backpacks, potentially through walls on buggy drivers||
|Outline other models|`/gl_outline 1` High outline values make objects easier to see|
|Outline map edges|`/r_fx_geometry 1` map edges have a contour|
|Outline eyes/lightning|Outline makes eyes easier to see... need to test LG|
|Outline world|Map-making function, shows platforms/doors moving behind other walls|
|Allow timerefresh|Is this due to a historic bug?  need to look into.  Pretty sure timerefresh is broken on new drivers anyway with all the buffering|
|Allow alternate player.mdl|Captain Bubs model|[forum post](https://www.quakeworld.nu/forum/topic/6073)|
|Max network FPS|Player physics is applied each frame, high frames = higher acceleration - only used if server doesn't specify||
|Message triggers|Can be used to remotely start sound timers, exploit %e reporting?|
|Packet command|Could be used to fire events in other programs (pangela?... bgnr tested this)|
|Fancy particles/sparks|Can be used to turn off LG beam/particles, eliminating other players ability to blind you|
|Transparent LG beam|Can be used to turn off LG beam/particles, eliminating other players ability to blind you|
|Allow `r_shiftbeam`|Unsure - possibly another anti-no-lg-beam?|
|Allow `gl_polygonoffset`|Unsure, possibly buggy drivers?|
|Allow hud picture changes|General policy that you cannot post notes/permanent messages to yourself to set item timers etc|
|Allow `cl_hud`|General policy that you cannot post notes/permanent messages to yourself to set item timers etc|
|Movement scripts|Blocks automated rocket jumping/strafing etc|
|Allow `cl_idrive`|Removes penalty for pressing left&right at same time (was originally a movement script)|
|Allow `cl_rollalpha`|Opponents tilt but player view doesn't - used to see opponent coming round corner|
|Allow `cl_c2spps`|Restricts number of outgoing client>server packets - used in TF to stop landing noises (mvdsv bug when duplicating 3rd packet?)|
|r_fullbrightskins|Basic visibility of opponents|
|enemyforceskins|Allows enemies to be uniquely identified by different skins (easier to track who has item or is weak etc)|
|Allow %e/%o reporting|Qizmo/cheapo report of how many enemies/friends in last network packet|
