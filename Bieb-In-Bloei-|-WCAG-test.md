# Bieb In Bloei
WCAG toegankelijkheidstest op [Bieb In Bloei](https://ofrqq.github.io/fix-the-flow-interactive-website) (iphone compatibility max768px) volgens de [WCAG instructies](https://github.com/fdnd-task/wcag-audit/blob/main/docs/INSTRUCTIONS.md)
***
![image](https://github.com/user-attachments/assets/1d366a90-47d9-46dd-82f4-7cc16ae4d9fa)<br>
_Eerste Lighthouse test op deze website, een score van **73**_
## Problemen
problemen die zijn gevonden tijdens de lighthouse test
***
### Namen en Labels
**Afbeeldingselementen hebben geen [-alt]**
<br><br>![image](https://github.com/user-attachments/assets/39ee3e57-89f4-4216-9d4b-d0e55f6b1273) <br>
_Kan worden opgelost door een [-alt] toe te voegen in de html van de afbeelding die hem duidelijk beschrijft_
<br><br><br>
**Links hebben geen herkenbare naam**
<br><br>![image](https://github.com/user-attachments/assets/f1935a93-1696-4320-89fe-83db6d25504d) <br>
_Kan worden opgelost door een [-aria-label] toe te voegen in de html van de link die hem duidelijk beschrijft_
### Contrast
**De contrastverhouding van achtergrond- en voorgrondkleuren is niet voldoende**
<br><br>![image](https://github.com/user-attachments/assets/90fd410b-ac70-4bef-8dd4-6d9118eef7ac) <br>
_Kan worden opgelost door het contrast te verhogen, [lees meer](https://dequeuniversity.com/rules/axe/4.9/color-contrast)_
<br><br><br>
## Aanvullende items om handmatig te controleren
**Extra items vanuit de Lighthouse test die je handmatig kan controleren** <br>
***
* Interactive controls are keyboard focusable ?
* Interactive elements indicate their purpose and state ?
* The page has a logical tab order ?
* Visual order on the page follows DOM order ?
* User focus is not accidentally trapped in a region ?
* The user's focus is directed to new content added to the page ?
* HTML5 landmark elements are used to improve navigation ?
* Offscreen content is hidden from assistive technology ?
* Custom controls have associated labels ?
* Custom controls have ARIA roles ?
<br><br>_**Extra toegevoegd van [handmatige test](https://web.dev/articles/how-to-review?utm_source=lighthouse&utm_medium=devtools)**_<br><br>
* skiplink, een link die links boven komt zodat je gelijk naar de belangrijkste inhoud van de pagina gaat ?
* tab indicator die goed werkt van links naar rechts en boven naar onder (tabindex van -1) ?
* screenreader die werkt?
* aXe extension checken op laag contrast ?

***

**OFRqq**