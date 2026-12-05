# OMODA EV Launcher V3.0
Android 14 AI Box / 2560 x 960 target.
Build: upload all files including .github to GitHub; Actions > Build APK > Run workflow; download artifact.
Artwork: cropped generated concept image, car and landscape are a single static image, not a 3D model. No telemetry is baked into the background. Wallpaper replacement replaces both car and scenery.
Weather: tap Weather or Settings > Weather location and enter latitude/longitude; Open-Meteo internet request, temperature and humidity only. Media buttons dispatch Android media keys; compatibility depends on player.
BLE: tap OBD2, grant permissions, tap again, select adapter. FFF0/FFF1/FFF2 assumed; speed PID 010D and ATRV adapter supply voltage only. High-voltage SOC/range/temperature unavailable until verified vehicle-specific PIDs. No climate control.
Not compiled or tested on actual hardware. No APK included.
