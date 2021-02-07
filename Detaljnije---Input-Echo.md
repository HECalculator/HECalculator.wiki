Input echo je prvi deo reporta. Ovde se nalaze svi ulazni podatci potrebni za proracun.

![image](https://user-images.githubusercontent.com/24853106/107152806-4204e900-696a-11eb-9ee3-544be0dfa67a.png)

* Empty Weight of Vessel - W
  > Za inicijalnu verziju nije bitno.<br>
  > Kasnije se moze implementirati da se sile koje deluju na lifting lug (Along Vessel Axis, Normal to Vessel, Tangential to Vessel) racunaju iz ukupne tezine suda. U ovom slucaju ce biti potreban i ugao pod kojim se lifting lug nalazi u odnocu na pravac podizanja suda.
* Lifting Lug Material
  > Za inicijalnu verziju nije bitno.<br>
  > Ovaj podatak treba da se vuce iz baze podataka kada se implementira. Do tada je nepotreban.
* Lifting Lug Yield Stress - YIELD
  > Karakteristika materijala na osnovu koje se racuna koliki je dozvoljen napon u lifting lugu.<br>
  > Dozvoljeni napon se na kraju poredi sa izracunatim naponom cime se odreduje da li je geometrija lifting luga adekvatna.
* Total Height of Lifting Lug - w
  > Za inicijalnu verziju nije bitno.<br>
* Thickness of Lifting Lug - t
* Diameter of Hole in Lifting Lug - dh
* Radius of Semi-Circular Arc of Lifting Lug - r
* Height of Lug from bottom to Center of Hole - h
* Offset from Vessel OD to Center of Hole - off
* Force Along Vessel Axis - Fax
* Force Normal to Vessel - Fn
* Force Tangential to Vessel - Ft
* Impact Factor - Impfac