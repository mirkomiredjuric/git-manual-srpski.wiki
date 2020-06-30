                                                            Uvod

Git kao sastavni deo Linux-a primenjuje način zadavanja komandi u shell-u. 
Isto tako, poštuje i file system system nomenklaturu. 
Za razliku od Windows-a, nazivi fajlova su case-sensitive.

`ls ` -  izlistava sadrzaj foldera u kome se nalazimo, bilo to da se unutra nalaze folderi ili faljlovi, sve ih prikazuje. Postoje razne kombinacije sa `ls`, kao sto su `ls -l`, `ls -a`.

One pored toga sto prikazuju sadrzaj foldera, prikazuju datum kreiranja/menjanja sadrzaja, 
da li je folder/fajl read-only, skrivene fajlove itd, itd...

`history`  - ispisuje listu komandi koju su se izvrsile kroz terminal

`mkdir`  -  pravi novi folder

`cp`  - copy

`mv` - cut

`pwd` - ispisuje trenutni direktorijum sa punom putanjom

`cd` - koristi se za kretanje kroz direktorijume. Komanda `cd nazivDirektorijuma` se koristi da bi se uslo u taj direktorijum. 

`cd ..` komanda izlazi iz trenutnog direktorijuma u kome se nalazimo i vraca se u njegov “parent”. 

`:q` - za izlaz iz terminalnog editora

`:wq` - za cuvanje izmena 



## GIT STATUS
Komanda “git status” pokazuje status trenutnog direktorijuma. Da li ima promena u samom direktorijumu, da li ima fajlova u “staging area”.

Komanda: `git status`

SLIKA 

Kao sto vidimo na slici, kada nismo nista radili na lokalno repozitorijumi i kada nema nista da se svuce sa online repozitorijuma, onda izbaci poruku da je “branch is up-to-date”


GIT ADD
Komanda “git add” dodaje sve promene iz fajla/direktorijuma u “staging area”. Sta to znaci? To govori GIT-u da zelis da update-ujes promene na odredjenom fajjlu u sledecem “commitu”. “Git add” nema nikakav uticaj na repozitorijum u bilo kom slucaju, tj, promene se nece sacuvati dok se pokrene komanda “git commit”.

Varijacija komande:
	git add <file>
	git add <file> <file> …
	git add . (sa . ide sve promene u direktorijumu)
	git add <direktorijum>

Kada zavrsimo sa izmenama u projektu, preko Git Bash dodjemo do mesta gde nam se nalazi projekat i na komandu “git status” vidimo koje su izmene aktuelne (nisu stasovane, nisu komitovane, UVEK SU OZNACENE CRVENOM BOJOM). U ovom slucaju se radilo na klasi AmbalazaService.



Komandom “git add .” dodajemo sve menjane fajlove u stash (falj pozeleni). Mogli smo i da upotrebimo komandu “git add src/rs/co/cbs/erpcore/service/AmbalazaService.java” za potpunu sigurnost koji fajl hocemo da commitujemo. Naravno, komandu “git status” uvek mozete da “opalite” kako bi ispratili sta se desava sa odredjenom granom (lokalni vs online repozitorijum).


GIT COMMIT
Komanda “git commit” komituje, tj, potvrdjuje promene iz “staging area” u “project history”.
Komituje u lokalni repozitori (na vasem racunaru) i nema nikakve interakcije sa GIT repozitori.

Komanda:
	git commit -m “vasa poruka”

Posto ste proverili da li je sve ok sa vasim lokalni repozitorijumom, mozete da commitujete vase izmene komandom “git commit -m “neka poruka”. Ako je sve ok, treba da vam izadje poruka koliko je fajlova menjano i koliko je linija dodato u konkretnom fajlu.

GIT PULL
“Merge”-ovanje online promena u vas lokalni repozitorijum. “Git pull” je kombinacija “git fetch” i “git merge”, tj, GIT PULL = GIT FETCH + GIT MERGE (“git fetch” i “git merge” ce biti obradjeni kasnije, posto za normalno koriscenje GIT-a te komande su suvisne)
Sta konkretno radi “git pull”? Posto ste commitovali svoje promene, sa komandom “git pull” preuzimate sve promene na toj grani, a vezane za taj projekat koje su nastala u medjuvremenu, “skidate” ih kod sebe, na vas lokalni repozitorijum i mergujete sa vasim fajlovima. To znaci, da posle “git pull” kod sebe imate najsvezije izmene sa GIT-a za tu granu i za taj projekat + VASE IZMENE.
Veoma cesto posle komande “git pull” trazi od vas da upisete poruku za mergovanje

Komanda: git pull

Dovoljno je samo da upisete sledecu komandu “:q” i posle toga treba da vam izadje ovako nesto.

Ovo znaci da se uspesno preuzeli najsvezije izmene sa GIT-a za tu granu i za konkretan projekat.

GIT PUSH
Posto ste commitovali svoje izmene na lokalni repozitoriju i preuzeli najsvezije izmene sa GIT-a, to sve sto imate kod sebe morate da “gurnete” na GIT. Komanda za to je “git push”.

Komanda: git push



