# Playlet casting fix

Fork snapshot of [iBicha/playlet](https://github.com/iBicha/playlet) (v0.48.11) with a fix for
"Invalid or missing screen id secret" (HTTP 403) on TV code pairing and casting.

YouTube now requires a screen id secret: request `generate_screen_id?enable_screen_id_secret_generation=true`
and send `screenIdSecret` with `get_pairing_code`, `register_pairing_code` and `bc/bind`.

The release `playlet-lib.zip` can be loaded by the store Playlet app as a custom library URL.
