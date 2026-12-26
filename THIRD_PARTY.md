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
Tüm ses efektleri, ortam sesleri ve müzik bu projede `Tools/Audio/make_sounds.py` ile sentezlenir (numpy, örnek kayıt kullanılmaz). Dışarıdan ses dosyası yoktur, bu yüzden ayrı lisans gerekmez.
