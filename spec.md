# Last Edition

Publish the current StarHermit Engine 1.55.0 game to Starhermit production as **Last Edition**, with original cover art, a distinct favicon and a complete catalog description. Keep the existing gameplay and local-save compatibility.

The editable package is `game/`; `dist/` contains the production web upload. Declare artwork and description in `game/starhermit.txt` and include them in the generated integrity index.

<!-- display-localization:start -->

### Display language

Authored UI text, canvas labels, selector options and composed messages resolve through the packaged string catalog. Message keys are stable hashes, so long story passages fit the runtime’s string-key limit. Display translation preserves simulation and protocol values, interpolated player names and entered text. The source English catalog is shipped; additional languages are available only when their entire catalog has validated translations.

The language panel opens with F2, saves the player’s choice and offers Automatic to follow the account or device language. Packaged script fonts apply to both native and browser text. Touch button labels follow the selected language immediately, including changes during play.

<!-- display-localization:end -->

On engine 1.53.0 and later, browser play through WebGL 2 compiles a frame's shader programs together and holds that frame until they are linked, blends skinned meshes in one pass, reuses the window pass's depth, and uses a hardware WebGL 2 context when WebGPU's adapter is software.

On engine 1.55.0 (host API minor 55), slow devices get the engine's resolution and quality budget at the lowest graphics levels.
