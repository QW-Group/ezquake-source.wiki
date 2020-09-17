Rulesets restrict or disable functionality in the client, to allow a player to ensure their settings are tournament legal.  The client has one ruleset active at all times, and cannot be changed when connected to the server.  The client will announce the currently active ruleset when replying to `f_ruleset` requests.

Rulesets available

- `default` - most permissive, not valid for any tournaments
- `smackdown` - the most common, named after the 4v4 tournament
- `qcon` - strictest ruleset, created for the QuakeCon 2016 2v2 tournament
- `thunderdome` - more permissive than smackdown, named after the duel tournament
- `mtfl` - Moscow Team Fortress League, very Team Fortress specific

Comparison

|Functionality|Smackdown|Qcon|Thunderdome|MTFL|Default|
|-------------|---------|----|-----------|----|-------|
|Textured backpacks|&#9744; No|&#9744; No|&#9745; Yes|&#9745; Yes|&#9745; Yes|
|Simple backpacks|&#9744; No|&#9744; No|&#9745; Yes|&#9745; Yes|&#9745; Yes|
|Outline world|&#9744; No|&#9744; No|&#9744; No|&#9744; No|&#9744; No|Cheats-only|
|Outline backpacks|&#9744; No|&#9744; No|&#9744; No|&#9745; Yes|&#9745; Yes|
|Outline eyes/lightning|&#9744; No|&#9744; No|&#9744; No|&#9744; No|&#9744; No|
|Outline other models|&#9744; No(1)|&#9744; No|&#9744; No(1)|&#9745; Yes|&#9745; Yes|
|Allow timerefresh|&#9744; No|&#9744; No|&#9744; No|&#9745; Yes|&#9745; Yes|
|Allow alternate player.mdl|&#9745; Yes|&#9744; No|&#9745; Yes|&#9745; Yes|&#9745; Yes|
|Max network FPS|77|77|77|72|72|
|Message triggers|&#9744; No|&#9744; No|&#9744; No|&#9745; Yes|&#9745; Yes|
|Packet command|&#9744; No|&#9744; No|&#9744; No|&#9745; Yes|&#9745; Yes|
|Fancy particles/sparks|&#9744; No|&#9744; No|&#9745; Yes|&#9745; Yes|&#9745; Yes|
|Transparent LG beam|&#9744; No|&#9744; No|&#9745; Yes|&#9745; Yes|&#9745; Yes|
|Allow `gl_polygonoffset`|&#9745; Yes|&#9744; No|&#9745; Yes|&#9745; Yes|&#9745; Yes|
|Allow hud picture changes|&#9745; Yes|&#9744; No|&#9745; Yes|&#9745; Yes|&#9745; Yes|
|Movement scripts|&#9744; No|&#9744; No|&#9744; No|&#9745; Yes|&#9745; Yes|
|Allow `cl_idrive`|&#9744; No|&#9744; No|&#9744; No|&#9745; Yes|&#9745; Yes|
|Allow `cl_hud`|&#9744; No|&#9744; No|&#9744; No|&#9745; Yes|&#9745; Yes|
|Allow `cl_rollalpha`|&#9744; No|&#9744; No|&#9745; Yes|&#9745; Yes|&#9745; Yes|
|Allow `r_shiftbeam`|&#9744; No|&#9744; No|&#9744; No|&#9745; Yes|&#9745; Yes|
|Allow `cl_c2spps`|&#9744; No|&#9744; No|&#9744; No|&#9744; No|&#9745; Yes|
|Flat textures|&#9745; Yes|&#9745; Yes|&#9745; Yes|&#9744; No|&#9745; Yes|
|r_fullbrightskins|&#9745; Yes|&#9745; Yes|&#9745; Yes|&#9744; No|&#9745; Yes|
|enemyforceskins|&#9745; Yes|&#9745; Yes|&#9745; Yes|&#9745; Yes|&#9745; Yes|
|Allow %e/%o reporting|&#9745; Yes|&#9745; Yes|&#9745; Yes|&#9744; No|&#9745; Yes|

(1) Allowable in 3.1/3.5, blocked since 3.2/3.6 until a replacement found

Notes
- `Max network FPS` only takes effect if the server doesn't specify a value
- `Flat textures`: `/r_drawflat`, `/gl_textureless`, `/gl_picmip`, `/gl_max_size` are restricted to block this
