# AW_Sales-Sql-PowerBI
Projekat obuhvata analizu prodaje bicikala i ostale prateće opreme, za šta je korišćena javna baza podataka "AdventureWorksDW2017".
<img width="890" height="498" alt="Page1" src="https://github.com/user-attachments/assets/e83121fe-fc0a-49d9-97d3-1ae7c1a34cf4" />
<img width="889" height="501" alt="Page2" src="https://github.com/user-attachments/assets/52f7f79f-ed43-4fd7-8b0c-89d70679a05d" />
<img width="887" height="500" alt="Page3" src="https://github.com/user-attachments/assets/bd8d7fc7-56ca-4149-8df6-ee9e189a2f78" />

CILJ PROJEKTA:

Praćenje Profitabilnosti kompanije sa fokusom na prodaji robe Distributerima "ResellerSales", dok se isti model može primeniti i na Internet prodaju "InternetSales". 

Zbog strukture same baze, fokus nije bio na prodaji tokom godina, već je radjena analiza prodaje u poslednjoj (2013. god.) i prethodnoj godini (2012. godina),YoY.

Osnovno je bilo da prikažem koji su faktori uticali na Profit kompanije (rast/pad Prihoda  i Troškova), koji prozvodi i kategorije proizvoda generišu Profit i ostalo

IZVOR PODATAKA:

https://github.com/Srdjan-DataAnalyst/AW_Sales-Sql-PowerBI/blob/ed534c3c79a9bfee80894f4027d1ff8b3e3d6afd/AdventureWorksDW2017.bak
U MS-SQL_SMS je prvo radjen detaljan pregled same baze podataka i formatiranje njenih pripadajućih tabela a zatim su kreirani VIEW-ovi koji su kasnije uvučeni u sam PBI izveštaj. 

Proces je obuhvatio spajanje velikog broja tabela na osnovu zajedničkih parametara. Zatim je u PBI radjeno dodatno čišćenje, spajanje, formatiranje podataka u M jeziku.
<img width="717" height="570" alt="View2" src="https://github.com/user-attachments/assets/7be23513-d98b-4ef1-a139-5ad79b171b72" />
<img width="717" height="490" alt="View1" src="https://github.com/user-attachments/assets/8707b5b4-3858-42b8-aa90-63ca80da864b" />

KLJUČNI POKAZATELJI (KPI) I DAX FORMULE:

U izveštaju su prikazani ključni pokazatelji poslovanja ka distributerima: Sold Quantity, Revenue, Costs , Profit. 

YoY Analizom sam poredio poslovanje u poslednjoj i prethodnoj godini, s tim što je za prethodnu godinu moralo da se radi dodatno podešavanje u M jeziku i DAXu kako bih prikazao prodaju samo za onaj period u kom smo imali prodaju u poslednjoj godini.

Za svaki pokazatelj Sold Quantity, Revenue, Costs , Profit je radjena Measure za Curent Year (CY) i Previous Year (PY). Takodje radjene su obračuni za iste parametre po komadu prodatog proizvoda.

Primeri:

RevenueCY = CALCULATE(SUM(ResellerSales[SalesAmount]), YEAR(ResellerSales[OrderDate]) = 2013)

RevenuePY = var MaxMonth1 = [MaxMonth] RETURN CALCULATE(SUM(ResellerSales[SalesAmount]), DimDate[MonthNumber] <= MaxMonth1 , YEAR(ResellerSales[OrderDate]) = 2012)

PCRevenue_CY = [RevenueCY]/[Quantity_CY]

PCRevenue_% = IFERROR(([PCRevenue_CY]/[PCRevenue_PY])-1,"")

ZAKLJUČAK:

Na osnovu podataka iz prve kartice može se zaključiti sledeće:

Quantity - Rast prodatih količina u odnosu na prethodnu godinu za 45% u totalu, s tim što kategorija "Accessorises" prednjači sa rastom od 141% što je posledica pre svega ulistavanjem novih proizvoda u tekućoj godini i delistiranjem manje profitabilnih.

Cost - troškovi su nešto manji od rasta količina  i u totalu iznose 39%

Revenue - ne prati rast troškova i u totalu je u plusu od samo 32%, s tim što katgorija "Accessorises" ima snažan rast od 232%.

Profit - kao rezultata manjih Prihoda od Troškova u tekućoj godini , Profit je negativan -4.282.380 USD , a pad u odnosu na prethodnu godinu je -2.569.366 USD.

Najveći pad je na kategoriji "Bikes" podkategorija Touring Bikes. To je novoulistana kategorija sa jasnim ciljem da se privuku kupci sa nižim cenama od konkurencije.

U drugoj Kartici izveštaja je prikazana detaljnija uporedna analiza Prihoda i Troškova (Total i po komadu), kao i Struktura Toškova (trošak proizvodnje, porezi, prevoz, popusti).

Generani je zaključak da na većini robnih kategorija Prihodi sporije rastu od Troškova kada uporedimo ove dve godine.

U poslednjoj kartici sam samo Append-ovao dva Query-a kako bismo samo videli ućešća dva tipa prodaje (ResellerSales i InternetSales)  u total prodaji kompanije.