Kroz prvi status mozemo da vidimo da je nas lokalni repozitorijum ispred online repozitorijuma za 2 commita. Kako sad dva commita kada samo samo jednom commitovali? Pa posto smo preuzeli najnovije izmene sa gita “git pull” nastao je merge kod nas na localu, to je jedan commit, i nasa izmena fajla, to je drugi commit.
Komandom ‘git push” guramo na GIT, i kada se sve zavrsi, statusom mozemo da vidimo da je sve “up-to-date”

GIT BRANCH i GIT CHECKOUT
Grana predstavlja nezavisnu liniju projektovanja/razvijanja. Sta to znaci? Granu mozete posmatrati kao nacin za pristupanje radnom direktorijumu.

Komanda: git branch <opcije> <opcije nisu obavezne>

“git branch” - izlistava sve grane. * master znaci da je ta grana trenutno aktivna


“git branch nazivGrane” - kreira lokalno (nas repozitorijum) granu

“git branch -d nazivGrane” - brise granu


“git checkout nazivGrane” - prebacuje na postojecu granu, u ovom slucaju sa master na 2721


“git checkout -b nazivGrane” - kreira novu granu i odmah prebacuje na nju






SKIDANjE POSTOJECE GRANE SA GIT-a u LOCAL!!!
Ako primetimo da postoji bug na postojecem release candidate (RC) onda moramo taj RC da ispeglamo uz pomoc cherry-pick-a. Najveci problem je da preuzmemo kodove sa tog RC. Naime, ako pokusamo sa sledecom komandom “git checkout -b RC-#” (# oznacava broj RC), kreiracemo kod nas lokalno granu koja je nastala iz mastera, a to nije resenje. Iako izgleda da smo uradili pravu stvar, tj napravili granu kod nas koja se zove isto kao i na GIT-u, napravili smo KARDINALNU gresku. Da bi to izbegli moramo RC da svucemo kod nas u lokal, to cemo uraditi na sledeci nacin:
	
	git komanda:  git pull origin nazivGraneNaGIT-u:NazivGraneKodNas
(nazivGraneNaGIT-u i NazivGraneKodNas MORAJU DA BUDU ISTI DA NE BI POSLE DOSLO DO ZABUNE KOJA JE GRANA STA!!!)




GIT MERGE REQUEST
Da bi izbegli problem oko GIT-a i pitanje ko, sta i koje fajlove gura na server i zasto, uvodimo GIT MERGE REQUEST. Sta to znaci? Da bi “master” granu sacuvali cistu, za svaki task morace da se napravi nova grana na kojoj cemo da radimo izmene i kada zavrsimo zatrazicemo spajanje sa “master” granom od Borisa ili Desimira. 
>>Od sutra bice zabranjen commit na master granu developerima. Jedini admini na git-u bicemo Desimir I ja za sad.
Da bi spustili svoje izmene na master granu za svaki task koji radite ili pocnete da radite pravite novi branch.
Kada ste zavrsili I testirali pravi se merge request na master granu, I dalje cemo taj request odobravati ili Desimir ili ja.
Sto se tiche naming convencija za branch…moze da bude naziv YTtaska I eventutalno dodajte _1(2,3,4,5,) u zavisnosti koliko puta se budete vracali na isti YT task.
Nakon sto se vas brach ubaci na master brisacemo ga
<<
Posto ste prebaceni na Git-u iz “MASTER” u “DEVELOPER” iskocice vam sledece poruka kada pokusate da push-ujete na “master” granu.


Sta onda da radimo? Pravimo novu granu i prebacujemo se na nju.

Komandom “git checkout -b 5300” se kreira nova grana koja se zove 5300 i momentalno prelazimo na nju. NAPOMENA, kada pokusamo “git push”, ne mozemo nista da uradimo iz jednog jednostavnog razloga, grana koju smo kreirali (5300) je kod nas lokalno, a mi tu granu moramo da prikazemo na GIT. To cemo uradili sledecom komandom “git push --set-upstream origin 5300”

Kada smo gurnuli granu i sve izmene na GIT i zavrsili sa taskom, mozemo da zatrazimo “MERGE REQUEST”. Odemo na GitLab i kliknemo na plavo dugme “Create Merge Request”


Kada zatrazimo “MERGE REQUEST” vazno je da samo popunimo ko ce da nam odobri 

Klikom na zeleno dugme “Submit merge request” potvrdjujemo i to je to sto se tice nas.



VAZNO!!!
Ako vam se desi da pushujute na git nesto za sta niste sigurni i posle odredjenog vremena hocete to da skinete sa gita, tj da jedan specifican fajl (fajl na kome ste radili) hocete da vratite u stanje u kom je bio pre vasih izmena (NAPOMENA: ne mozete raditi “git revert” zato sto on vraca ceo commit (10 fajlova) u nazad, ovde hocete da taj commit (10 fajlova), (9 fajlova da ostane ne promenjeno) a da 1 fajl vratite na stare izmene)

“git reflog” - izlistava sve commitove 


Ovde sam nasao da je moj commit 6f3663. Dalje…
“Git checkout idCommita~1 direktnaPutanjaDoFajlaKojiHocuDaVratimNaStareIzmene”



