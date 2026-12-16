# Neon Duel

A one-player card duel board in black and neon red: a 24-card deck drawn from a holographic orb, six field zones, a fusion zone and fusion slot, Graveyard, Banished pile, LP 4000, a 0–50 counter, dice, coin and a Hide hand button.

## Get the app

Every push to `main` builds the Android app on GitHub. Open **Releases** and download `NeonDuel.apk` from the newest build, then install it on your phone (allow "install unknown apps" when asked).

## Build it yourself

Open this folder in Android Studio and run **Build → Build App Bundle(s) / APK(s) → Build APK(s)**, or run `./gradlew assembleDebug`.

## Where things are

- `app/src/main/assets/index.html` — the whole board (HTML, CSS and JavaScript)
- `app/src/main/assets/img/` — card art (`c01.webp` … `c25.webp` full size, `t01.webp` … `t25.webp` light copies), card back and field
- `app/src/main/java/com/anas/neonduel/MainActivity.java` — the WebView that shows the board
