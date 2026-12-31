# Üçüncü taraf bileşenler

Projeye giren her üçüncü taraf parça burada lisansıyla listelenir (`CLAUDE.md` §1.1). Hepsi ücretsizdir.

| Bileşen | Sürüm | Kaynak | Lisans | Not |
|---|---|---|---|---|
| Unity Editor ve çekirdek modüller | 6000.6.7f1 | unity.com | Unity Terms of Service | |
| Universal RP, Shader Graph | 17.6.0 | Çekirdek paket | Unity Companion License | |
| Input System | 1.20.1 | Unity Registry | Unity Companion License | |
| uGUI / TextMeshPro | 2.6.0 | Çekirdek paket | Unity Companion License | |
| Unity Pipeline (`com.unity.pipeline`) | 1.2.0 | Unity Registry | Unity Terms of Service | Yalnızca editör otomasyonu için |
| Entities, Entities Graphics, Netcode for Entities, Transport, Physics, Collections | 6.6.0 | Çekirdek paketler | Unity Companion License | |
| Mathematics | 1.4.0 | Çekirdek paket | Unity Companion License | |
| Character Controller | 1.4.5 | Unity Registry | Unity Companion License | |
| Cinemachine | 6.6.0 | Çekirdek paket | Unity Companion License | |
| Visual Effect Graph | 17.6.0 | Çekirdek paket | Unity Companion License | |
| Multiplayer Play Mode | 3.0.0 | Çekirdek paket | Unity Companion License | Yalnızca editör |
| Test Framework, Performance Testing API | 1.8.0 / 6.6.0 | Çekirdek paketler | Unity Companion License | Yalnızca test |
| Steamworks.NET | 2025.165.0 | github.com/rlabrecque/Steamworks.NET | MIT | Valve'ın `steam_api64.dll` dosyasını içerir; o dosya Steamworks SDK sözleşmesine tabidir. Lisans metni build ile birlikte gelir: `Licenses/Steamworks.NET.txt` |
| Unity'nin Claude Code eklentisi (`unity@unity-agent-plugin`) | — | github.com/Unity-Technologies/unity-agent-plugin | Unity Companion License | Yalnızca geliştirme aracı, oyuna girmez |

## Sanat
Tüm modeller, dokular ve animasyonlar bu projede Blender betikleriyle üretilir; dışarıdan hazır asset yoktur. Arayüz çerçeveleri ve logo da betikle çizilir (`Tools/Blender/ui_skin.py`, `ui_logo.py`).

## Yazı tipleri
Oyunla birlikte font dosyası dağıtılmaz. Arayüz, oyuncunun Windows'unda kurulu Segoe UI ve Palatino Linotype yazı tiplerini çalışırken sistemden okur; bulamazsa motorun varsayılan yazı tipini kullanır. Logo resmi Palatino Linotype harfleriyle çizilmiştir.

## Ses
Oyundaki 253 ses dosyasının 159'u bu projede kendi Python kodumuzla üretildi (`Tools/Audio/`), kayıt içermez ve üçüncü taraf lisansı gerektirmez:
- 63 ses efekti türü (124 dosya): vuruş, ölüm, patlama, yıldırım, kristal, seviye atlama, zafer, yenilgi, ruh kandili, yetenek ağacı ve ötekiler
- 20 müzik: `Music*_2` ve `Music*_3`
- 15 ortam sesi: `LoopWind_*_2`, `_3` ve `_4`

Kalan 94 dosya (48 efekt türü, 10 müzik, 5 ortam sesi) aşağıdaki CC0 kayıtlardan hazırlandı (kesme, katmanlama, ses düzeyi). CC0 atıf istemez; kaynaklar yine de yazılır. Aşağıda adı geçmeyen her ses kendi üretimimizdir.