Sta radi ova komanda? Prvo, sta znaci ~1? To znaci da se vraca JEDAN korak u nazad za taj fajl od mog commita, tj, sve izmene koje su bile dok ja nisam poceo da radim na tom fajlu su vracene. Veoma vazno, izmene su vracene lokalno, tj, kod vas na repozitorijumu, sto moze da se vidi uz pomog “git status”. Ostaje samo da se uradi commit i da se na GIT posalje izmena (stara).


GIT STASH
Ako nekada pozelite da vase izmene sacuvate (NE DA COMMITUJETE), vec da sklonite sa strane i da radite sa svezim podacima i da se posle vratite na te vase izmene koje ste ranije radili onda mozete da koristite komandu “git stash”. Ova komanda vam omogucuje da vase promene sacuvate i da ih sklonite sa strane i da radni direktorijum vratite na HEAD commit (nesto kasnije cu objasniti pricu oko HEAD-a).

Komanda:
	Git stash save “nekiNaziv”
	Git stash list
	Git stash apply stash@{n}    n = {0,1,2,3,4… itd} (n je index stash-a)











Izmene koje su crvene zelim da sacuvam u stash i da ih kasnije koristim (parametri za Aman test). Kada sam sacuvao izmene komandom “git stash save “Aman test”” dobio sam poruku da je uspesno sacuvan stash i da je HEAD vracen.

Ako zelimo da vratimo podatke prvo moramo da vidimo listu stash-eva koje smo sacuvali i onda da pozovemo tacnu listu, tj tacan index liste koji nam treba




U slici ispod mozemo da vidimo da za iste fajlove mozemo vise puta da sacuvamo stash


Kada hocemo da vidimo fajlove koje smo stash-ovali koristimo komandu
“Git stash show stash@{n}”    n = 0, 1, 2, 3…


Ako pozelimo da obrisemo stash, sledeca komanda ce to uraditi
“Git stash drop stash@{n}”   n = 0, 1, 2, 3…


GIT REVERT

Ako smo kojim slucajem “push”-ovali na GIT nesto sto nismo trebali, postoje dve opcije za ispravku. Prva (ne preporucuje se!!!), da se udje direktno na GIT ida se u tom fajlu vrate izmene. To se ne preporucuje iz vise razloga, postoji sansa da cemo nesto zeznuti (99%) i postoji sansa da cemo na git kasnije prijaviti konflikt kada budemo “pull”-ovali. Druga, mnogo elegantnija opcija je da kroz terminal vratimo izmene, a evo i kako.

Prvo moramo na GIT-u naci SHA1 od commit-a (slika ispod)

Onda u terminalu okidamo komandu “git revert SHA1”






Kada se izvrsi revert, u statusu mozemo da vidimo da imamo 1 commit koji je ispred origin/master i ostaje nam samo da “push”-ujemo izmene nazad na GIT.
Sta ovaj revert radi?! Posto smo primetili da smo izmene koje nam ne odgovaraju gurnuli na GIT, mi uz pomoc reverta vracamo u lokalu (nas repozitorijum) prethodne izmene, na status fajla koji je bio pre nasih izmena i onda nam ostaje da takav fajl gurnemo na GIT.




GIT CHERRY-PICK
Prvo sam na grani “master” uradi izmenu i pushova na GIT, sto mozemo da vidimo na sledece dve slike.



Hocu da uradim cherry-pick na granu “Beta2016”, sta dalje? Prelazim na granu “Beta2016” i pustam sledecu komandu “git cherry-pick --edit >REF<” (>REF< je oznaka commita na GIT-u, najprostije receno). Ako baci gresku “fatal: bad revision >REF<” to znaci da nismo pull-ovali sve izmene.

Uradimo pull i onda pokusamo ponovo cherry-pick. Naravno, posle cherry-pick-a, javice nam gresku, tj, konflikt za fajl na kome pokusavamo da uradimo cherry-pick.

Udjemo na fajl i uradimo merge, tj, ostavimo sta nam treba a brisemo sta ne treba.
Kada zavrsimo merge, opalimo “git cherry-pick --continue” za nastavak cherry pick-a.

Mozemo da dodamo nas komentar ovde ili da sve ostavimo kako jeste. Kao sto se moze videti u slici ispod, uradili smo cherry-pick za AmbalazaService na javi za commit 782d3c4.

Posle toga ostaje nam da commitujemo to i da pushujuemo na GIT izmenu.


.gitignore
/TO-DO







GIT LOG
“git log” prikazuje istoriju izmena koje su vrsene nad tim fajlom.

Komanda:
	git log

GIT REBASE
/TODO

GIT RESET HEAD and GIT HARD RESET
/TODO

GIT CHECKOUT . & GIT CLEAN -F
Kada zelimo da sklonimo sve izmene iz lokala, izvrsimo sledece dve komande



GIT DIFF 
Git diff je univerzalna komanda kojom se prikazuje sta je menjano
Komandom git diff nazivKlase mozemo da vidimo sta je dodato/obrisano





Ili mozemo videti razlike izmedju dve grane na istom projektu








