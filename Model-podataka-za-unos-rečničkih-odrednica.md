Sinonim ne predstavlja simetričnu vezu: ako je jedna reč sinonim za drugu, ne mora uvek važiti i obrnuto. Pošto je to tačno u velikom procentu slučajeva, treba dodati funkcionalnost da se i reč sa druge strane dopuni sinonimom (reč koja se upravo edituje).

Isto važi i za antonime.

![Model podataka](https://raw.githubusercontent.com/unsftn/rsj/main/docs/recnik/datamodel/recnik01.png)

Potrebno je razviti REST API koji će biti opisan i u swagger formatu. Za ovo postoje dobre biblioteke za Django. Pored generičkih REST API endpointa koji se dobijaju direktno na osnovu modela, biće potrebno dodati još nekoliko njih:

* Inicijalno snimanje nove odrednice (POST)
* Ažuriranje dela odrednice (najbolje za svaki tab iz UI-ja posebno)
* Dobijanje liste najnovijih, poslednje izmenjenih i najpopularnijih odrednica.
* ...

Pri svemu ovome potrebno je imati u vidu stanje odrednice (unos, redakcija 1, redakcija 2) i prava koja nad odrednicom ima trenutno prijavljeni korisnik a koja zavise od njegove uloge u sistemu (leksikograf, redaktor, urednik).

Reprezentacija korisnika i uloga u sistemu bi trebalo da se osloni na Djangov auth sistem.

Pored tri uloge u sistemu koje se mogu predstaviti pomoću Django auth grupa, potrebno je predvideti i bar jednog administratora sistema koji će imati pristup Djangovom admin UI-ju i neograničen pristup svim podacima.