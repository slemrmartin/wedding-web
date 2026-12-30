# Specifikace – svatební web v1

## Obsah a funkce
- Český statický web: Jana Crhová a Martin Šlemr, 1. 5. 2027, sobota.
- Úvod: jména, datum, čas 11:30, Vila Barbora a tři dodané fotografie. Zleva jsou v pořadí IMG_20230409_144034, IMG_20250105_142413 a IMG_20230616_184329.
- Mezi údaji o svatbě a galerií je slogan „Dva prsteny. Jedno pouto. Společná cesta.“ ve zlatohnědé kurzívě.
- Navigace vede pomocí kotev na úvod, program, místo svatby, ubytování, dopravu, dress code, svatební dary a potvrzení účasti. Horní lišta zůstává viditelná při posouvání stránky. Pod 900 px se odkazy rozbalují přes ikonu se třemi čárkami a nápisem Menu. Po výběru kapitoly se menu zavře.
- Program: příjezd svatebních hostů od 10:30 a svatební obřad v 11:30. Za časovým rozpisem je věta „Další program bude překvapení“.
- Místo: Vila Barbora, Hořičky 77, 552 05; interaktivní mapa OpenStreetMap se značkou (50.44782, 15.99720) převzatou ze schválené předlohy; odkazy na Mapy.com a web vily.

- Pod místem svatby následují sekce Ubytování, Doprava tam a zpět, Dress code a Svatební dary, v tomto pořadí.
- Ubytování pro hosty z daleka je k dispozici ve Vile Barbora a v penzionu v Hořičkách. Podrobnosti se domlouvají individuálně a stanování u vily není možné.
- Pro neubytované hosty, zejména Dvoráky, je zajištěn rozvoz autem nebo taxíkem s řidičem.
- Dress code je Elegant Chic. Doporučené je slavnostní oblečení v jemných, přírodních a tlumených odstínech a pohodlná obuv pro venkovní část svatby. Hosté mají přijít v tom, v čem jim bude dobře.
- Svatební dary: „Preferujeme spíš finanční příspěvek. Nové hrnce, peřiny po babičce a pět kávovarů neuplatníme :D“
- Za sekcí Svatební dary následuje patička se srdíčkem a textem „1. 5. 2027 · Už se na vás těšíme!“.
- Potvrzení účasti přes Formspree do 31. ledna 2027. Jedna odpověď za pozvánku, povinné jméno odpovídající osoby a volba účasti. Při kladné odpovědi jsou povinná jména přítomných dospělých (včetně případného doprovodu) a počet dětí s výchozí hodnotou 0. Kontaktní e-mail a vzkaz jsou nepovinné.
- Sekce potvrzení účasti je hned pod úvodem, před Programem. Karta nejprve nabízí volbu Ano nebo Ne. Po výběru zobrazí příslušný formulář. Vzkaz je ve sbalitelné části.

## Vzhled
- Úvod používá SVG ilustrace z HTML předlohy C v issue #11. Krémová mapa má jemnou strukturu papíru, zlaté prsteny, tečkovanou trasu a ilustrované zastávky. Zbytek webu má krémové pozadí (#f8f6f1), tmavý text (#383633) a tlumený červený akcent (#a84e45).
- Georgia pro hlavní text s náhradním písmem Noto Serif, systémové bezpatkové písmo pro navigaci a drobné popisky.
- Tři mírně natočené rámy (-7°, 3°, 8°) s různými odstíny a realistickými stíny. Fotografie jsou zmenšené, uložené ve formátu WebP a při zobrazení jemně tónované do teplých, tlumených barev.
- Pod rámečky zůstávají ručně kreslené postavičky, srdce a uvítací věta. Široká verze mapy má kompas a pět popisků „Začátek cesty“, „Společná masáž“, „Společné výlety“, „Společná Áďa“ a „Společný domov“. Pod mapou není nadpis.
- Pod 900 px se jména zobrazují na dvou řádcích, prsteny jsou v horních rozích a trasa vede po stranách k dolní zastávce.

## Technické požadavky a akceptace
- HTML5, CSS3, žádný JavaScript, npm, framework, build ani backend.
- Relativní lokální cesty; kompatibilita s GitHub Pages pod /wedding-web/.
- Ověřit šířky 360, 390, 768 a 1440 px, bez vodorovného přetékání, funkční kotvy a externí odkazy, načtení CSS a mapy.
- Mapa je externí služba; její dostupnost závisí na připojení návštěvníka.
- Obě varianty RSVP odesílají HTML `POST` na stejnou veřejnou adresu formuláře ve Formspree. Formspree zajišťuje filtraci spamu, formuláře obsahují skryté pole `_gotcha`.
- Nasazení stávajícím GitHub Actions workflow po začlenění do main.
