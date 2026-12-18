# Dnevnik dogodkov – vaja A: Beri, zaženi, spremeni

Repozitorij za vajo A pri predmetu **Spletno programiranje (SP)**, Alma Mater Europaea, 2026/27. Aplikacija je ista kot v predavanjih, le da so v `script.js` **tri napake**.

Vse delate v brskalniku: na GitHubu (spletni vmesnik) in v DevTools (F12). Ničesar ni treba nameščati.

## 1. Pripravite svojo kopijo

1. Prijavite se v GitHub in zgoraj desno kliknite **Fork** > **Create fork**. Repozitorij je zdaj na vašem računu.
2. V svojem repozitoriju: **Settings > Pages**, Source: *Deploy from a branch*, Branch: `main`, mapa `/ (root)`, **Save**.
3. Po minuti ali dveh je aplikacija na naslovu `https://<vaše-uporabniško-ime>.github.io/dnevnik-dogodkov/`. Odprite jo v Chromu in pritisnite F12.

Datoteko urejate tako, da jo na GitHubu odprete in kliknete ikono svinčnika. Ko končate, spodaj napišete sporočilo in kliknete **Commit changes**. Vsak commit je ena shranjena sprememba. Objavljena stran se posodobi v minuti ali dveh.

## 2. Najdite in popravite tri napake

| Napaka | Kaj opazite |
| --- | --- |
| 1 | Seznam se ne prikaže, v Console je rdeče sporočilo. |
| 2 | Dodate dogodek in osvežite stran (F5): dogodka ni več, v Console je napaka. Poglejte tudi Application > Local storage. |
| 3 | Dogodki niso urejeni po datumu, čeprav bi morali biti. |

Vsako napako popravite v **svojem commitu**. Sporočilo pove, kaj ste popravili, na primer »Popravi selektor seznama«.

Pomagajo vam: sporočilo v Console (klik na ime datoteke in vrstico), prelomna točka v Sources, Application > Local storage in komentarji v kodi. AI smete uporabiti, vendar morate vsak popravek razumeti in razložiti.

## 3. Dodajte polje »lokacija«

Dogodek naj ima poleg naziva in datuma tudi lokacijo (na primer »Maribor« ali »spletno«):

- polje z oznako `label` v obrazcu (`index.html`),
- lokacija se shrani skupaj z dogodkom (`script.js`),
- lokacija se izpiše v seznamu.

Preverite: dodate dogodek z lokacijo, osvežite stran, lokacija ostane.

## 4. Zapišite, kaj ste naredili

Tukaj v README (ikona svinčnika) izpolnite tabelo:

| Napaka | Vzrok | Popravek | Kako sem preveril |
| --- | --- | --- | --- |
| 1 | javascript je iskal css razred, html pa ima definiran id | .seznam v #seznam | dodala sem dogodek in seznam se je povečal v številko ena|
| 2 | local sotrage sharnjuje samo besedilo|  da sem dodala json.stringfy(), pretvori besedilo v json| dodam a, osvezim, zbrisem in znova osvezim, po osvezitvi je a v seznamu in v prebranem json, po izbrisu je v shrambi [] in stevec kaze 0|
| 3 | shranjeval je po nazivu ne po datumu | v 51 vrstici sem spremenila da ni po nazivu ampak po datumu | shranila sem dogodek  |

Če ste uporabljali AI, dodajte kratek **dnevnik rabe AI**: datum, orodje, povzetek poziva, kaj ste prevzeli in kako ste preverili.

Dnevnik rabe AI

- Datum: 18. 12. 2026
- Orodje: ChatGPT
- Povzetek poziva: V JavaScriptu se mi pri prikazu seznama pojavi napaka replaceChildren. Zakaj se dogodki ne prikazujejo na seznamu in kako lahko popravim kodo?
- Kaj sem prevzela: Popravek iz .seznam v #seznam.
- Kako sem preverila: Primerjala sem identifikator v HTML s selektorjem v JavaScriptu.

- Datum: 18. 12. 2026
- Orodje: ChatGPT
- Poziv:  Poleg tega se dogodki razvrščajo po nazivu namesto po datumu. Kje je napaka in kako jo odpravim?
- Kaj sem prevzela: Spremembo razvrščanja dogodkov po datumu namesto po nazivu iz a.naziv in b.naziv v a.datum in b.datum..
- Kako sem preverila: Dodala sem dogodek in preverila, ali se je prikazal na seznamu ter ali se je števec povečal na 1. Za preverjanje pravilnega razvrščanja je treba dodati še dogodke z različnimi datumi in preveriti njihov vrstni red.

- Datum: 18. 12. 2026
- Orodje: ChatGPT
- Poziv: Zakaj se mi dogodki po osvežitvi strani ne prikažejo več in kako jih pravilno shranim v localStorage?
- Kaj sem prevzela: Dodala sem JSON.stringify(), ki pretvori seznam dogodkov v besedilo za pravilno shranjevanje v localStorage.
- Kako sem preverila: Dodala sem dogodek, osvežila stran in preverila, ali je ostal na seznamu. Nato sem ga izbrisala in po ponovni osvežitvi preverila, ali je seznam prazen.


## 5. Oddaja

V Moodle (naloga »Vaja A«) do **23:59 na dan vaje** oddate povezavo do svojega repozitorija (`https://github.com/<vaše-uporabniško-ime>/dnevnik-dogodkov`). Upošteva se tudi prepozna oddaja. Oddana vaja prinese +0,25 k končni oceni.

Kdor GitHuba res ne more uporabljati, odda ZIP s popravljenimi datotekami in izpolnjeno tabelo.

## Licenca

MIT – glejte `LICENSE`.
