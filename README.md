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
Proces je obuhvatio spajanje velikog broja tabela na osnovu zajedničkih parametara:
Create View [dbo].[InternetSales] as
SELECT
   fis.ProductKey,
   fis.CustomerKey,
   fis.PromotionKey,
   fis.SalesTerritoryKey,
   fis.OrderQuantity,
   fis.UnitPrice,
   fis.ExtendedAmount,
   fis.UnitPriceDiscountPct,
   fis.DiscountAmount,
   fis.ProductStandardCost,
   fis.TotalProductCost,
   fis.SalesAmount,
   fis.OrderDate,
   dp.EnglishProductName,
   dp.ProductSubcategoryKey,
   dc.FirstName + ' ' + dc.MiddleName + ' ' + dc.LastName as FullName,
   dc.GeographyKey,
   dpr.EnglishPromotionName,
   dt.SalesTerritoryCountry,
   dt.SalesTerritoryRegion,
   dpsc.EnglishProductSubcategoryName,
   dpsc.ProductCategoryKey,
   dpcc.EnglishProductCategoryName,
   dg.City
FROM dbo.FactInternetSales as fis
LEFT JOIN  dbo.DimProduct as dp on fis.ProductKey = dp.ProductKey
LEFT JOIN  dbo.DimCustomer as dc on fis.CustomerKey = dc.CustomerKey
LEFT JOIN  dbo.DimPromotion as dpr on fis.PromotionKey = dpr.PromotionKey
LEFT JOIN  dbo.DimSalesTerritory as dt on fis.SalesTerritoryKey = dt.SalesTerritoryKey
LEFT JOIN  dbo.DimProductSubCategory as dpsc on dp.ProductSubcategoryKey = dpsc.ProductSubcategoryKey
LEFT JOIN  dbo.DimProductCategory as dpcc on dpsc.ProductCategoryKey = dpcc.ProductCategoryKey
LEFT JOIN  dbo.DimGeography as dg on dc.GeographyKey = dg.GeographyKey;
Zatim je u PBI radjeno dodatno čišćenje, spajanje, formatiranje podataka u M jeziku.

KLJUČNI POKAZATELJI (KPI) I DAX FORMULE:

