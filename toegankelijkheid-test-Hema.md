# Hema
![image](https://github.com/Seijno/all-human-wcag-audit/assets/104066080/a555a2a5-9543-4de4-a32a-2008552fcb9b)


## Inleiding
Voor dit test rapport heb ik de Hema gekozen om te testen voor de toegankelijkheid van de site.

De volledige analysering is gedaan door de google Lighthouse extension en kwam met een verbazingwekkende 68% toegankelijkheid score. In dit rapport ga ik doorlopen wat er is gevonden en wat ze kunnen verbeteren.

![image](https://github.com/Seijno/all-human-wcag-audit/assets/104066080/b1673b39-028a-47d8-93c7-e7f631e25406)

## inhoudsopgaven
* screenreaders
* Slechtziende
* Code structuur
* Keyboard test
* kleur contrast test
* Bron vermelding

## Screenreaders

Één van de grootste verbeterpunten van de toegankelijkheid voor de hema is Voor hun blinde publiek. Op dit moment kunnen blinde klanten verward worden door de screen reader, dit komt omdat in de code sommige buttons bijvoorbeeld ook "button" heten in plaats van een gepaste naam voor de functie van de knop.

Ook images hebben geen goede of zelfs bij sommige geen alt text. Als ze wel een alt text hebben toegevoegd dan is het niet goed bijvoorbeeld:
 
![image](https://github.com/Seijno/all-human-wcag-audit/assets/104066080/31a3419e-93c4-43fc-ac5f-9b92f13021b8)

(ter context, dit gaat over Halloween spullen)

## Slechtziende

Dit kopje geld voor zowel slechtziende als mensen die kleurenblind zijn. Op dit moment krijgen slechtziende niet de mogelijkheid om in te zoomen:

![image](https://github.com/Seijno/all-human-wcag-audit/assets/104066080/bfa02808-7c4e-4d0b-aeb8-f6170975ba76)

Ook word er geen rekening gehouden met mensen die kleurenblind zijn. Zo zijn er kleine texten die niet duidelijk ervaren kunnen worden door deze mensen en bied het geen optie voor een ander kleurenschema.

![image](https://github.com/Seijno/all-human-wcag-audit/assets/104066080/b639abab-2329-47d1-8331-65b3aff75ffc)

## Code structuur

In de code worden vaak classen gebruikt, helemaal niet erg natuurlijk... tenzij je het op deze manier gaat doen:

![image](https://github.com/Seijno/all-human-wcag-audit/assets/104066080/9fd19abc-6e21-4262-ba00-a44bf2b95e81)

Verder heeft ook de nav problemen met de id's hierbij krijgt niet elk stukje zijn eigen id, dit gaat voor problemen zorgen.

## Keyboard test

Tijdens deze test word er de hele tijd op de tab knop gedrukt met de vraag of zo door de site heen genavigeerd kan worden. In dit geval was dit niet aan de hand, de site laat nergens zien waar de bezoeker is op de site tijdens drukken op de tab knop.

## kleur contrast test

Voor deze test heb ik zelf onderzoek gedaan naar de hema site voor de kleur contrasten en of ze voldoen aan de AA eis (4,5:1), hier mijn bevindingen.

### Goed contrast

![image](https://github.com/Seijno/all-human-wcag-audit/assets/104066080/e1b18962-c9ae-4dfb-926b-9c1910ffc802)

(5,2:1)

![image](https://github.com/Seijno/all-human-wcag-audit/assets/104066080/704a626c-8f07-4d48-b830-4453bdee01a4)

(12,8:1)

![image](https://github.com/Seijno/all-human-wcag-audit/assets/104066080/58053633-7dd5-4684-8191-9cbccec184ae)

(4,8:1)

### slechte contrast
![image](https://github.com/Seijno/all-human-wcag-audit/assets/104066080/cb703fec-0d2f-404c-9e9b-89a6e46daaa8)

(4,3:1)

![image](https://github.com/Seijno/all-human-wcag-audit/assets/104066080/1cbc8037-153a-4d4d-b86d-8b53c62f06ac)

(2,7:1)

![image](https://github.com/Seijno/all-human-wcag-audit/assets/104066080/456591cc-c69c-4b5b-a8a9-6b54a5a4eb6b)

(3,3:1)


## Bron vermelding

* Hema: https://www.hema.nl/?gclid=Cj0KCQjw4bipBhCyARIsAFsieCwYtJ1xQtt3SoBCiPB8r-RfflDn95uv0PeE7foNZjPzrnsCguuKf98aAtGaEALw_wcB&gclsrc=aw.ds

* Het volledige rapport: https://googlechrome.github.io/lighthouse/viewer/?psiurl=https%3A%2F%2Fwww.hema.nl%2F%3Fgclid%3DCj0KCQjw4bipBhCyARIsAFsieCwYtJ1xQtt3SoBCiPB8r-RfflDn95uv0PeE7foNZjPzrnsCguuKf98aAtGaEALw_wcB%26gclsrc%3Daw.ds&strategy=mobile&category=performance&category=accessibility&category=best-practices&category=seo&category=pwa&utm_source=lh-chrome-ext

* Lighthouse extension: https://chrome.google.com/webstore/detail/lighthouse/blipmdconlkpinefehnmjammfjpmpbjk
