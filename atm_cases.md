# ATM pénzfelvétel funkció tesztesetek

## Bankkártyával
*Lehetséges opciók*
* Visa
* Mastercard
* Maestro
![Image Description](/images/premium-bankkartya.webp)

# Első Teszteset
**Sikeres pénzfelvétel elegendő kártyaegyenleggel**

*Előfeltétel*

* Érvényes legyen a bankkártya
* A számla egyenlege több mint 50 000 FT


*Lépések*

1. Helyezze a kártyát az ATM-be
2. PIN kód megadása
3. "Készpénzfelvétel" opció kiválasztása
4. Kedvező mennyiség kiválasztása
5. Tranzakció megerősítése

**Elvárt eredmény**

- ATM kiadja a kiválasztott összeget
- Opciót ad az ATM a felhasználónak arra, hogy nyomtasson-e nyugtát vagy sem.

![Image Description](/images/istockphoto.jpg)

# Második Teszteset
**Sikertelen pénzfelvétel nem elegendő kártyegyenleggel**

*Előfeltétel*

- Egyenleg kevesebb mint 50 000 FT

*Lépések*

1. Helyezze a kártyát az ATM-be
2. PIN kód megadása
3. "Készpénzfelvétel" opció kiválasztása
4. Kedvező mennyiség kiválasztása
5. Tranzakció megerősítése

**Elvárt eredmény**

- Hibaüzenet: "Nincs elég egyenleg a kártyáján"
- Nem történik meg a pénzkiadás

![Image Description](/images/pngtree-failed.png)

# Harmadik Teszteset
**Hibás PIN megadása**

*Előfeltétel*

- Legyen érvényes bankkártya, a felhasználónál

*Lépések*

1. Helyezze a kártyát az ATM-be
2. Helytelen PIN kód megadása

**Elvárt eredmény**

- A gép megpróbálja felvenni a kapcsolatot a felhasználó banki szolgáltatójával, ami nem sikerül a hibás PIN kód miatt
- Hibaüzenet: "Helytelen PIN kód"
- 2-3 próbálkozása lehet a helyes PIN megadásához
- Mind a három esetnél hibás, az ATM megkéri a felhasználót, hogy húzza ki a kártyáját illetve azt a kártyát letiltja.

![Image Description](/images/repeatpin.png)


# Negyedik Teszteset
**Napi limit túllépése**

*Előfeltétel*

- Érvényes bankkártya, amin be van állítva napi limit. Minimum 60 000 FT

*Lépések*
1. Kártya behelyezése  
2. PIN kód megadása  
3. „Pénzfelvétel” opció kiválasztása  
4. Bármilyen összeg megadása 

**Elvárt eredmény:** 

- Hibaüzenet: „Napi limit túllépve”  
- Nem történik pénzkiadás 

# Ötödik Teszteset
**Hibás ATM, lassú ATM**

*Előfeltétel*

* Érvényes bankkártya

*Lépések*
1. Kártya behelyezése  
2. PIN kód megadása  
3. „Pénzfelvétel” opció kiválasztása  
4. Bármilyen összeg megadása 

**Elvárt eredmény:**

- Hibaüzenet: "Az ATM hibás, kérem húzza ki a kártyáját"

![Image Description](/images/ncr-atm.webp)