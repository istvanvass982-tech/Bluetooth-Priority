# Bluetooth Priority – telepítés és dB-erősítés

**Windows x64 · Bluetooth Priority 1.1.16-tól**

A legegyszerűbb út: **Bluetooth Priority → Equalizer APO beállítása a kiválasztott kimenetre → halk próba → dB-szabályozás az alkalmazásban.** Az APO-t egyszer kell bekötni minden használni kívánt hangkimenethez. Nem minden illesztőprogram támogatja ugyanúgy.

## Mire van szükség?

| Amit használni szeretnél | Szükséges hozzá |
|---|---|
| Eszközök sorrendje, automatikus váltás, Windows-hangerő | Bluetooth Priority és működő Windows-hangeszköz. |
| Külön lejátszási dB-erősítés | Bluetooth Priority **1.1.16 vagy újabb**, valamint Equalizer APO vagy APO-XT, a kívánt kimenethez bekötve. |
| Magyar felület | Beállítások / Settings → Nyelv / Language → Magyar. |

A kiadási Windows x64 csomag tartalmazza a szükséges .NET-futtatókörnyezetet. **Peace, külön EQ-felület vagy fejlesztői SDK nem szükséges.** Az APO külön telepítendő összetevő; a Bluetooth Priority nem telepíti és nem köti be automatikusan.

## 1. Indítsd el az alkalmazást

1. A teljes kiadási ZIP-et csomagold ki egy írható helyre. Indítsd el a **BluetoothPriority.exe** fájlt. A hordozható kiadás az EXE melletti `Data` mappába ment.
2. Ha már telepített példányt frissítesz, a hozzá tartozó telepítőt vagy frissítőt használd. **A hordozható EXE-t ne másold a telepített példány helyére:** más beállításmappát használ.
3. A tálcaikonra kattintva nyisd meg a panelt. A **Névjegy / About** pontban ellenőrizd a verziót.
4. Csatlakoztasd a fejhallgatót vagy hangszórót. Válaszd ki a panelen; ugyanaz az eszköz legyen kiválasztva a Windows hangbeállításaiban is.

