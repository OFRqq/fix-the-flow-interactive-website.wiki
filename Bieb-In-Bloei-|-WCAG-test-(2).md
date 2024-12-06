# Bieb In Bloei
WCAG toegankelijkheidstest op [Bieb In Bloei](https://ofrqq.github.io/fix-the-flow-interactive-website) (iphone compatibility max768px) volgens de [WCAG instructies](https://github.com/fdnd-task/wcag-audit/blob/main/docs/INSTRUCTIONS.md)
***
![image](https://github.com/user-attachments/assets/d6d54430-4f7d-470b-b1c5-168d50ceaea5)<br>
_Tweede Lighthouse test op deze website, een score van **100**_
## oplossingen
Oplossingen na de eerste lighthouse test
***
### Namen en Labels
* Namen en Labels zijn [toegepast](https://github.com/OFRqq/fix-the-flow-interactive-website/commit/bf58e01bed81fe20880a56f60adfe247dcbcb4f8) op afbeeldingen en links
### Contrast
**De contrastverhouding van achtergrond- en voorgrondkleuren is niet voldoende**
* Contrast is verbeterd en [toegepast](https://github.com/OFRqq/fix-the-flow-interactive-website/commit/0c513b385ba4dfbb0f6ed0462a355e4f630756ec), de [before](https://webaim.org/resources/contrastchecker/?fcolor=F9E9C2&bcolor=FF8D06) en [after](https://webaim.org/resources/contrastchecker/?fcolor=491B02&bcolor=FF8D06)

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