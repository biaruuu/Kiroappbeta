# Kiro Beta

Install the test APK from [Releases](https://github.com/biaruuu/Kiroappbeta/releases). Kiro Beta uses `com.biaruuu.kiro.beta` and can be installed alongside Kiro. Test builds use the runner's debug signing key. If a later beta has a different signature, Android will require uninstalling the previous beta first, which clears its local data.

The CI and Release workflows use this repository's own GitHub token. Release publishes a prerelease here. No production signing files are needed.

Browse uses AniList for the New feed. Optional repository secrets include `GOOGLE_SERVICES_JSON` for the beta application ID (sign-in and the live Filipino dub list), `TMDB_API_KEY` for extra metadata and `CATALOG_ANON_KEY` for the optional catalog.
