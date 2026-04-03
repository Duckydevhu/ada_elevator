Ada Lift Szimulátor 🛗
Ez a projekt egy interaktív, terminálos lift szimulátor, amely az Ada programozási nyelv egyik legnagyobb erősségét, a párhuzamosságot (Tasking) és a szálbiztos adatkezelést (Protected Objects) mutatja be.

A programban a felhasználó a billentyűzeten keresztül hívhatja a liftet a különböző emeletekre, miközben a felvonó egy teljesen külön szálon (task) fizikailag "utazik" a szintek között. Mindezt egy folyamatosan frissülő, élő ASCII grafikus felület jeleníti meg.

Főbb funkciók
Valós idejű interakció: A gombnyomások (0-9) azonnal regisztrálásra kerülnek az Enter lenyomása nélkül.

Várólista (FIFO): Ha a lift épp mozgásban van, a további hívások egy memóriába kerülnek, és a rendszer érkezési sorrendben teljesíti őket.

Élő ASCII megjelenítés: A terminál "animálva" frissül, mutatva a lift aktuális pozícióját az aknában és a várakozó hívásokat.

Szálbiztonság: Az Ada protected objektuma garantálja, hogy a felhasználói bevitel (főprogram) és a lift mozgása (task) sosem akad össze, a hívások nem vesznek el.

Követelmények
A projekt fordításához és futtatásához az Ada szabványos eszközkészlete szükséges:

Alire (Ada LIbrary REpository) csomagkezelő

GNAT fordító (az Alire automatikusan kezeli)

Telepítés és Futtatás
Nyiss egy terminált (vagy a Visual Studio beépített terminálját) a projekt mappájában.

Add ki az alábbi parancsot a fordításhoz és a szimuláció elindításához:

alr run

Irányítás
0-9: Hívás elküldése az adott emeletre (a földszinttől a 9. emeletig). Egymás után gyorsan több számot is lenyomhatsz a várólista (Queue) működésének teszteléséhez.

Q vagy q: Szimuláció leállítása és kilépés.

Technikai háttér (Hogyan működik a kód?)
A program három fő logikai egységre bomlik, amelyek párhuzamosan, de szinkronizálva működnek:

Lift_System (Protected Object): A rendszer "páncélszekrénye" és agya egyben. Ez tárolja a várólistát. A protected kulcsszó biztosítja a kölcsönös kizárást (mutex). Ide futnak be a hívások a felhasználótól, és a lift is innen kéri le a következő célállomást egy blokkoló entry (Wait_For_Target) segítségével. Az entry előnye, hogy a lift szálat altatja, amíg nincs új hívás, így nem fogyaszt CPU-t feleslegesen.

Lift (Task): Egy önálló folyamat, ami a háttérben fut. Miután megkapja a célállomást a vezérlőtől, delay utasításokkal szimulálja a fizikai utazást, és ciklusonként meghívja a képernyőfrissítést.

Főprogram (Kezelő): A Get_Immediate függvény segítségével folyamatosan figyeli a billentyűzetet. Ha érvényes gombnyomást észlel, a karaktert számmá konvertálja, és továbbítja a védett objektumnak, majd várja a következő utasítást.
