# Garaż Kuby Kinect Head Tracker

**Head tracking do ETS2 / ATS (i innych gier z TrackIR/freetrack) z Kinecta v2 od Xboxa One.**
Działa w **totalnej ciemności** i **bez żadnych znaczników** na głowie. Darmowy.

![Test z prowadzeniem](zrzuty/4_test_prowadzony.png)

> 🇬🇧 English summary at the bottom.

## Czym to się różni od gotowych wtyczek?

Gotowe rozwiązania z Kinectem śledzą **twarz z obrazu** (Microsoft Face SDK): 15 odczytów na sekundę, mocny szum, gubią się przy spojrzeniu w dół i potrzebują widzieć całą sylwetkę.

KinectHead korzysta **tylko z kamery głębi** (time of flight, 512×424, 30 kl/s). Kinect sam świeci sobie podczerwienią, więc światło w pokoju nie jest potrzebne.

1. **Skan:** raz budujesz model 3D swojej głowy (ok. 1 minuty, wodzisz nosem za kropką).
2. **Śledzenie:** w każdej klatce chmura punktów głowy jest dopasowywana do modelu (ICP, punkt do płaszczyzny). Z dopasowania wychodzi obrót głowy.
3. **Wygładzanie:** filtr One Euro: spokojnie w bezruchu, bez opóźnienia przy szybkim ruchu.
4. **Wyjście:** kąty lecą po UDP do **opentracka**, a opentrack podaje je grze jako freetrack/TrackIR.

Wyniki z testów: 30 odczytów/s, drganie w bezruchu ok. 0,2°, po zasłonięciu twarzy albo wstaniu z fotela łapie głowę z powrotem w ok. 1 s.

## Czego potrzebujesz

- Windows 10/11, 64-bit
- **Kinect v2** (Xbox One) + **adapter Kinect do PC**, port **USB 3.0** (najlepiej kontroler Intel)
- **[Kinect for Windows Runtime 2.0](https://www.microsoft.com/en-us/download/details.aspx?id=44559)** (darmowy, od Microsoftu)
- **[opentrack](https://github.com/opentrack/opentrack/releases)** (darmowy)

## Instalacja

1. Podłącz Kinecta i zainstaluj **Kinect for Windows Runtime 2.0**.
2. **Pobierz `KinectHead.zip`** z [Releases](../../releases/latest) i rozpakuj gdziekolwiek (np. Dokumenty).
3. Ustaw **opentrack**:
   - **Input:** UDP over network (port 4242)
   - **Output:** freetrack 2.0 Enhanced
   - **Filter:** brak (apka sama wygładza)
   - **Options › Shortcuts › Center:** Scroll Lock
4. Usiądź tak jak w grze i uruchom **`KALIBRACJA - skan i test.bat`**.
5. Wciśnij **S**: skan głowy. Patrz nosem w kropkę i prowadź za nią nos, potem mocno w lewo i w prawo. Model liczy się ok. 15 s i sam się zapisuje.
6. Wciśnij **G**: test z prowadzeniem (ok. 50 s). Kursor ma chodzić za nosem.
7. **Esc** chowa okno do ikonki przy zegarku (śledzenie działa dalej).

### Granie

Uruchamiaj **`START - gra.bat`** (silnik w tle + opentrack), w opentracku kliknij **Start**, w grze włącz obsługę TrackIR/head trackingu. **Scroll Lock** centruje widok.

| Ekran skanu | Okno testu |
|---|---|
| ![Skan](zrzuty/2_skan.png) | ![Test](zrzuty/3_test.png) |

## Klawisze (w oknie kalibracji)

| Klawisz | Działanie |
|---|---|
| S | nowy skan głowy |
| G | test z prowadzeniem |
| C / Scroll Lock | wycentruj |
| 1 / 2 / 3 | odwróć w grze lewo-prawo / góra-dół / przechył |
| X / Y | odwróć kierunek kursora w teście |
| Esc | schowaj do tła |

Zamknięcie: prawy klik na ikonce przy zegarku › **Zamknij KinectHead**.

## Coś nie działa?

| Problem | Rozwiązanie |
|---|---|
| Kinect co chwilę się rozłącza | Ustawienia dźwięku › mikrofon **Xbox NUI Sensor** › Właściwości › wyłącz **Ulepszenia audio** (to naprawdę pomaga). Podłącz do portu USB 3.0 z kontrolerem Intel. |
| Błąd o `Microsoft.Kinect` przy starcie | Nie ma Kinect Runtime 2.0: zainstaluj go (link wyżej). |
| Windows pokazuje niebieskie okno SmartScreen | Program nie ma płatnego podpisu cyfrowego: **Więcej informacji › Uruchom mimo to**. |
| Ośmiornica w opentracku stoi | Sprawdź, czy KinectHead działa (ikonka przy zegarku) i czy w opentracku jest Input **UDP over network** i kliknięty **Start**. |
| W grze kierunek jest odwrócony | W oknie kalibracji klawisz **1**, **2** albo **3**. Uwaga: ośmiornica w opentracku stoi przodem do ciebie, jak w lustrze, sprawdzaj w grze. |
| Kursor/obraz drga | Zrób nowy skan (S) w miejscu, w którym grasz. Kinect ustaw na wprost twarzy, 0,6 do 1,2 m od głowy. |
| Zmieniłem miejsce (np. rig) | Nowy skan (S) z nowego miejsca. |

Na razie śledzony jest **obrót** głowy (lewo/prawo, góra/dół, przechył). Wychylanie się do przodu i na boki jeszcze nie idzie do gry.

## Wesprzyj kanał ☕

Apka jest darmowa. Jak ci się przydała, postaw kawkę, dzięki temu powstają kolejne projekty:
**[tipply.pl/@garazkuby](https://tipply.pl/@garazkuby)**

Kanał: **Garaż Kuby** na YouTube i Twitchu. Zobacz też [Garaż Kuby Truck Panel](https://github.com/GarazKuby87/garazkuby-truck-panel) (panel ETS2/ATS na tablet/telefon).

---

## 🇬🇧 English

**Head tracking for ETS2/ATS (any TrackIR/freetrack game) using a Kinect v2 (Xbox One).** Works in complete darkness, no markers needed. Free.

It uses only the Kinect depth camera: a one-minute 3D scan of your head, then every frame (30 fps) the depth point cloud is aligned to the model (point-to-plane ICP), smoothed with a One Euro filter and sent over UDP to **opentrack** (Input: *UDP over network*, port 4242; Output: *freetrack 2.0 Enhanced*).

**Needs:** Windows 10/11 64-bit, Kinect v2 + PC adapter on USB 3.0, Kinect for Windows Runtime 2.0, opentrack.
**Use:** unzip, run `KALIBRACJA - skan i test.bat`, press **S** (scan), **G** (guided test), **Esc** (hide to tray). For playing run `START - gra.bat` and press Start in opentrack. Scroll Lock = center. Keys 1/2/3 invert yaw/pitch/roll. UI is in Polish for now.
**Kinect keeps disconnecting?** Disable *Audio enhancements* on the *Xbox NUI Sensor* microphone.

## Licencja / License

Freeware: darmowy do użytku osobistego. Szczegóły w [LICENSE](LICENSE).
