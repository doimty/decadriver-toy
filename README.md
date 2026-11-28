# Decadriver · 白帝 Decadriver 独立 App

Standalone iOS app for the white Decadriver (白帝) toy with card insertion.
Swift + WKWebView loading local `Decadriver/decadriver.html`; assets in `Decadriver/assets/`.

- Package: `com.doimty.decadriver`, min iOS 15.0, unsigned (sign it yourself).
- UI: white buckle, magenta side handles (tap to open/insert), centre card slot,
  10-rider card deck (9 Heisei + Decade), red World Finder LED, sound/BGM toggles.
- Flow: pick a Rider card → tap 插入卡片 (or a handle) → handles open, card slides
  into the slot, handles close, LED lights, "Kamen Ride: <name>!" plays → 取出 to eject.

## Audio (placeholder → real)

`assets/sounds/<rider>.mp3` are currently the FKT name voices (placeholder).
When the real xxxiranook "Kamen Ride: <name>!" clips are extracted from the
虫虫助手 APK (假面骑士帝骑品红模拟器 v1.4, com.xxxiranook.DecadeDriver),
replace each `<rider>.mp3` one-for-one with the real clip — same filenames,
no code change. Decade's placeholder is the FKT final-kamen-ride-decade clip.

Direct APK link (only reachable from a Chinese phone network):
https://d2.dccztux.com/g/v6/HeAd8N4bTD4nCz5.apk (1041.38 MB, MD5 5dc2f96fb053bde3d39ef63d191f56c6)

## Build / push

CI: GitHub Actions, macos-26 (same workflow shape as ktouch-toy).
Push with `python3 ~/workspace/decadriver-push.py` (Git Database API via custom.github-push).
