Welcome to the wcag-audit wiki!
<img width="1440" alt="Scherm­afbeelding 2024-10-27 om 02 39 51" src="https://github.com/user-attachments/assets/dd225812-7db0-48e2-8f3e-ff179795db3c">

Voor de WCAG Audit deeltaak heb ik de website van mijn plaatselijke voetbalclub getest. De test kwam uit op een accessibility van 60%.
Lighthouse test
Problemen:
kleurencontrast scoort geen voldoende, hier hebben mensen die kleurenblind zijn een nadeel. Ik zou dit zelf oplossen door op internet te kijken naar een contrast generator om zo te kijken welke kleurencontrasten een voldoende scoren.
Sommige plaatjes hebben geen 'alt' hierdoor kunnen blinde mensen niet weten hoe het plaatje eruit zien omdat de reader het plaatje niet kan beschrijven. Ik zou dit in de code veranderen door een duidelijke korte omschrijving van het plaatje te geven.

Goede uitkomsten:
Er worden voor lijsten alleen <li's> gebruikt. Die <li's> zijn vervolgens allemaal 'gecontained' met <ul>, <ol> of <menu>.
Document heeft een <title> element.

Handmatige checklist
Volgens de checklist van A11Y kan je goed kijken of de website toegankelijk is. Er staat een hele lijst met koppen, die koppen bevatten weer lijstjes zodat je op elk aspect handmatig kan checken of de website toegankelijk is