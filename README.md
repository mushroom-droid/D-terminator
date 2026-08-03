# D-Terminator

<!DOCTYPE html>
<html>
<head>
<meta charset=\"UTF-8\">



</head>

<body>

<h1>Ukratko o aplikaciji</h1>

<p>
Ova aplikacija je u početku zamišljena kao desktop program koji bi služio kao alat kandidatima za polaganje ispita za zvanje gljivar i/ili determinator. 
Međutim, sa razvojem programa uvideo sam da program može koristiti i drugim korisnicima koji nisu sa ovih prostora, 
te sam u njegovu izradu uključio još ljudi, dodao opciju biranja jezika kako bi program bio pristupačniji većini evropskih korisnika. 
Ideja o android aplikaciji je postojala dugo ali sam tek krajem 2025. otpočeo sa njenom realizacijom.
</p>
<p>
Program i aplikacija su inicijalno imali dve glavne opcije - <b>lekcije</b> i <b>testiranja</b>. 
Sa razvojem aplikacije dodavao sam i druge funkcionalnosti usko povezane sa prethodnim.
Tako, sada imamo <b>Enciklopediju</b> sa tekstovima o sistematici, morfologiji, otrovnosti gljiva i slično.
Na istom mestu, u aplikaciji možete pregledati opise i fotografije svih trenutno dostupnih vrsta. 
Pored toga, dostupan vam je i ključ ka najčešćim vrstama i/ili rodovima Balkana. 
Aplikacija takođe ima i opciju <b>online multiplayer</b> igre gde možete izazvati svoje prijatelje na duel u 
identifikaciji vrsta određene težine.
Tu je i <b>Simulator gljivarenja</b> gde na nasumično generisanom terenu tražite vrste koje ste ranije naučili kroz testove.
</p>
<p>
Sve dostupne vrste su podeljene u tri nivoa težine i kao takve se kroz program pojavljuju u lekcijama i testovima.
Podela vrsti po težini je, generalno, izvršena po tome koliko je teško neku vrstu determinisati i koliko je ona česta. 
Tako, imamo lake vrste koje su u, našem slučaju, preuzete sa spiska Mikološkog Saveza Srbije za polaganje testa za zvanje Gljivar, 
drugi nivo težine obuhvata neke češće ali malo teže vrste, dok treći obuhvata komplikovanije i ređe vrste.
</p>
<h2>Testovi</h2>
<p>
Testovi su podeljeni u tri grupe, <b>Napredno učenje</b>, <b>Standardni testovi</b> i <b>Tematski testovi</b>.
</p>
<ul>
<li>
<p>
<b>Napredno učenje</b> predstavlja svojevrsni <i>Career mode</i> gde svoj put započinjete sa 63 lake vrste od kojih 
aplikacija bira 20 nasumičnih i prikazuje vam jednu po jednu, očekujući od vas prepoznavanje tih vrsta. 
Kada sve 63 vrste prepoznate tačno najmanje pet puta, aplikacija otključava novih 10 vrsta i ubacuje ih u 
rotaciju prilikom formiranja testa. Prilikom odabira vrsta koje će prikazati u testu, 
aplikacija uvek favorizuje one koje imaju najmanji broj tačnih odgovora, 
dok preostala mesta u testu ispunjava drugim, nasumično odabranim vrstama. 
Tačan odgovor nosi 4 poena, dok parcijalno tačan odgovor nosi 2 poena.
</p>
<p>
U toku testa, u donjem levom uglu možete videti broj tačnih identifikacija trenutne vrste <i>samo</i> iz Naprednog učenja.
</p>
</li>
<li>
<p>
<b>Standardni testovi</b> obuhvataju testove sa lakim, srednjim i teškim vrstama i kombinovani test (vrste se biraju bez obzira na težinu). 
Odabirom testa određene težine aplikacija bira 20 vrsta iz baze i prikazuje vam jednu po jednu, 
a od vas traži ime vrste, pritom, uvek možete pogledati <b>pomoć</b> pritiskom na istoimeno dugme. 
Prihvataju se samo <b>naučni nazivi</b>, pri čemu tačan odgovor nosi poene u vrednosti <b>2 * težina odabranog testa</b> 
dok poznavanje samo roda nosi <b>1 * težina odabranog testa</b>. Vrednost težine kombinovanog testa je 2.
</p>
<p>
U toku testa, u donjem levom uglu možete videti broj tačnih identifikacija trenutne vrste,  
broj tačnih odgovora iz opcije Napredno učenje je uračunat u ovaj prikaz.
</p>
</li>
<li>
<p>
<b>Tematski testovi</b> su slični kombinovanom testu u smislu da se vrste ne biraju po težini, 
u ovom slučaju odabir vrsta se vrši po pripadnosti određenoj taksonomskoj kategoriji ili 
na osnovu zajedničke morfologije.
Tačan odgovor nosi 4 poena, dok parcijalno tačan odgovor nosi 2 poena.
</p>
</li>
</ul>
<h2>Multiplayer</h2>
<p>
Aplikacija, kao što je već rečeno, ima i online multiplayer opciju. 
Odabirom ove opcije ulazite u internet lobi gde možete videti druge igrače (ako je neko od njih u lobiju) 
i botove različitih specijalizacija i nivoa znanja. 
Internet lobi ima i opciju četa. Čet prvenstveno služi kako biste se pre partije dogovorili ko će koga pozvati u partiju.
Igrač koji poziva bira težinu vrsta. Igrač koji je pozvan u partiju to vidi i ima opciju da prihvati ili odbije poziv. 
Po prihvatanju poziva aplikacija prikazuje prvu vrstu. Samo prvi igrač može na nju odgovarati. 
Za to vreme, drugi igrač tu vrstu može da vidi i, u slučaju da prvi igrač odgovori netačno, ima mogućnost preuzimanja 
poena ukoliko prepozna protivnikovu vrstu. 
U svakoj partiji ima 20 vrsta, od kojih 10 <i>pripadaju</i> jednom, a drugih 10 drugom igraču.
</p>
<h2>Lekcije</h2>
<p>
Odabirom lekcija određene težine aplikacija nasumično bira 20 vrsta 
iz baze podataka i prikazuje vam jednu od fotografija te vrste kao i njen opis. 
Po završetku lekcije ukoliko ne želite da učitate novih 20 vrsta, 
aplikacija vam dozvoljava kruženje kroz već odabrane vrste i njihove opise.
</p>
<h2>Enciklopedija</h2>
<p>
Enciklopedija, kao što je već pomenuto, sadrži pregled opisa i fotografija svih vrsta, ključ i tekstove koji se tiču uvoda u mikologiju.
</p>
<ul>
<li>
<p>
Odabirom opcije <b>Sve vrste</b> biće vam prikazan ekran sa imenima svih trenutno dostupnih vrsta.
Klikom na njih možete videti fotografiju i opis te vrste. Takođe, na vrhu ekrana imate polje za pretragu u 
koje možete uneti naziv vrste ili neki od njenih sinonima, a zatim to potvrditi; 
ukoliko je uneta vrsta prisutna u bazi aplikacija će vam pokazati njenu fotografiju i opis. 
</p>
<p>
U donjem levom uglu, prilikom odabira neke od vrsta, možete videti kojoj težini pripada i ukupan broj tačnih identifikacija te vrste.
</p>
</li>
<li>
<p>
<b>Ključ</b> koristite ako želite pokušati da samostalno determinišete neku vrstu na terenu. 
Odabirom ove opcije biće vam prikazan set <i>tvrdnji</i>, ukoliko neka od njih odgovara vrsti koju želite determinisati, 
kliknite na nju. Biće vam prikazan novi set tvrdnji od kojih ponovo birate onu koja važi za vašu vrstu, 
i tako sve dok ne dođete ili do naziva vrste ili roda.
</p>
<p>
<b>NAPOMENA</b>: Uspešnost rešavanja vrste pomoću ključa zavisi od mnogo faktora, npr. primerak vrste koju imate može biti atipičan, oštećen, 
i tome slično. Rešenja do kojih dođete putem ključa uvek uzmite sa rezervom.
</p>
</li>
<li>
<p>
Drugi deo enciklopedije sadrži uvodne mikološke tekstove, tu možete pročitati o tome šta su gljive, kako su podeljene na vrste, 
njihovu morfologiju, ekologiju, otrovnost kao i najčešće zablude o gljivama.
</p>
</li>
</ul>
<h2>Simulator gljivarenja</h2>
<p>
Aplikacija nasumično generiše mapu sa 8x6 polja koja predstavljaju različite terene: 
hrastovu šumu, šumu bukve i graba, brezinu šumu, šumu mešanih četinara, livadu i obalu reke sa priobalnom drvenastom vegetacijom. 
U istraživanje, simbolično, polazite sa polja predstavljenog kolibom. 
</p>
<p>
Simulator je povezan sa rezultatima testova na taj način da će vam vrste koje pronađete na terenu biti <i>poznate</i> 
ukoliko ste ih tačno identifikovali najmanje pet puta. Detaljnije o simulatoru možete pročitati u okviru samog simulatora.
</p>
<h2>Rezultati</h2>
<p>
Odabirom ove opcije možete videti osvojene bedževe i broj poena sortiran po težini testova. 
Broj poena se računa u odnosu na vreme koje vam je bilo potrebno za rešavanje pomenutog testa.
</p>
<hr>
<p>
Sve fotografije korišćene u programu su vlasništvo njihovih autora 
koji su navedeni pored svake fotografije i ne smeju se koristiti van programa.
</p>
<p>
Ovaj program je namenjen svima i kao takav sme se distriburati samo besplatno; 
zabranjena je prodaja ili korišćenje programa u komercijalne svrhe.
</p>

</body>
</html>
