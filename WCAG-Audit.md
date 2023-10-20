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



Gekozen website: https://www.intertoys.nl/