# Specifikace – svatební web v1

## Obsah a funkce
- Český statický web: Jana Crhová a Martin Šlemr, 1. 5. 2027, sobota.
- Úvod: jména, datum, čas 11:30, Vila Barbora a tři zástupné fotografie.
- Navigace: úvod, program, místo svatby a potvrzení účasti pomocí kotev na jedné stránce.
- Program: svatební obřad v 11:30; další položky budou doplněny později.
- Místo: Vila Barbora, Hořičky 77, 552 05; interaktivní mapa OpenStreetMap se značkou (50.44782, 15.99720) převzatou ze schválené předlohy; odkazy na Mapy.com a web vily.

- Pod místem svatby je samostatná sekce s nadpisem „Další info brzy doplníme“.
- Potvrzení účasti přes Formspree do 31. ledna 2027. Jedna odpověď za pozvánku, povinné jméno odpovídající osoby a volba účasti. Při kladné odpovědi jsou povinná jména přítomných dospělých (včetně případného doprovodu) a počet dětí s výchozí hodnotou 0. Stravovací požadavky, kontaktní e-mail a vzkaz jsou nepovinné.

## Vzhled
- Schválená předloha je základem implementace. Papírově krémové pozadí (#faf8f3), tmavý text (#383633), tlumená červená (#a84e45).
- Georgia pro hlavní text, systémové bezpatkové písmo pro navigaci a drobné popisky.
- Tři mírně natočené rámy (-7°, 3°, 8°) s různými odstíny, realistickými stíny a SVG zástupnými obrázky; ponechat do dodání vlastních fotografií.
- Zachovat ručně kreslené postavičky, srdce, rozestupy a členění předlohy.
- Responzivní rozvržení od malých mobilů; kompaktní varianta do 550 px.

## Technické požadavky a akceptace
- HTML5, CSS3, žádný JavaScript, npm, framework, build ani backend.
- Relativní lokální cesty; kompatibilita s GitHub Pages pod /wedding-web/.
- Ověřit šířky 360, 390, 768 a 1440 px, bez vodorovného přetékání, funkční kotvy a externí odkazy, načtení CSS a mapy.
- Mapa je externí služba; její dostupnost závisí na připojení návštěvníka.
- Obě varianty RSVP odesílají HTML `POST` na stejnou veřejnou adresu formuláře ve Formspree. Formspree zajišťuje filtraci spamu, formuláře obsahují skryté pole `_gotcha`.
- Pro zapnutí odesílání nastav veřejnou Formspree adresu jako atribut `action` obou RSVP formulářů v `index.html`. Poté smaž odstavec `rsvp-status` a atributy `disabled` a `aria-describedby` z obou odesílacích tlačítek.
- Nasazení stávajícím GitHub Actions workflow po začlenění do main.
