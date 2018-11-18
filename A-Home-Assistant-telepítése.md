# Ajánlott hardver
* A legjobb teljesítményhez a legújabb Raspberry Pi 3 Model B+ ajánlott a megfelelő tápegységgel.
* Micro SD kártya: Class 10-es és minimum 32Gb ajánlott.

# Mire lesz szükség a telepítéshez?
* Töltsd le és telepítsd az [Etcher](https://etcher.io/)-t
* Töltsd le a megfelelő image-t [innen](https://www.home-assistant.io/hassio/installation/) (A 32 bites ajánlott)

# A telepítés menete:
1. Tedd az SD kártyát a kártyaolvasóba.
2. Nyisd meg az [Etcher](https://etcher.io/)-t
    1. Válaszd ki a letöltött image-t
    2. Válaszd ki az SD kártyát
    3. Kattints a Flash gombra.

<img src="https://lh3.googleusercontent.com/1IUWWOjvfnKWmnP0cPLNcx6T1K2x5350QfgZaFD_JcS6-IFbSLVIZOWXK0aimpBBkk2yxXqTG92i1jg-c25e=w1300-h666-rw" width="55%" alt="Az Etcher használata">

3. Távolísd el az SD kártyát és tedd be a Raspberrybe.
4. Csatlakoztasd az internet kábelt a Raspberryhez 
5. Csatlakoztasd a tápegységet a Raspberryhez. (A zöld led villogni kezd)
6. Várj pár percet, majd nyisd meg a számítógép böngészőjébe írd be: http://hassio.local:8123
7. Várj kb 20 percet amíg telepít (Közben célszerű fix IP címet beállítani a Raspberrynek a routerben.)

***

## Hibakezelés
Ha valami nem sikerült, és újra szeretnéd írni az SD kártyát, előtte formáznod kell. A Windowsos beépített formázás nem jó, használd az [SD formatter](https://www.sdcard.org/downloads/formatter_4/eula_windows/index.html) programot, vagy egy Androidos telefont.