A Windows x64 ZIP a [legfrissebb GitHub-kiadásból](https://github.com/istvanvass982-tech/Bluetooth-Priority/releases/latest) tölthető le.

## 2. Ha még nincs APO a gépen

Válassz **egyet** az alábbiak közül. Ha valamelyik már működik a gépeden, tartsd meg, és folytasd a következő résszel.

- **Equalizer APO:** [hivatalos letöltés](https://sourceforge.net/projects/equalizerapo/files/) és [telepítési útmutató](https://sourceforge.net/p/equalizerapo/wiki/Documentation/). A Windows x64-hez megfelelő telepítőt használd.
- **Equalizer APO-XT:** [hivatalos kiadások](https://github.com/ripDZL/EqualizerAPO-XT/releases/latest). Új telepítéshez az **EqualizerAPO-XT-Setup.exe** az egyszerű választás: automatikusan választ géphez illő változatot. Az adott kiadás utasításait kövesd; a telepítési helyet nem kell kézzel kitalálnod.

A telepítés és az eszközbekötés kérhet Windows-rendszergazdai jóváhagyást. A Bluetooth Priority mindennapos használatához maradj a normál felhasználói indításnál.

## 3. Kösd az APO-t a tényleges hangkimenethez

1. Halkítsd le a Windows kimenetét **3–5%-ra**, és állítsd le a hangos lejátszást.
2. Nyisd meg az APO **Configurator / Device Selector** eszközválasztóját.
3. A **lejátszási eszközök / Playback devices** között jelöld ki azt a kimenetet, amelyen hallgatni szeretnéd a hangot. Például a fejhallgató **sztereó** kimenetét. A mikrofont ehhez nem kell kijelölni.
4. Hagyd meg a telepítő normál beállításait. Ha külön feldolgozási szakaszok látszanak, a Bluetooth Prioritynak **post-mix** feldolgozás is kell; a kizárólag pre-mix bekötés nem elég.
5. Mentsd a választást. Ha a telepítő hangszolgáltatás-újraindítást vagy Windows-újraindítást kér, végezd el. Az XT élő eszköztesztjének is sikerülnie kell.
6. Windows → Hang → a kiválasztott eszköz: a **Hangjavítások / Audio enhancements** ne legyenek **Kikapcsolva / Off**. Válaszd az eszköz alapértelmezett effektusait, ha ezt a Windows felkínálja.

Ezután térj vissza a Bluetooth Priorityhoz. Az eszköz mellett **0 dB** értéknek és használható dB-gomboknak kell megjelennie. Az érték megjelenése a konfiguráció elérhetőségét jelzi; a működést a következő hangpróba ellenőrzi.

## 4. Ellenőrizd az alapprofilt

Az APO friss telepítése hozhat magával példa-EQ-t vagy előerősítést. Meglévő telepítésen pedig már lehet saját hangszínszabályzásod.

- **Teljesen új, még nem használt APO-nál** a Configuration Editorban készíts semleges kiindulást: ne maradjon aktív példa-EQ vagy más előerősítés. A konfiguráció mentése előtt készíts másolatot. Egy csak megjegyzést tartalmazó főprofil, például `# Bluetooth Priority – semleges alap`, nem ad hozzá hangfeldolgozást.
- **Meglévő profilnál** őrizd meg a saját szűrőidet és a mikrofon beállításait. Ne írd felül a teljes `config.txt` fájlt egy internetről másolt mintával. Ha több eszköz osztozik egy globális erősítésen, a kiválasztott kimenet semlegesítését eszközspecifikusan kell megoldani.

A Bluetooth Priority **0 dB-je nulla hozzáadott erősítést jelent**. Más program vagy APO-profil erősítése ettől még érvényesülhet; az előerősítések összeadódhatnak. A két szabályzó nem helyettesíti egymást.

## 5. Próbáld ki, majd állítsd be

1. Maradjon alacsony a Windows-hangerő. Indíts halk, egyenletes lejátszást.
2. Kattints a kívánt eszköz **dB** értékére a prioritási vagy a Kimenetek nézetben.
3. **0 dB → +1 dB → 0 dB** lépéssel ellenőrizd a változást. Az alsó sávban a Windows hangerejének százalékos értéke maradjon változatlan.
4. Ha működik, kis lépésekben állítsd be a szükséges erősítést. Recsegés vagy torzítás esetén csökkentsd.

| Gomb / érték | Működés |
|---|---|
| **− / +** | 1 dB-es lépések, −12 és +12 dB között. |
| **0 dB** | A hozzáadott erősítés visszaállítása 0 dB-re. |
| **Visszavonás / Undo** | Az utolsó módosítás visszavonása, ha közben más nem változtatta meg az értéket. |
| Alsó **0–100%** csúszka | A Windows hangereje; a százalék a csúszkától jobbra látható. A dB-erősítés ettől független. |

![Példa a külön Windows-hangerőre és eszközönkénti dB-editorra](images/playback-gain.png)

*Szemléltető tesztadat: az alsó sávban 38% Windows-hangerő, az eszköznél +3 dB. A kép nem egy konkrét felhasználó gépének beállítása.*

Az érték eszközönként megmarad az APO-profilban. Másik eszközre váltva annak saját értéke érvényesül. Egy **új kimenethez külön APO-bekötés kell**; az egyik fejhallgató beállítása nem kapcsolja be automatikusan a másikat.

## Ha nem működik

| Amit látsz vagy hallasz | Következő lépés |
|---|---|
| Nincs lejátszási dB-gomb | A tálcaikon menüjében nyisd meg a **Névjegy → Lejátszási erősítés és beállítása** pontot. Ellenőrizd a kimenet APO-bekötését, a hangjavításokat és az APO-profil írási jogát. |
| Az érték változik, a hang nem | Ellenőrizd a lejátszó kimenetét. Próbáld a normál megosztott Windows-hangot; az exkluzív/RAW/egyes ASIO útvonalak megkerülhetik a szokásos effektust. Indítsd újra a lejátszót, szükség esetén a Windowst. |
| Az APO eszköztesztje hibázik | Ne állíts be nagy erősítést. Állítsd vissza a saját bekötést, majd az adott APO hivatalos hibaelhárítását kövesd. |
| A profil nem írható | Ellenőrizd a telepítés és a konfigurációmappa írási jogosultságát. Ne a Bluetooth Priority állandó rendszergazdai futtatásával kerüld meg a hibát. |
| Recsegés, torzítás | Kisebb dB-t használj; a pozitív digitális erősítés túlvezérelheti a jelet. |
| Frissítés vagy újrapárosítás után eltűnt a támogatás | Az illesztőprogram vagy az eszközazonosító változhatott. Az APO eszközválasztójában ellenőrizd újra a kimenetet. |

## Visszaállítás és mentés

A **0 dB** gomb kikapcsolja a Bluetooth Priority hozzáadott erősítését az adott kimeneten. Az APO teljes leválasztásához a saját eszközválasztójában vedd ki a pipát **csak az érintett kimenetnél**, majd kövesd az újraindítási kérést.

A Bluetooth Priority első profilírása mellett `config.txt.bluetooth-priority-before-gain.bak` mentés készül. Régi mentéssel csak akkor állíts vissza teljes profilt, ha azóta más program nem módosította azt. Az APO-profil külön a gépen marad: a hordozható alkalmazás `Data` mappájának átmásolása önmagában nem viszi át az APO telepítését vagy bekötését másik gépre.

## Hivatalos háttér és ellenőrzés

- [Equalizer APO telepítés és hibaelhárítás](https://sourceforge.net/p/equalizerapo/wiki/Documentation/)
- [APO-XT telepítés, eszközválasztó és profilhelyek](https://github.com/ripDZL/EqualizerAPO-XT/blob/main/Wiki/github-wiki/Documentation.md)
- [APO-XT aktuális kiadás és telepítőválasztás](https://github.com/ripDZL/EqualizerAPO-XT/releases/latest)
- [APO-XT konfigurációs parancsok](https://github.com/ripDZL/EqualizerAPO-XT/blob/main/Wiki/github-wiki/Configuration-reference.md)

Az alkalmazásra vonatkozó lépéseket a Bluetooth Priority **1.1.22**-es verziójához ellenőriztük. A külső telepítők útvonala és megnevezése változhat.
