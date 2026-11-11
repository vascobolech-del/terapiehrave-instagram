# Terapie hravě – automatické příspěvky na Instagram a Facebook

Každý den kolem 20:00 (Praha) se samo spustí `scripts/publish.py`. Pokud v souboru `prispevky.json` nastal termín dalšího příspěvku, zveřejní ho na Instagramu @terapiehrave.cz, hned potom stejný příspěvek na facebookové stránce Terapie hravě a obojí zapíše do `odeslano.json`.

## Jednorázové nastavení
1. **Settings → Secrets and variables → Actions → New repository secret**: název `IG_TOKEN`, hodnota = token systémového uživatele z Meta Business (platnost „Nikdy“).
2. **Actions → Instagram – Terapie hravě → Run workflow → režim `test`**: ověří token, účet, stránku a dostupnost obrázků. Nic nezveřejní.

## Běžné úpravy
- **Změnit text nebo termín:** upravte příslušný řádek v `prispevky.json` (termín ve tvaru `2027-03-09 20:00`).
- **Vyměnit obrázek:** nahrajte nový JPEG 1080×1350 se stejným názvem do složky `feed/`.
- **Pozastavit:** Actions → Instagram – Terapie hravě → ⋯ → Disable workflow.
- **Facebook vypnout:** Settings → Secrets and variables → Actions → Variables → `FACEBOOK` = `0`.

## Pojistky
- Nejvýš jeden příspěvek denně; zmeškaný termín doběhne další den.
- Před zveřejněním se kontroluje, že stejný příspěvek už na profilu není.
- Když se Facebook nepovede, skript to zkusí ještě dvakrát; když selže zveřejnění, GitHub pošle e-mail.
- Repozitář musí zůstat **Public** – Instagram si obrázky stahuje z veřejné adresy.

