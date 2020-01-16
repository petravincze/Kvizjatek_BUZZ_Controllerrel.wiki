# Fejlesztési napló: 

### _Október 31.:_
* témaválasztás    

Kiválasztottuk projektünk témáját, utánanéztünk milyen eszközökre van szükségünk a projekt megvalósításához, illetve elkezdtük beszerezni a szükséges alkatrészeket.
### _November 6.:_

* távirányítók elkészítése    

Összesen 3 db távirányító készült, mindegyiken 4-4 gomb van. A gombok forrasztásához segítséget kértünk, hiszen nekünk nem álltak rendelkezésre a megfelelő eszközök.

![](https://github.com/petravincze/Kvizjatek_BUZZ_Controllerrel/blob/master/Kepek/Tav1.png) 
![](https://github.com/petravincze/Kvizjatek_BUZZ_Controllerrel/blob/master/Kepek/Tav2.png) (kék: 1.gomb; sárga: 2.gomb; piros: 3.gomb; fehér: 4.gomb; ezüst: földelés)

### _November 19.:_
* távirányítók és a Raspberry Pi összekapcsolása    

Az összekapcsoláshoz szükséges kábel megérkezése miatt várnunk kellett. A kábel típusa: Anya-Anya jumper kábel.

A következő rajz alapján kapcsoltuk össze a pineket:

![](https://github.com/petravincze/Kvizjatek_BUZZ_Controllerrel/blob/master/Kepek/kapcsolas2.png)

### _November 26.:_

* kvíz kérdéseket és válaszokat tartalmazó fájlok összeállítása
* program tervezése    

Egy-egy fájlban összesen 20 kérdés szerepel, mindegyikhez 4 válaszlehetőség tartozik. Végül a program megvalósításakor nem ezeket a fájlokat olvastuk be, hanem listát készítettünk belőlük, és ezeket használtuk a későbbiekben. Minden lista 20 db QA tömbből épül fel, melynek első eleme a kérdés, második eleme a helyes válasz, harmadik eleme pedig egy új tömb a helytelen válaszokkal. A program képes véletlenszerű sorrendben választani a QA-k közül majd a válaszokat is tetszőleges sorrendben íratja ki, hogy nehezebb legyen a játék. 

Példa egy listára:

`Lista2 = [QA("Hany karika van egy kviddicspalyan?", "6", ["12", "2", "8"]),
QA("Mennyibe kerult Harry palcaja?", "7 galleon", ["90 knut", "5 galleon", "15 galleon"]),
QA("Ki tanitotta meg Harryt varazslosakkozni?", "Ron", ["Dumbledore", "McGalagony", "Hermione"]),
QA("Ki a legidosebb Weasley-fiu?", "Bill", ["Charlie", "Percy", "Ron"]),
QA("Melyik horcruxot pusztitottak el eloszor?", "A naplot", ["A medalt", "A gyurut", "A diademot"]),
QA("Mi Luna Lovegood patronusa?", "Macska", ["Nyul", "Vidra", "Pillango"]),
QA("Hany eves volt Nicholas Flamel, mikor meg kellett semmisitenie a Bolcsek Kovet?", "665", ["498", "521", "599"])],`

Ezután elkészítettük a program számítógépen, billentyűzettel használható változatát. Ekkor a következőket tudta a játék:
* Lehetővé tette, hogy 1, 2, vagy 3 játékos játszhasson    
`JatekosDb = input()
JatekosDb = int(JatekosDb)`
* Ki tudta írni a témaköröket és témákat, amikből a felhasználók választhatnak    
`print("Válasszatok egy témakört, a megfelelő szám beírásával!")
print("1. Filmek, sorozatok")
print("2. Sport")
print("A választott témakör sorszáma:")
Temakor = input()
print("")`
* és tudta kezelni a válaszukat    
`Temakor = int(Temakor)
if Temakor == 1:
  print("Most válasszatok egy témát ezen a témakörön belül, a megfelelő szám beírásával!")
  print("1. Trónok Harca")
  print("2. Harry Potter")
  print("A választott téma sorszáma:")
  Tema = input()
  Tema = int(Tema)
  print("")
  if Tema == 1:
    qaList = Lista1
    print("1/1")
    print("")
  elif Tema == 2:
    qaList = Lista2
    print("1/2")
    print("")`    

### _December 3.:_

* a játék elkészítése (még mindig laptopra)    

A fejlesztés egyik legfontosabb része annak a ciklusnak az elkészítése, mely véletlen sorrendben írja ki a megfelelő listából a kérdéseket. Először kiírja a random módon kiválasztott kérdést, majd létrehoz egy változót benne a helyes és a helytelen válaszokkal, és ezeket is összekeverve írja ki.

` possible = qaItem.otherAnsw + [qaItem.corrAnsw]
  random.shuffle(possible)`

### December 17.:

* a játék elkészítése távirányítókkal    

A legfontosabb feladat a pinek elérése volt. Ezt a következő kóddal valósítottuk meg:

`from gpiozero import Button
button11 = Button(23)
button12 = Button(16)
button13 = Button(15)
button14 = Button(14)
button21 = Button(22)
button22 = Button(10)
button23 = Button(9)
button24 = Button(11)
button31 = Button(6)
button32 = Button(13)
button33 = Button(19)
button34 = Button(26)`    

Megkönnyítette a feladatunkat, hogy a gombokkal többnyire ugyanazokat a műveleteket kellett végrehajtani és ugyanazokat az értékeket kellett vizsgálni. Így elég volt egyszer megírni a kódsort, később azok módosításával dolgozhattunk tovább.

`wait_for_press()
if button11.when_pressed:
  JatekosDb = 1
elif button12.when_pressed:
  JatekosDb = 2
elif button13.when_pressed:
  JatekosDb = 3
else:
  JatekosDb = 4

#pause()`

### Január 10.:

* Raspberry Pi csatlakoztatása a számítógépünkhöz
* Micro SD kártya előkészítése    

Ahhoz, hogy működjön a Raspberry, telepítettünk egy Rasbian operációs rendszert az SD kártyára, ekkor azonban a Windows-os gép nem ismerte fel a kártyát, ahogy arra már készültünk is. Korábban több megoldást is találtunk erre a problémára.

Először azt próbáltuk meg, hogy a Raspberry Pi-t micro USB kábellel csatlakoztatjuk a laptophoz. A csatlakoztatás során használt videókban szereplő lépéseket azonban hiába követtük pontosan, mégsem sikerült elérnünk, hogy a gép ne soros portként hanem hálózatként érzékelje az eszközünket. Így egy másik megoldáshoz folyamodtunk.

Egy EXT2FSD driver segítségével próbáltuk elérhetővé tenni az SD kártyát. De ez sem ment olyan könnyen, hiába telepítettük újra az operációs rendszert és a programot is, nem történt előrelépés. Míg végül észrevettük, hogy a forrásként használt videóban a driver egy korábbi változatát használják, így utolsó mentsvárként kipróbáltuk azt is, és működött. 

Ez a folyamat a vizsgákra való készülés miatt lassan haladt és miután készen lettünk vele, egy új problémával szembesültünk. Hiába írtuk meg már korábban a kódot úgy, hogy működjön a távirányítókkal, mivel nem tudtuk átrakni a Raspberry-re, ezért tesztelni sem tudtuk, a kollégiumban pedig nem is volt hozzá megfelelő infrastruktúránk.

Így végül arra az elhatározásra jutottunk, hogy a számítógépen működő és tesztelhető kód átdolgozását mutatjuk be.




