[Home](Home) | [Primer reporta](Primer-reporta) | [Detaljnije » Calculation](Detaljnije-»-Calculation) | [Detaljnije » Summary](Detaljnije-»-Summary)<br>
***
Input echo je prvi deo reporta. Ovde se nalaze prikazani svi ulazni podatci potrebni za proracun.

![image](https://user-images.githubusercontent.com/24853106/107329044-e775a500-6aaf-11eb-8384-0e49bd36414a.png)

Treba voditi racuna da unete vrednost za geometriju formiraju smislen oblik. Treba spreciti moguce situacije gde je rupa izvan luga ili gde je lug premal za zadatu velicinu rupe. Takodje treba sreciti i ostale problematicne inpute.

* Empty Weight of Vessel - W
  > Za inicijalnu verziju nije bitno.<br>
  > Kasnije se moze implementirati da se sile koje deluju na lifting lug (Along Vessel Axis, Normal to Vessel, Tangential to Vessel) racunaju iz ukupne tezine suda. U ovom slucaju ce biti potreban i ugao pod kojim se lifting lug nalazi u odnocu na pravac podizanja suda.
* Lifting Lug Material
  > Za inicijalnu verziju nije bitno.<br>
  > Ovaj podatak treba da se vuce iz baze podataka kada se implementira. Na osnovu njega bi trebalo da se dobije "Lifting Lug Yield Stress".
* Lifting Lug Yield Stress - YIELD
  > Karakteristika materijala na osnovu koje se racuna koliki je dozvoljen napon u lifting lugu.<br>
  > Dozvoljeni napon se na kraju poredi sa izracunatim naponom cime se odreduje da li je geometrija lifting luga adekvatna.
* Total Height of Lifting Lug - w
  > Sirina lifting luga na mestu kontakta sa sudom. Ovo je ujedno i najveca sirina luga. Prema vrhu lug se moze suzavati ali ne i siriti.
* Thickness of Lifting Lug - t
  > Debljina lifting luga. Pretpostavka je da je ceo lug iste debljine.
* Diameter of Hole in Lifting Lug - dh
  > Precnik rupe u lugu. Nesme biti veci od w.
* Radius of Semi-Circular Arc of Lifting Lug - r
  > Radijus vrha luga. Ukoliko je lug sa ravnim stranicama r=w/2. r nemoze biti vece od w/2 a ni manja od dh/2.
* Height of Lug from bottom to Center of Hole - h
  > Udaljenost rupe od dna luga. Voditi racuna da rupa u potpunosti mora biti iznad dna luga.
* Offset from Vessel OD to Center of Hole - off
  > Koliko je rupa pomerene u odnosu na ivice luga mereno od jedne ivice. Ukoliko se rupa nalazi na sredini luga onda je off=w/2.
  > off nesme biti manje od r a ni vece od w-r.
* Force Along Vessel Axis - Fax
  > Aksijalna sila koja deluje na lug ima tendenciju da dno luga savije uzduz, po njegovoj najjacoj osi.
* Force Normal to Vessel - Fn
  > Normalna sila ima tendenciju da lug cupa na gore.
* Force Tangential to Vessel - Ft
  > Sila koja deluje ustranu na lug preko njegove najslabije ose. Ova sila je najcesce oko 5% ukupne sile koja deluje.
* Impact Factor - Impfac
  > Faktor sigurnosti kojim se uvecavaju sve sile u proracunu. Nemoze biti manji od 1. Obicno je od 1.5 do 2.

![image](https://user-images.githubusercontent.com/24853106/107156143-cfe9cf80-697c-11eb-8150-8b2a7867fd6d.png)