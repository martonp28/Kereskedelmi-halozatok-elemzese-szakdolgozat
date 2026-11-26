# Adatelőkészítés
Ebben a mappában található minden olyan nyers, hivatalos statisztikai forrásból származó adatfájl, amikből a dolgozatban elemzett adatbázisok épülnek fel.
- Az ENSZ Comtrade adatai:
  - TradeData_7_7_2026_17_7_1.csv: 2016-2025 közötti kereskedelmi adatai a HS 848620 és HS 848630 termékkategóriáknak az összes jelentett ország kereskedelmével. A 2025-ös év hiányos jelentései miatt az ehhez az évhez tartozó kereskedelmet kiszűröm és a 2015-ös adatokat hozzáadva a 2015-2024 éveken futtatom az elemzést.
  - TradeData_7_7_2026_19_41_13.csv: 2015 év kereskedelmi adatai a HS 848620 és HS 848630 termékkategóriáknak az összes jelentett ország kereskedelmével.
- CEPII adatai: dist_cepii.xls
- A Világbank adatai:
  - API_NY.GDP.PCAP.KD_DS2_en_csv_v2_3781.csv: Egy főre jutó GDP értéke a Világbank által nyilvántartott összes gazdaságnak 1960-tól. Csak az elemzéshez szükséges gazdaságok és évek adatait tartom meg.
  - API_SL.TLF.TOTL.IN_DS2_en_csv_v2_5505.csv: Munkaerő nagysága a Világbank által nyilvántartott összes gazdaságnak 1960-tól. Csak az elemzéshez szükséges gazdaságok és évek adatait tartom meg.
  - API_TX.VAL.TECH.CD_DS2_en_csv_v2_8155.csv: High-tech exportja a Világbank által nyilvántartott összes gazdaságnak 1960-tól. Csak az elemzéshez szükséges gazdaságok és évek adatait tartom meg.
- Hivatalos tajvani statisztikai források:
  - E018101010_052585609.csv: Egy főre jutó GPD 2015-2024
  - Labor_Force-Total_2026071702452.xlsx: Munkaerő nagysága 2015-2024
  - e8151_2138355462.csv: A high-tech export változó előállításához szükséges kereskedelmi adatok 2015-2024

Az adatok előkészítését a 1_adatok elokeszitese.ipynb Python kóddal lehet reprodukálni. A notebook tartalmazza az adattisztítást, az elemzett országkör kiválasztását, illetve a PPML-hez használt adatbázis és az ML-ERGM-ben alkalmazott szomszédsági mátrixok és adatbázisok előállítását.
