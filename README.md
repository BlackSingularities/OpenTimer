<!-- header:start -->
<h1 align="center">OpenTimer</h1>

<p align="center">
  <a href="https://redzikowski.com/portfolio/opentimer"><img src="docs/readme/icon.png" alt="OpenTimer" width="128" height="128"></a>
</p>

<p align="center">
  <strong>Zegar, budzik, stoper, minutnik, pomodoro i interwały w jednej aplikacji – dopracowane w każdym szczególe.</strong><br>
  <em>Clock, alarm, stopwatch, timer, pomodoro and intervals in one app – polished down to the last detail.</em>
</p>

<p align="center">
  <a href="https://redzikowski.com/portfolio/opentimer"><img alt="download" src="https://img.shields.io/github/v/release/BlackSingularities/OpenTimer?label=download&color=fe7d37&filter=v*"></a>
  <a href="https://buycoffee.to/adamredzikowski"><img alt="support buycoffee.to" src="https://img.shields.io/badge/support-buycoffee.to-ff5f5f"></a>
  <a href="https://paypal.me/AdamRedzikowski"><img alt="support PayPal" src="https://img.shields.io/badge/support-PayPal-0070ba"></a>
  <img alt="Android 10+" src="https://img.shields.io/badge/Android-10%2B-34A853">
  <img alt="Wear OS" src="https://img.shields.io/badge/Wear%20OS-3%2B-4285F4">
</p>

<p align="center">
  <img src="docs/readme/screenshot-1.webp" alt="OpenTimer – Zegar (Android)" width="260">
  <img src="docs/readme/screenshot-2.webp" alt="OpenTimer – Budzik (Android)" width="260">
  <img src="docs/readme/screenshot-3.webp" alt="OpenTimer – Stoper (Android)" width="260">
</p>
<!-- header:end -->

Zegar, budzik, stoper, minutnik i narzędzia czasu w jednej aplikacji na Androida. Czarny interfejs
AMOLED, bez reklam, bez śledzenia i bez konta – wszystko działa w telefonie.

| Zakładka | Co potrafi |
|---|---|
| Zegar | zegar cyfrowy i analogowy z płynną sekundą, data, najbliższy budzik, zegary świata z różnicą czasu i dniem na miejscu |
| Budzik | powtarzanie po dniach tygodnia, własny dzwonek lub plik audio, narastanie głośności, wibracja, drzemka z limitem, pominięcie najbliższego dzwonienia, zapowiedź przed budzikiem, zadanie przed wyłączeniem (działania albo przepisanie kodu) |
| Stoper | okrążenia z czasem odcinka i czasem łącznym, wyróżnienie najszybszego i najwolniejszego, setne sekundy, kopiowanie wyników |
| Minutnik | dowolna liczba minutników naraz, klawiatura czasu („130” to 1 min 30 s), nazwy, zapisane szybkie czasy, „+1 min”, pełny ekran po czasie |
| Więcej | pomodoro z historią sesji, trening interwałowy (Tabata, HIIT, własne plany) z zapowiedziami i piknięciami, metronom z wystukiwaniem tempa, odliczanie do wydarzeń, kalkulator czasu i dat, zegar nocny, szybka drzemka |

Dodatkowo: widżet z godziną, datą i najbliższym budzikiem, skróty aplikacji, obsługa poleceń
systemowych (ustaw budzik, ustaw minutnik, pokaż budziki), polski i angielski, format 12/24 h,
tryb nocny chroniący ekran OLED.

Budziki i minutniki opierają się na dokładnych alarmach systemu i pamięci chronionej urządzeniem,
więc dzwonią także po restarcie telefonu, przed jego odblokowaniem i przy zamkniętej aplikacji.

## Instalacja

Pobierz najnowszy plik `OpenTimer-x.y.z.apk` ze strony aplikacji na
[redzikowski.com](https://redzikowski.com) (Android 10 lub nowszy). Kolejne wersje aplikacja
sprawdza, pobiera i instaluje sama.

## Budowanie

```bash
gradle :app:assembleDebug
gradle testDebugUnitTest
```

Wydanie powstaje wyłącznie po wypchnięciu tagu wersji `vX.Y.Z`: GitHub Actions uruchamia testy,
buduje podpisany APK i publikuje wydanie z opisem z pliku `CHANGELOG.md`.

## Licencja

MIT

---

**Pomysł i wykonanie: Adam Rędzikowski · [redzikowski.com](https://redzikowski.com)**

<a href="https://buycoffee.to/adamredzikowski" target="_blank"><img src="https://buycoffee.to/static/img/share/share-button-dark--pl.png" style="width: 351px; height: 92px" width="351" height="92" alt="Postaw kawę dla adamredzikowski na buycoffee.to"></a>
<a href="https://paypal.me/AdamRedzikowski" target="_blank"><img src="https://img.shields.io/badge/PayPal-Wesprzyj%20przez%20PayPal-0070ba?style=for-the-badge&logo=paypal&logoColor=white" height="46" alt="Wesprzyj przez PayPal"></a>

## Plakaty

<!-- posters:start -->
<p align="center">
  <img src="docs/posters/android.png" alt="OpenTimer – Android" width="460">
</p>

<p align="center"><a href="https://redzikowski.com/portfolio/opentimer">redzikowski.com/portfolio/opentimer</a></p>
<!-- posters:end -->
