# Klimo × Mikula, atlas jednej rodiny

Webová verzia rodinného portálu. Je to hotová statická stránka, nič netreba zostavovať ani spúšťať na serveri.

## Nasadenie na GitHub Pages

1. Nahrať obsah tohto priečinka do koreňa repozitára, vetva `main`.
2. V repozitári Settings, Pages: Source „Deploy from a branch“, vetva `main`, priečinok `/ (root)`.
3. O pár minút beží na `https://<meno>.github.io/<repozitár>/`.

Stránka na GitHub Pages je verejná aj vtedy, keď je repozitár súkromný. Vyhľadávače ju nemajú indexovať (`robots.txt`, `noindex`), kto má adresu, ten ju otvorí.

## Čím sa líši od verzie na počítači

Texty sú rovnaké. Výrezy z archívov pribudnuté vo verzii 1.4 tu nie sú, namiesto nich je prepis, preklad a odkaz na prameň. Kód je rozdelený po častiach, stará mapa je rozrezaná na dlaždice a výrezy zápisov sú samostatné obrázky, takže sa sťahuje len to, čo je práve na obrazovke.

Súbory sa neupravujú ručne. Vytvára ich v portáli príkaz `node scripts/web.mjs` z tých istých zdrojov ako miestnu verziu.
