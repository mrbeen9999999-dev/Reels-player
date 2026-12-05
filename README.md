# Reels Player (Android, Kotlin + Jetpack Compose + Media3)

## GitHub വഴി APK build ചെയ്യാൻ
1. GitHub-ൽ പുതിയ repository ഉണ്ടാക്കുക.
2. ഈ ഫോൾഡറിലെ എല്ലാ ഫയലുകളും (`.github` ഫോൾഡർ ഉൾപ്പെടെ) repo-യുടെ root-ൽ upload/push ചെയ്യുക.
3. Repo → Actions ടാബ് → "Build APK" workflow തനിയെ ഓടും (അല്ലെങ്കിൽ Run workflow ക്ലിക്ക് ചെയ്യുക).
4. പൂർത്തിയായാൽ run തുറന്ന് താഴെ Artifacts-ൽ നിന്ന് `ReelsPlayer-debug-apk` ഡൗൺലോഡ് ചെയ്യുക.
5. Zip extract ചെയ്ത് `app-debug.apk` ഫോണിൽ install ചെയ്യുക (Unknown sources allow ചെയ്യണം).
