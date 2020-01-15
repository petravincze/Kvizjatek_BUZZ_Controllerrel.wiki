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
* Raspberry Pi csatlakoztatása a számítógépünkhöz
* Micro sd kártya előkészítése    

**Probléma:**

Kezdetben egy 4 GB-os memóriakártyára próbáltuk telepíteni a Raspian programot...

### _December 3.:_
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

### December 12.:
* a játék elkészítése (még mindig laptopra)    

A fejlesztés egyik legfontosabb része annak a ciklusnak az elkészítése, mely véletlen sorrendben írja ki a megfelelő listából a kérdéseket.