## Rozpis (92 příspěvků, každé 4 dny ve 20:00)
| # | Termín | Varianta | Text na obrázku |
|---|---|---|---|
| 1 | čt 19.11.2026 | útržek papíru | Začneme znovu. Tentokrát hravě… |
| 2 | po 23.11.2026 | hrací karta | Co bys dělal/a jinak, kdyby se tě nikdo nemohl zeptat proč? |
| 3 | pá 27.11.2026 | text na bílém | Tři nádechy. Ne víc. Ne míň. Teď. |
| 4 | út 01.12.2026 | hrací karta | Napiš si večer tři věci, které tě dnes potěšily. I ty úplně malé. |
| 5 | so 05.12.2026 | černá | Nemusíš všechno zvládnout. Stačí, když neztratíš sám/sama sebe. |
| 6 | st 09.12.2026 | symbol | Většina toho, čeho se bojíš, se nikdy nestane. |
| 7 | ne 13.12.2026 | útržek papíru | Nejsi svoje myšlenky. |
| 8 | čt 17.12.2026 | hrací karta | Na kterou vánoční tradici se těšíš – a kterou bys nejradši zrušil/a? |
| 9 | po 21.12.2026 | symbol | Nejdelší noc v roce. Dovol si zpomalit. |
| 10 | pá 25.12.2026 | text na bílém | Dárek, který nejde zabalit: plná pozornost. |
| 11 | út 29.12.2026 | hrací karta | Projdi si letošní rok a najdi jednu věc, na kterou můžeš být hrdý/á. |
| 12 | so 02.01.2027 | útržek papíru | Nový rok nepotřebuje nového tebe. |
| 13 | st 06.01.2027 | symbol | Sedni si. Nic nedělej. Dvě minuty. |
| 14 | ne 10.01.2027 | hrací karta | Kdo tě naposledy opravdu rozesmál? |
| 15 | čt 14.01.2027 | černá | Boj s realitou tě stojí víc energie než realita sama. |
| 16 | po 18.01.2027 | text na bílém | Hotové je lepší než dokonalé, které nikdy nevzniklo. |
| 17 | pá 22.01.2027 | hrací karta | Vyjdi dnes ven bez telefonu. Aspoň na dvacet minut. |
| 18 | út 26.01.2027 | symbol | Delší výdech = tělo dostává zprávu, že je v bezpečí. |
| 19 | so 30.01.2027 | útržek papíru | Strach je jen zpráva, ne rozkaz. |
| 20 | st 03.02.2027 | hrací karta | Kterou vlastnost obdivuješ na druhých, ale u sebe ji nevidíš? |
| 21 | ne 07.02.2027 | černá | Odvaha nebýt oblíbený/á je začátek svobody. |
| 22 | čt 11.02.2027 | text na bílém | Láska není jen pocit. Je to rozhodnutí, které děláš každý den. |
| 23 | po 15.02.2027 | hrací karta | Kdy ses ve vztahu naposledy cítil/a opravdu viděný/á? |
| 24 | pá 19.02.2027 | symbol | Kořeny rostou, i když nahoře ještě nic nevidíš. |
| 25 | út 23.02.2027 | hrací karta | Na konci sprchy pusť na 30 vteřin studenou vodu. |
| 26 | so 27.02.2027 | útržek papíru | Nerozhodnout se je taky rozhodnutí. |
| 27 | st 03.03.2027 | text na bílém | Všímavost = být tam, kde právě jsi. I u nádobí. |
| 28 | ne 07.03.2027 | hrací karta | Co tě naučila žena, které si nejvíc vážíš? |
| 29 | čt 11.03.2027 | černá | Tvoje minulost vysvětluje. Neurčuje. |
| 30 | po 15.03.2027 | symbol | Jak mluvíš sám/sama se sebou, když něco pokazíš? |
| 31 | pá 19.03.2027 | hrací karta | Sněz dnes jedno jídlo bez telefonu a bez spěchu. |
| 32 | út 23.03.2027 | útržek papíru | Jaro taky nezačíná najednou. |
| 33 | so 27.03.2027 | hrací karta | Kdybys měl/a rok volna a dost peněz, co bys dělal/a ve druhém měsíci? |
| 34 | st 31.03.2027 | symbol | Dívej se na věci tak, jak jsou. Ne jak by měly být. |
| 35 | ne 04.04.2027 | černá | Bolest přijde. Utrpení si často přidáváme sami. |
| 36 | čt 08.04.2027 | text na bílém | Dobré vztahy nejsou bez hádek. Jsou bez pohrdání. |
| 37 | po 12.04.2027 | hrací karta | Řekni tento týden jednou „ne“ – bez dlouhého vysvětlování. |
| 38 | pá 16.04.2027 | útržek papíru | Podivnost není chyba. Je to tvůj podpis. |
| 39 | út 20.04.2027 | symbol | Malé věci každý den. Ne velké plány jednou za rok. |
| 40 | so 24.04.2027 | hrací karta | Na co jsi byl/a jako dítě nejvíc pyšný/á? |
| 41 | st 28.04.2027 | černá | Rychlá radost z telefonu zmizí za minutu. Radost z úsilí vydrží. |
| 42 | ne 02.05.2027 | text na bílém | Máj, lásky čas. A co láska k sobě? |
| 43 | čt 06.05.2027 | hrací karta | Napiš člověku, který ti kdysi pomohl, co pro tebe znamenal. |
| 44 | po 10.05.2027 | útržek papíru | „Nemám čas“ většinou znamená „není to priorita“. |
| 45 | pá 14.05.2027 | symbol | Odpočinek není odměna za výkon. Je to jeho podmínka. |
| 46 | út 18.05.2027 | text na bílém | Uvolni se. Za rok si na to stejně nevzpomeneš. |
| 47 | so 22.05.2027 | hrací karta | Jakou radu bys dal/a sobě před deseti lety? |
| 48 | st 26.05.2027 | symbol | Mantra nemusí být posvátná. Stačí věta, která tě vrátí zpátky. |
| 49 | ne 30.05.2027 | hrací karta | Dej si dnes deset minut, kdy nebudeš dělat vůbec nic. |
| 50 | čt 03.06.2027 | černá | Prohra není opak úspěchu. Je jeho součást. |
| 51 | po 07.06.2027 | útržek papíru | Štěstí není cíl. Je to způsob cesty. |
| 52 | pá 11.06.2027 | hrací karta | Kterou věc děláš jen proto, že ji tak dělali tvoji rodiče? |
| 53 | út 15.06.2027 | text na bílém | Žárlivost je strach, který se vydává za lásku. |
| 54 | so 19.06.2027 | symbol | Nejdelší dny v roce. Kdy jsi naposledy sledoval/a západ slunce? |
| 55 | st 23.06.2027 | útržek papíru | Méně kontroly. Víc zvědavosti. |
| 56 | ne 27.06.2027 | hrací karta | Lehni si na trávu a deset minut se dívej na mraky. |
| 57 | čt 01.07.2027 | černá | Dovolená není útěk ze života. Je to návrat k němu. |
| 58 | po 05.07.2027 | symbol | Emoce je jako vlna. Přijde, vrcholí a odejde. |
| 59 | pá 09.07.2027 | hrací karta | Kam by ses vrátil/a, kdybys mohl/a na jeden den do kteréhokoli okamžiku z minulosti? |
| 60 | út 13.07.2027 | text na bílém | Každý máme nějakou závislost. Otázka je, před čím utíkáme. |
| 61 | so 17.07.2027 | útržek papíru | Přestaň čekat na správný okamžik. |
| 62 | st 21.07.2027 | hrací karta | Vypni na jeden den všechna upozornění v telefonu. |
| 63 | ne 25.07.2027 | symbol | Ve vztazích se neopakují lidé. Opakují se vzorce. |
| 64 | čt 29.07.2027 | černá | Srovnávání je nejrychlejší cesta k nespokojenosti. |
| 65 | po 02.08.2027 | hrací karta | Co by o tobě řekl tvůj nejlepší kamarád, kdybys u toho nebyl/a? |
| 66 | pá 06.08.2027 | text na bílém | Ticho není prázdno. Je to místo, kde se konečně slyšíš. |
| 67 | út 10.08.2027 | útržek papíru | Nikdo neví, co dělá. Všichni improvizujeme. |
| 68 | so 14.08.2027 | hrací karta | Udělej dnes něco jen pro radost. Ne pro výkon, ne pro fotku. |
| 69 | st 18.08.2027 | symbol | Co tě baví, co umíš a co svět potřebuje. Kde se to potká? |
| 70 | ne 22.08.2027 | text na bílém | Odpustit neznamená souhlasit. Znamená přestat nosit ten kámen. |
| 71 | čt 26.08.2027 | hrací karta | Kolik je pro tebe dost? Peněz, práce, věcí. |
| 72 | po 30.08.2027 | černá | Nemusíš být produktivní, abys měl/a hodnotu. |
| 73 | pá 03.09.2027 | symbol | Zastav se. Kde v těle teď cítíš napětí? |
| 74 | út 07.09.2027 | útržek papíru | Co skrýváme, to nás řídí. |
| 75 | so 11.09.2027 | hrací karta | Ukliď dnes jednu zásuvku. Jen jednu. |
| 76 | st 15.09.2027 | text na bílém | Samota a osamělost nejsou totéž. |
| 77 | ne 19.09.2027 | hrací karta | Kdy ses naposledy cítil/a úplně svobodný/á? |
| 78 | čt 23.09.2027 | symbol | Den a noc jsou dnes stejně dlouhé. Jak je na tom tvoje rovnováha? |
| 79 | po 27.09.2027 | černá | Úzkost není slabost. Je to alarm nastavený moc citlivě. |
| 80 | pá 01.10.2027 | útržek papíru | Hněv ukazuje, kde je tvoje hranice. |
| 81 | út 05.10.2027 | hrací karta | Polož ruku na hrudník a deset nádechů jen sleduj, jak se zvedá. |
| 82 | so 09.10.2027 | text na bílém | Věrnost začíná u pravdy. I té nepohodlné. |
| 83 | st 13.10.2027 | symbol | Nesnaž se nemyslet. Jen se nenech unést. |
| 84 | ne 17.10.2027 | hrací karta | Co jsi vždycky chtěl/a zkusit, ale bál/a ses, co tomu řeknou ostatní? |
| 85 | čt 21.10.2027 | černá | Vina říká: udělal/a jsem chybu. Stud říká: jsem chyba. |
| 86 | po 25.10.2027 | útržek papíru | Smutek potřebuje prostor, ne opravu. |
| 87 | pá 29.10.2027 | hrací karta | Napiš dopis člověku, který už tu není. Nemusíš ho posílat. |
| 88 | út 02.11.2027 | symbol | Dušičky. Na koho dnes myslíš? |
| 89 | so 06.11.2027 | text na bílém | Nic není trvalé. Ani tohle. |
| 90 | st 10.11.2027 | hrací karta | Co bys chtěl/a, aby si o tobě lidé jednou pamatovali? |
| 91 | ne 14.11.2027 | černá | Malé kroky. Každý den. To je celé tajemství. |
| 92 | čt 18.11.2027 | útržek papíru | Rok s námi. Co si z něj bereš ty? |
