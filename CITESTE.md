# Pagina veche Animal Quest de pe GitHub: „Ne-am mutat!”

Codul QR din cutiile Animal Quest duce la `https://seeds-of-curiosity.github.io/Animal-Quest/`.
Cu fișierele din acest folder, cine deschide adresa veche vede scurt „Ne-am mutat! Ne găsești acum la
seedsofcuriosity.info” și ajunge după 4 secunde (sau imediat, cu butonul) la
`https://seedsofcuriosity.info/animal-quest/moduri-de-joc/`.

| Fișier | Ce face |
|---|---|
| `index.html` | pagina „Ne-am mutat!” la adresa principală |
| `404.html` | aceeași pagină pentru orice altă adresă veche din același loc |


## Când

**Abia după ce seedsofcuriosity.info are certificatul Let's Encrypt** (lacătul din browser e în regulă).
Altfel, cine scanează codul QR ajunge pe site-ul nou și primește întâi un avertisment de securitate.

## Cum le pui pe GitHub (pe github.com, fără alte programe)

1. Intră în contul `seeds-of-curiosity` și deschide depozitul `Animal-Quest`.
2. Șterge fișierele vechi ale paginii (de obicei `index.html` și ce mai e lângă el, în afară de `README.md`):
   deschide fiecare fișier → meniul „…” → „Delete file” → „Commit changes”.
   Așa modurile de joc nu mai rămân publice acolo; pe site-ul nou, 17 dintre ele sunt încuiate cu codul jocului.
3. „Add file” → „Upload files”: trage aici cele 2 fișiere din acest folder (`index.html` și `404.html`) → „Commit changes”. Sigla și spiridușul sunt chiar în pagină.
4. După unul-două minute deschide `https://seeds-of-curiosity.github.io/Animal-Quest/`:
   trebuie să apară „Ne-am mutat!”, apoi site-ul nou.

Pagina le spune și motoarelor de căutare că adresa nouă e cea bună (`canonical`, `noindex`),
așa că Google mută treptat rezultatele pe seedsofcuriosity.info.