| Paket | Yükleyen | Kaynak | Lisans | Oyundaki dosyalar |
|---|---|---|---|---|
| 100 CC0 metal and wood SFX | rubberduck | opengameart.org/content/100-cc0-metal-and-wood-sfx | CC0 | Hatch |
| 100 CC0 SFX #2 | rubberduck | opengameart.org/content/100-cc0-sfx-2 | CC0 | LoopWind_2, Thunder |
| 150 Combat Sound Effects | untamedpixels | opengameart.org/content/150-combat-sound-effects | CC0 | Awaken, Bone, BossRing, BossSlam, Charge, Crit, Fireball, Fountain, Frost, Holy, IceBeam, Merchant, Poison, PowerBurst, PowerDrop, Quake, RelicLegendary, RotEnd, Shrine, Vortex, Ward, WarnFall, WarnSummon |
| 37 hits/punches | qubodup | opengameart.org/content/37-hitspunches | CC0 | Crit |
| 50 RPG sound effects | Kenney | opengameart.org/content/50-rpg-sound-effects | CC0 | Buy, Coins, Equip, Land, RunawayGone, RunawayWake, TrapSet |
| 51 UI sound effects (buttons, switches and clicks) | Kenney | opengameart.org/content/51-ui-sound-effects-buttons-switches-and-clicks | CC0 | Click, Hover, Tick |
| 75 CC0 breaking / falling / hit sfx | rubberduck | opengameart.org/content/75-cc0-breaking-falling-hit-sfx | CC0 | Bone |
| 80 CC0 creature SFX | rubberduck | opengameart.org/content/80-cc0-creature-sfx | CC0 | Bark, Hatch, Purr |
| 80 CC0 creture SFX #2 | rubberduck | opengameart.org/content/80-cc0-creture-sfx-2 | CC0 | RunawayWake |
| 80 CC0 RPG SFX | rubberduck | opengameart.org/content/80-cc0-rpg-sfx | CC0 | Gold |
| 85 Short music jingles | Kenney | opengameart.org/content/85-short-music-jingles | CC0 | Lucky, RelicCommon, RelicLegendary, RelicRare, Unlucky |
| Battle Sound Effects | Ogrebane | opengameart.org/content/battle-sound-effects | CC0 | Axe |
| Bird,cricket,frog and mosquito sounds | Aj_ | opengameart.org/content/birdcricketfrog-and-mosquito-sounds | CC0 | Croak, CrowdSwamp, LoopWind_2 |
| Boss Battle Theme | CleytonKauffman | opengameart.org/content/boss-battle-theme | CC0 | MusicBoss_1Graveyard |
| Dark Forest Theme | cynicmusic | opengameart.org/content/dark-forest-theme | CC0 | MusicCalm_3Forest |
| Dungeon Ambience | yd | opengameart.org/content/dungeon-ambience | CC0 | MusicCalm_5Ashes |
| Fireplace Sound loop | PagDev | opengameart.org/content/fireplace-sound-loop | CC0 | LoopWind_5 |
| Forest bird sounds | pauliuw | opengameart.org/content/forest-bird-sounds | CC0 | LoopWind_3 |
| Ghosts & Heroes | Bobjt | opengameart.org/content/ghosts-heroes | CC0 | MusicBoss_2Swamp |
| Heavy Boss Battle 2 | MintoDog | opengameart.org/content/heavy-boss-battle-2 | CC0 | MusicBoss_5Ashes |
| Icy Heights | Écrivain | opengameart.org/content/icy-heights | CC0 | MusicCalm_4Peak |
| JRPG Pack 3 Evil | SubspaceAudio | opengameart.org/content/jrpg-pack-3-evil | CC0 | MusicCalm_1Graveyard, MusicCalm_2Swamp |
| JRPG Pack 5 Action | SubspaceAudio | opengameart.org/content/jrpg-pack-5-action | CC0 | MusicBoss_4Peak |
| Monster Sound Effects Pack | Ogrebane | opengameart.org/content/monster-sound-effects-pack | CC0 | BossRoar, CrowdAshes, WarnCharge |
| Sci-Fi Sounds | Kenney | opengameart.org/content/sci-fi-sounds | CC0 | BossSlam, PowerBurst, Ward |
| Swordfight | Kistol | opengameart.org/content/swordfight | CC0 | MusicBoss_3Forest |
| wind1 | Luke.RUSTLTD | opengameart.org/content/wind1 | CC0 | LoopWind_1, LoopWind_4, LoopWind_5 |
