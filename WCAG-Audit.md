## Lighthouse test (automatic)

![Accessibility percentage](https://github.com/Belkace1/all-human-wcag-audit/assets/59538876/c06ad207-588c-4e94-b0a8-d67d6f1b0bd2)

Voor het thema toegankelijk gingen we aan de slag met het vinden van slecht scorende websites. Dit deden wij door gebruik te maken van de lighthouse test. Na het bezoeken van meerdere websites heb ervoor gekozen om Intertoys te analyseren. Dat komt omdat ik meerdere websites vond met 75% score en hoger, maar Intertoys had een lagere score met 69%.

![Accessibility issues](https://github.com/Belkace1/all-human-wcag-audit/assets/59538876/5a8fbe19-253d-48f3-944e-1ec93316b02d)
![Accissibility issues](https://github.com/Belkace1/all-human-wcag-audit/assets/59538876/f03ef484-94b7-40a7-b22b-86bf98a88a73)

Nadat ik de lighthouse test heb gebruikt, ben ik gaan checken op de issues die tevoor zijn gekomen. De eerste issues zijn de ARIA roles die hun children roles nodig hebben. Deze zijn niet goed in code geschreven waardoor de ervaring van de klanten gehinderd wordt door het gebrek van assistive technology. Hierdoor werken functies zoals screen readers niet. 

Verder kan de semantics van de websites verbeterd worden door een alt attribute te geven aan foto's en unique link namen te geven. Hierdoor kan de ervaring voor iemand die een screen reader gebruikt beter worden. Als de namen niet gegeven worden dan kan de screen reader gebruiker niet weten waar de links en foto's over gaan. Daarnaast is de contrast ratio van de website slecht. Tekst met een low contrast ratio is vaak heel moeilijk te zien. Intertoys maakt gebruik van rode kleuren op een wit achtergrond. Dat is niet goed omdat als rood een heel licht kleur is als het zwart wit wordt gemaakt.

Bij de navigatie aspect zijn er ook issues. De ID namen zijn niet uniek waardoor ze niet duidelijk en zichtbaar zijn voor ondersteunende technologieën. Daarnaast zijn de heading elements niet in opeenvolgend aflopende volgorde. Hierdoor is de pagina moeilijker om door te navigeren.

Ten slotte is er bij de tables and lists ook issues. Bij een lijst die geldig is moet er een parent element zijn (ul of ol elements) en child elementen (li element). Dit is bij intertoys niet het geval.

## Manual test:
![image](https://github.com/Belkace1/all-human-wcag-audit/assets/59538876/6d640645-cc6e-4b8b-a401-fb3de785939c)

Interactive controls are keyboard focusable: 
Bij deze test moest ik checken wat er zou gebeuren als ik tab klik wanneer ik de website open heb. Als ik op tab klik gebeurt er helemaal niks op de website van Intertoys. Dit is natuurlijk niet goed omdat de gebruiker dan niet duidelijk kan zien waar ze zijn als ze naar een ander afdeling willen springen. Ook is het een probleem als de css niet werkt of als iemand op dat moment alleen gebruik maakt van een keyboard en geen muis.

Interactive elements indicate their purpose and state: 
Hierbij kijken we of je interactieve elementen kan bereiken door tab te gebruiken en of dit wel makkelijk te zien is. Dit is niet het geval bij Intertoys, als je op tab klikt gebeurt er niks.

The page has a logical tab order: Hierbij moest ik kijken of de orde van tab wel in goede volgorde is. Over het algemeen moet de focus de leesvolgorde volgen, van links naar rechts, van boven naar beneden op uw pagina. Als ik op tab klik dan zie ik niks gebeuren, wel zie ik onderaan een link veranderen van naam. Dit betekent dat de tab button naar een andere deel van de website stuurt. Het volgt de volgorde door bovenaan te beginnen van links naar rechts, alleen zijn de linknamen vaag en is het niet visueel te zien waar je echt bent. 
![image](https://github.com/Belkace1/all-human-wcag-audit/assets/59538876/57509ecb-3c31-4de5-aa94-839725b4cd17)

Visual order on the page follows DOM order: De volgorde van de tab is in logische orde waardoor de visual order van de DOM order ook goed is. De tab button lijdt niet naar een plek dat buiten het scherm is.

User focus is not accidentally trapped in a region: De bedoeling is om te kijken of de tab button blijft hangen bij een deel van de website. Dit is niet het geval bij Intertoys waardoor de website een klein beetje meer accessible is.

The user's focus is directed to new content added to the page: Hierbij is het de bedoeling dat je kan zien wanneer je bij een nieuwe pagina bent en dat het duidelijk is voor mensen die een screenreader gebruiken. Dit is het geval omdat je bij Intertoys altijd terug kan gaan naar home als je op een andere pagina bent.

## Feedback presentatie:
Het is handig om te kijken naar de code die aangegeven wordt als issue bij de lighthouse test. Hierbij is het makkelijker om te zien wat er fout is gegaan en kan je het ook beter begrijpen. Een voorbeeld hiervan:
![image](https://github.com/Belkace1/all-human-wcag-audit/assets/59538876/6d2063d8-c03f-4050-83fc-c87891a049e8)

Daarnaast werd ik ook verteld om een screenreader te gebruiken om te zien hoe de website werkelijk reageert op een screenreader. Zo kan je zien hoe accessible een website is. Ten slotte is het handig om wat meer conclusies te trekken uit de gevonden issues.




Gekozen website: https://www.intertoys.nl/