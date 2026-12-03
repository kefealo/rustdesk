# Közreműködés a RustDesk fejlesztésében

A RustDesk mindenkitől örömmel fogadja a hozzájárulásokat. Ha azon gondolkodik, hogy segítene nekünk, az alábbiakban találja a vonatkozó irányelveket:

## Hozzájárulások

A RustDeskhez vagy annak függőségeihez való hozzájárulásokat GitHub lekérési kérelmek (pull request) formájában kell benyújtani. Minden lekérési kérelmet egy alapvető közreműködő (olyan személy, aki jogosult a javítások beolvasztására) fog átnézni, majd vagy beolvasztja a fő kódágba (main tree), vagy visszajelzést ad a szükséges módosításokról. Minden hozzájárulásnak ezt a formátumot kell követnie, még az alapvető közreműködőktől származóknak is.

Ha egy hibajegyen (issue) szeretne dolgozni, kérjük, először foglalja le azt egy hozzászólással az adott GitHub hibajegy alatt, jelezve, hogy foglalkozni kíván vele. Erre azért van szükség, hogy elkerüljük a közreműködők párhuzamos, egymást átfedő munkáját ugyanazon a hibajegyen.

## Lekérési kérelem (Pull Request) ellenőrzőlista

* Ágazzon le (branch) a `master` ágból, és ha szükséges, végezzen újraalapozást (rebase) az aktuális `master` ágra a lekérési kérelem beküldése előtt. Ha a módosítások nem olvaszthatók be ütközésmentesen a `master` ágba, megkérhetik a változtatások újraalapozására.
* A kódmódosítások (commitok) legyenek a lehető legkisebbek, miközben biztosítják, hogy minden egyes módosítás önmagában is helyes legyen (azaz minden módosítás leforduljon és átmenjen a teszteken).
* A kódmódosításokat el kell látni a Fejlesztői Eredetigazolás (Developer Certificate of Origin, [https://developercertificate.org](https://developercertificate.org)) aláírásával (sign-off), amely jelzi, hogy Ön (és adott esetben a munkáltatója) elfogadja a [suspicious link removed] feltételeit. A gitben ez a `git commit` parancs `-s` kapcsolójával tehető meg.
* Ha a javítását nem nézik át, vagy egy konkrét személy véleményére van szüksége, megemlítheti (`@`-válasszal) az adott véleményezőt a lekérési kérelemben vagy egy hozzászólásban, illetve kérheti az átnézést [e-mailben](https://www.google.com/search?q=mailto%3Ainfo%40rustdesk.com) is.
* Adjon hozzá a javított hibához vagy az új funkcióhoz kapcsolódó teszteket.

A konkrét git utasításokért tekintse meg a [GitHub munkafolyamat alapjai (GitHub workflow 101)](https://github.com/servo/servo/wiki/GitHub-workflow) útmutatót.

## Magatartási kódex

[https://github.com/rustdesk/rustdesk/blob/master/docs/CODE_OF_CONDUCT-HU.md](https://github.com/rustdesk/rustdesk/blob/master/docs/CODE_OF_CONDUCT-HU.md)

## Kommunikáció

A RustDesk közreműködői gyakran megtalálhatók a [Discord](https://discord.gg/nDceKgxnkV) szerveren.
