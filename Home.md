Welcome to the wcag-audit wiki!

Ik heb de website van The American Book Center gekozen voor de WCAG-audit.

## Lighthouse Analyse
<img width="805" height="321" alt="Scherm­afbeelding 2025-10-13 om 12 02 36" src="https://github.com/user-attachments/assets/d1052cf4-e526-4e1d-8bfd-15f3e9d0a48a" />


<img width="799" height="325" alt="Scherm­afbeelding 2025-10-13 om 14 08 09" src="https://github.com/user-attachments/assets/48a64c93-368f-4024-bbda-7bf2bb5a2499" />

<img width="799" height="626" alt="Scherm­afbeelding 2025-10-13 om 14 08 43" src="https://github.com/user-attachments/assets/85b22ec9-805c-4ab3-b9aa-a634a37f39e7" />

Mensen die screenreaders gebruiken kunnen geen onderscheid maken tussen de verschillende buttons/links op een site.

<img width="799" height="641" alt="Scherm­afbeelding 2025-10-13 om 14 09 10" src="https://github.com/user-attachments/assets/52acf77c-66ee-4e44-8787-85add70b1d36" />

Een laag contrast zorgt ervoor dat het moeilijker is om verschil uit te kunnen maken tussen bv details, borders etc.

<img width="799" height="545" alt="Scherm­afbeelding 2025-10-13 om 14 09 33" src="https://github.com/user-attachments/assets/c3e2bd75-6ac9-43de-98f5-72ff939d8bda" />

Ook bij `<li>` elements hebben screen readers een manier van lezen. Om een list te laten gelden moet er een parents element zijn(`<ul> `of `<ol>`) met een child element(`<li>`). 


<img width="799" height="623" alt="Scherm­afbeelding 2025-10-13 om 14 09 57" src="https://github.com/user-attachments/assets/4136a2c7-6c2c-4beb-a38a-feb8699478ef" />

Touch targets moeten groot genoeg zijn en genoeg ruimte hebben dat er niet per ongeluk een andere target geactiveerd kan worden. Ze moeten minstens 24px in grootte zijn.


<img width="799" height="399" alt="Scherm­afbeelding 2025-10-13 om 14 10 17" src="https://github.com/user-attachments/assets/7fae6e9c-8066-4730-9cb8-3f86e69b815f" />

Er is geen hiërarchische order in de `<h>` elementen. Er is een `<h4>` en een `<h6>` in de HTML.


## Additional Items to check manually
### Keyboard navigation

<img width="799" height="125" alt="Scherm­afbeelding 2025-10-13 om 14 16 12" src="https://github.com/user-attachments/assets/598bac04-adf1-43f3-a270-cdf18010423a" />
<img width="799" height="125" alt="Scherm­afbeelding 2025-10-13 om 14 16 36" src="https://github.com/user-attachments/assets/8cd52414-2845-48e4-870c-7e2c1311098a" />

Je kan door de website heen tabben. Er is ook een focus te zien waar je bent. Het contrast met de kleur van de header is niet heel groot, hij valt nu niet heel erg op.

<img width="2886" height="1557" alt="image" src="https://github.com/user-attachments/assets/9ea0d2b1-9e26-427f-82e5-06b7f283d354" />
<img width="799" height="125" alt="Scherm­afbeelding 2025-10-13 om 14 16 57" src="https://github.com/user-attachments/assets/c9cbbb38-cf6a-49f1-a797-be77c8c4c758" />

<img width="799" height="125" alt="Scherm­afbeelding 2025-10-13 om 14 17 23" src="https://github.com/user-attachments/assets/fcf4fa0d-a58f-4849-a37e-14b87d38de24" />

<img width="1006" height="601" alt="Scherm­afbeelding 2025-11-01 om 23 23 18" src="https://github.com/user-attachments/assets/7dfb94f4-d141-476c-aed2-e9ad14f6eb12" />

Bovenaan de site volgt de tab een logische volgorde(van links naar rechts), maar als je naar beneden gaat verspringt ie naar een element in het midden.

<img width="1006" height="601" alt="Scherm­afbeelding 2025-11-01 om 23 25 44" src="https://github.com/user-attachments/assets/73ea9784-8c3b-4463-a58e-ec43b7c1160f" />


<img width="799" height="125" alt="Scherm­afbeelding 2025-10-13 om 14 18 10" src="https://github.com/user-attachments/assets/2de7ca80-91d2-487c-b3b3-45e21a11aceb" />

https://github.com/user-attachments/assets/b7937f9d-a305-492b-84c5-6902b90a62ee

Door gebruik te maken van de SHIFT+TAB toetsen kan je terug tabben.

### Interactive elements
<img width="799" height="125" alt="Scherm­afbeelding 2025-10-13 om 14 19 53" src="https://github.com/user-attachments/assets/6914d2dc-b2d1-4f35-9a8f-75d18f91ca9b" />
<img width="247" height="88" alt="Scherm­afbeelding 2025-11-01 om 22 59 37" src="https://github.com/user-attachments/assets/120b319e-4cb1-4f70-a738-04b5945f6243" />

Bij a-elements en buttons is er een :focus en een :hover aanwezig. Op eerste gezicht valt er niet te onderscheiden tussen buttons, links en non-interactive elements.

### Headings en Landmarks
<img width="799" height="125" alt="Scherm­afbeelding 2025-10-13 om 14 25 18" src="https://github.com/user-attachments/assets/45ef5632-0235-4b1b-b7df-dd9f3a835f60" />


De site van ABC maakt gebruik van de Header, Nav, Footer en Form
<img width="799" height="110" alt="Scherm­afbeelding 2025-10-13 om 14 25 35" src="https://github.com/user-attachments/assets/f695fbef-5d78-4f66-ad0f-4056650fadb6" />

De login-dropdown is hidden van de keyboard nav en de screenreader.
<img width="799" height="127" alt="Scherm­afbeelding 2025-10-13 om 14 25 52" src="https://github.com/user-attachments/assets/e172e5cf-bac0-486f-8460-6e611039f3bb" />

In de CSS wordt er niet veel gebruik gemaakt van de tabindex, JavaScript wel.
<img width="796" height="111" alt="Scherm­afbeelding 2025-10-13 om 14 26 17" src="https://github.com/user-attachments/assets/14c302e6-5424-4825-94fd-8546a540764d" />

Door gebruik te maken can de Google Chrome DevTools heb ik de ARIA-attributes kunnen vinden. Er wordt vooral gebruik gemaakt van role:, aria-label en aria-hidden.


### Screenreader


https://github.com/user-attachments/assets/284d6aaa-f96b-49eb-a365-cf84eed362e3


