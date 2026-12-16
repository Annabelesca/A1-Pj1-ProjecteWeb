# Pet&Co – Projecte Web

**Llenguatge de marques (DAM1B_0373_LLM)** · Annabel Pizarro López
Cicle formatiu de Desenvolupament d'Aplicacions Multiplataforma · Institut Francesc Vidal i Barraquer, Tarragona · Professora: Belén Aznar Margalef · 2026/12

Web: https://annabelesca.github.io/A1-Pj1-ProjecteWeb/

## Índex

1. [Contextualització i justificació](#1-contextualització-i-justificació)
2. [Prototipat](#2-prototipat)
3. [Metadades](#3-metadades)
4. [Semàntica](#4-semàntica)
5. [Estils i responsive](#5-estils-i-responsive)
6. [Validació](#6-validació)
7. [LOPD i RGPD](#7-lopd-i-rgpd)
8. [Allotjament web](#8-allotjament-web)
9. [Webgrafia](#9-webgrafia)

## 1. Contextualització i justificació
La web és la de Pet&Co, l'empresa fictícia que ja vaig definir i implantar a Odoo en el projecte RA2 d'Estudi i implantació dels sistemes ERP, CRM i BI. Pet&Co és una empresa mitjana, amb 40 persones i 8 departaments, dedicada a la comercialització de productes per a animals de companyia (alimentació, accessoris i higiene per a gossos, gats i petits animals). Ven a través d'una tenda física a Tarragona i d'una botiga en línia que serveix comandes a tot Espanya, i disposa d'un magatzem logístic i d'una oficina. Els seus clients són particulars propietaris d'animals, protectores i petites clíniques veterinàries dels voltants.

La web és la presentació pública de l'empresa i dona suport a la botiga en línia. Té 5 pàgines, quatre de contingut i la política de privacitat, amb els objectius següents:

- **Inici**: Es presenta Pet&Co i les últimes notícies

- **Events**: Es dona a conèixer la fira d'adopció organitzada per Pet&Co el 23 de desembre de 2026 al Parc del Francolí, amb la taula d'activitats, fotos, vídeo i un formulari d'inscripció

- **Qui som**: Es presenten els fundadors, la Mara formal i la Mara informal, i s'enllaça amb els seus proveïdors

- **Contacte**: Es faciliten les dades de contacte, un formulari i un mapa per arribar a la tenda de Tarragona

- **Política de privacitat**: S'explica com es tracten les dades personals i les galetes, i s'enllaça des del peu de totes les pàgines

## 2. Prototipat
Els prototips són wireframes de baixa fidelitat fets amb draw.io. Hi ha les 4 pàgines en 3 mides (ordinador, tauleta i mòbil), 12 dibuixos en total. La política de privacitat només conté text i no s'ha prototipat.

| Pàgina   | Contingut                                                                                        | Canvis en tauleta i mòbil                                                                                        |
|----------|--------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|
| Inici    | Dues seccions, últimes notícies i avís de galetes                                                | Les notícies passen sota les seccions                                                                            |
| Events   | Fira d'adopció: introducció, 2 fotos, vídeo, taula i llista d'activitats, formulari d'inscripció | Les columnes s'apilen                                                                                            |
| Qui som  | Fotos i descripcions dels fundadors (la Mara formal i la Mara informal), enllaç a proveïdors     | En mòbil, una columna: foto i descripció de cada fundador una sota l'altra. A tauleta i ordinador, dues columnes |
| Contacte | Dades de contacte, formulari de contacte i mapa                                                  | Dades, formulari i mapa apilats                                                                                  |

A la pàgina d'Events, a la versió d'ordinador, he reorganitzat les caixes respecte al prototip: les dues fotos queden apilades a l'esquerra, el vídeo ocupa les altres dues columnes, i la taula, la llista d'activitats i el formulari ocupen tot l'ample. Amb el contingut real, el disseny original deixava espais buits grans i no quedava visualment atractiu. Així s'aprofita millor la pantalla i la lectura és més ordenada, sense canviar l'ordre de lectura. Un prototip és un punt de partida que es pot ajustar durant el desenvolupament, per això es conserven els dos dissenys a la carpeta de prototips: el disseny original i l'alternatiu, amb Events actualitzat.

A totes les pàgines hi ha un header amb menú (nav) i dades de l'empresa, i un footer amb enllaç a la política de privacitat i a galetes. En mòbil el menú es resumeix en un botó «☰». Els formularis inclouen la casella d'acceptació de la política de privacitat. A la implementació hi ha tres diferències respecte al prototip: el footer només enllaça la política de privacitat (que ja explica les galetes), l'avís de galetes surt a totes les pàgines (al prototip només a Inici) i, com que no es fa servir JavaScript, el menú de mòbil no es plega en un botó «☰»: els enllaços es mostren sencers i baixen de línia quan no hi caben. Les etiquetes «Fundador1» i «Fundador2» del prototip corresponen a la Mara formal i a la Mara informal.

### 2.1 Catàleg d'eines de prototipat
<table>
<colgroup>
<col style="width: 16%" />
<col style="width: 25%" />
<col style="width: 16%" />
<col style="width: 40%" />
</colgroup>
<thead>
<tr class="header">
<th>Eina</th>
<th>Tipus</th>
<th>Cost</th>
<th>Punts forts</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>draw.io[4]</td>
<td>Diagrames i wireframes</td>
<td>Gratuït</td>
<td><p>No cal compte</p>
<p>Exporta a PDF i PNG i pot tenir diverses pàgines per fitxer</p></td>
</tr>
<tr class="even">
<td>Figma[5]</td>
<td>Disseny d'UI i prototips interactius</td>
<td>Gratuït amb límits</td>
<td>Prototips clicables</td>
</tr>
<tr class="odd">
<td>Canva</td>
<td>Disseny gràfic general</td>
<td>Gratuït amb límits</td>
<td>Intuïtiu i moltes plantilles disponibles</td>
</tr>
<tr class="even">
<td>Paper i llapis</td>
<td>Esbós manual</td>
<td>Gratuït</td>
<td>Immediat per a la primera idea</td>
</tr>
<tr class="odd">
<td>Penpot[6]</td>
<td>Disseny d'UI i prototips interactius</td>
<td>Lliure i gratuït</td>
<td>Treballa amb flex i grid de CSS, i això facilita passar el disseny a codi</td>
</tr>
<tr class="even">
<td>Balsamiq[7]</td>
<td>Wireframe de baixa fidelitat</td>
<td>$16/mes</td>
<td>Ràpid per fer esbossos sense distreure's amb el disseny</td>
</tr>
</tbody>
</table>

L'eina escollida per fer el prototipat d'aquest projecte és draw.io \[4\]. És gratuïta, no cal compte, em permet tenir moltes vistes en un sol fitxer i permet exportar els diagrames a PNG i/o PDF. A més, com que al cicle formatiu es fa servir en algunes assignatures, ja la tinc a mà.

He valorat Figma, que permet fer prototips clicables i veure el codi CSS dels elements, però per a uns wireframes de baixa fidelitat no necessito interactivitat, i draw.io em permetia treballar sense compte i amb moltes vistes en un sol fitxer.

## 3. Metadades
Totes les pàgines compartiran algunes metadades:

| Metadada                                                                 | Per a què serveix                       |
|--------------------------------------------------------------------------|-----------------------------------------|
| \<html lang="ca"\>                                                       | Indica l'idioma                         |
| \<meta charset="UTF-8"\>                                                 | Perquè es vegin bé els accents i la "ç" |
| \<meta name="viewport" content="width=device-width, initial-scale=1.0"\> | Per al responsive en mòbil i tauleta    |
| \<meta name="author" content="Annabel Pizarro"\>                         | Autor de la web                         |
| \<link rel="icon" ...\>                                                  | Icona de la pestanya                    |

I algunes metadades són diferents a cada pàgina. El títol (\<title\>) i la descripció (\<meta name="description"\>) són les que mostra el cercador als resultats, i per això expliquen el contingut concret de cada pàgina.

| Pàgina                 | Títol                                          | Descripció                                                                                                                                   |
|------------------------|------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| Inici                  | Pet&Co, tot per als teus animals               | Botiga d'articles per a mascotes a Tarragona, amb tenda física i botiga en línia                                                             |
| Events                 | Pet&Co, anima't a participar                   | Botiga d'articles per a mascotes a Tarragona, amb tenda física i botiga en línia. Vine a passar un dia amb nosaltres                         |
| Qui som                | Pet&Co, descobreix les cares darrere de Pet&Co | Botiga d'articles per a mascotes a Tarragona, amb tenda física i botiga en línia. Descobreix els fundadors                                   |
| Contacte               | Pet&Co, posa't en contacte                     | Botiga d'articles per a mascotes a Tarragona, amb tenda física i botiga en línia. Posa't en contacte amb nosaltres per a qualsevol consulta. |
| Política de privacitat | Pet&Co, ens preocupa la teva privacitat        | Protegim la teva privacitat i no utilitzem galetes de seguiment ni de publicitat. Aquesta web és un projecte acadèmic de demostració.        |

El marcatge schema.org (dades estructurades) s'explica a l'apartat *<u>4. Semàntica</u>*

| Eina                                   | Tipus         | Cost                    | Punts forts                                                                                             |
|----------------------------------------|---------------|-------------------------|---------------------------------------------------------------------------------------------------------|
| Meta Tag Generator (W3Schools) \[9\]   | Metaetiquetes | No ho indica la pàgina  | Genera metaetiquetes HTML per a SEO i xarxes socials (Open Graph i Twitter Cards).                      |
| Meta Tag Generator (Elfsight) \[10\]   | Metaetiquetes | Gratuït, sense registre | Dona les etiquetes bàsiques de SEO, Open Graph i Twitter Cards, amb control de longitud mentre escrius. |
| Meta tag generator (OpenReplay) \[11\] | Metaetiquetes | No ho indica la pàgina  | Mostra una vista prèvia de Google i de xarxes socials i tot s'executa al navegador.                     |

## 4. Semàntica
La semàntica fa que el cercador (i els lectors de pantalla) entenguin què és cada part de la web. Ho he fet de dues maneres: amb HTML semàntic i amb schema.org.

### 4.1 HTML semàntic
Totes les pàgines segueixen la mateixa estructura: un header amb el menú (nav) i les dades de l'empresa, un main amb un únic h1 i un footer amb l'enllaç a la política de privacitat. He fet servir section només per als blocs que tenen un títol propi (h2) i div per als contenidors que no en tenen, perquè així ho recomana l'HTML5 i ho comprova el validador del W3C. A Inici, les notícies van en un aside, perquè són contingut complementari. A més: lang="ca", alt a totes les imatges, aria-label als vídeos (que no admeten alt), caption, thead i tbody a la taula, i label for, fieldset i legend als formularis.

### 4.2 Schema.org
He fet servir microdades (itemscope, itemtype, itemprop):

<table>
<colgroup>
<col style="width: 21%" />
<col style="width: 17%" />
<col style="width: 31%" />
<col style="width: 29%" />
</colgroup>
<thead>
<tr class="header">
<th>Pàgina</th>
<th>Tipus</th>
<th>Què indica</th>
<th>Justificació</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Totes (capçalera)</td>
<td>PetStore</td>
<td>Nom, horari, telèfon i correu</td>
<td>Pet&amp;Co és una botiga d'articles per a mascotes, i schema.org té un tipus propi per a aquest negoci</td>
</tr>
<tr class="even">
<td>Inici</td>
<td>PetStore</td>
<td>Les dades de l'empresa</td>
<td>Presenta el negoci i les notícies. Amb el PetStore de la capçalera n'hi ha prou</td>
</tr>
<tr class="odd">
<td>Events</td>
<td>PetStore i Event</td>
<td>Nom, descripció, data i lloc</td>
<td>Parla d'un esdeveniment concret amb data i lloc, que és el que descriu el tipus Event</td>
</tr>
<tr class="even">
<td>Qui som</td>
<td><p>PetStore i</p>
<p>AboutPage</p></td>
<td>Nom de la pàgina</td>
<td>Schema.org té un tipus pensat per a les pàgines que presenten qui hi ha darrere d'una web o empresa</td>
</tr>
<tr class="odd">
<td>Contacte</td>
<td>PetStore</td>
<td>Les dades de l'empresa</td>
<td>Facilita telèfon, correu i mapa. Les dades de contacte ja són al PetStore de la capçalera, i no he marcat res més per no repetir informació</td>
</tr>
<tr class="even">
<td>Política de privacitat</td>
<td><p>PetStore i</p>
<p>WebPage</p></td>
<td>Nom de la pàgina</td>
<td>No hi ha un tipus específic per a polítiques de privacitat, així que he fet servir el genèric WebPage</td>
</tr>
</tbody>
</table>

Com a referència de propietats he consultat el generador de TechnicalSEO.com \[8\]. Per comprovar el resultat he fet servir el validador de schema.org \[12\].

Les captures de la validació (Schema.org) es troben a la carpeta Validacio del fitxer ZIP.

## 5. Estils i responsive
### 5.1 Enllaç i organització del CSS
Totes les pàgines enllacen el mateix full d'estils amb \<link rel="stylesheet" href="css/estils.css"\> dins del head. Així, qualsevol canvi d'aspecte es fa en un sol lloc. El fitxer està organitzat en seccions numerades i comentades: tipografies, base, caixes comunes, capçalera i menú, avís de galetes, grids de cada pàgina, formularis, taula, i finalment els blocs de tauleta i d'ordinador.

### 5.2 Selectors i disseny
He fet servir selectors d'element (body, h1...), de classe (.seccio, .miniTitol...), d'id (#Capcalera_sticky) i selectors agrupats amb comes per aplicar el mateix estil a diversos elements. Per a la maquetació he fet servir CSS grid (amb grid-template-areas, per col·locar cada bloc a la seva zona) i flex (menú, botons de ràdio i caselles). Les tipografies (PT Serif) estan allotjades al projecte amb @font-face, amb una paleta pròpia de verd, crema i taronja per a l'avís de galetes.

Inicialment havia fet servir section per a més blocs, però el validador del W3C va donar l'advertència "Section lacks heading" als que no tenen títol, i els vaig canviar per div. Com que el CSS selecciona per classe i no per etiqueta, l'aspecte de la web no va canviar.

### 5.3 Responsive
He fet el disseny mobile-first: els estils base són els del mòbil (una sola columna) i s'amplien amb dues media queries:

| Mida      | Condició          | Què canvia                                                            |
|-----------|-------------------|-----------------------------------------------------------------------|
| Mòbil     | Per defecte       | Una columna, capçalera no sticky (perquè si no tapa tota la pantalla) |
| Tauleta   | min-width: 768px  | Dues columnes a les pàgines amb grid                                  |
| Ordinador | min-width: 1024px | Tres columnes a Events, capçalera sticky                              |

He triat aquests dos punts de ruptura perquè corresponen a les amplades típiques de tauleta (768px) i d'ordinador portàtil (1024px). A més, les eines de desenvolupador de Chrome permeten comprovar ràpidament aquestes mides.

## 6. Validació
He validat les cinc pàgines amb el validador HTML del W3C \[13\] i el full d'estils amb el validador CSS \[14\]. Totes passen sense errors ni advertències. Als primers resultats vaig corregir els section sense títol (canviats per div) i l'atribut action buit dels formularis.

Les captures de la validació (HTML i CSS del W3C) es troben a la carpeta Validacio del fitxer ZIP.

## 7. LOPD i RGPD
Aquesta web té dos formularis (inscripció i contacte) on l'usuari podria escriure dades personals, així que li és aplicable el Reglament General de Protecció de Dades (RGPD) \[1\]. També li és aplicable la llei espanyola que el desenvolupa, la Llei Orgànica de Protecció de Dades Personals i garantia dels drets digitals (LOPDGDD) \[2\], que va substituir l'antiga LOPD. Les dades de Pet&Co són fictícies i no es recull cap dada real, però la web aplica les mesures com si ho fossin.

S'apliquen les mesures següents:

1.  **Política de privacitat**: Pàgina pròpia (politicaPrivacitat.html), enllaçada des del footer de totes les pàgines, des de l'avís de galetes i des de la casella dels formularis. Té quatre apartats: el caràcter educatiu del lloc web, el tractament de dades personals (no se'n recullen de reals i la informació escrita als formularis no s'envia a cap servidor extern ni es desa), la política de galetes (no s'instal·len galetes de seguiment, publicitàries ni d'anàlisi, i no es carreguen recursos de tercers) i els drets dels usuaris.

2.  **Consentiment explícit**: Els dos formularis porten una casella obligatòria (atribut required) per acceptar la política de privacitat, amb un enllaç a la pàgina on s'explica. Sense marcar-la no es pot enviar el formulari.

3.  **Avís de galetes**: Informatiu i fix a cada pàgina, sota el títol. Diu que només es fan servir galetes tècniques necessàries, que no n'hi ha de seguiment ni de publicitat, i enllaça amb la política de privacitat.

4.  **Sense recursos de tercers**: La tipografia (PT Serif) està allotjada dins del projecte (carpeta media/fonts) en lloc de carregar-se de Google Fonts, que enviaria l'adreça IP de l'usuari a un tercer. El mapa és una captura d'OpenStreetMap, amb l'atribució que demana la seva llicència, en lloc d'un mapa incrustat, que també carregaria contingut de tercers.

5.  **Formularis**: Els formularis s'envien amb el mètode GET i sense atribut action, de manera que en enviar-los les dades només apareixen a l'adreça de la mateixa pàgina i no van a cap servidor ni es desen.

6.  **Enllaços externs**: Els enllaços als proveïdors (Qui som) s'obren en una pestanya nova amb rel="noopener noreferrer": així la pàgina de destí no pot accedir a la nostra ni sap des d'on s'hi ha arribat.

## 8. Allotjament web
La pàgina web està allotjada a GitHub Pages \[3\], el servei gratuït de GitHub per publicar pàgines estàtiques directament des d'un repositori.

**Enllaç:** [**https://annabelesca.github.io/A1-Pj1-ProjecteWeb/**](https://annabelesca.github.io/A1-Pj1-ProjecteWeb/)

S'ha utilitzat GitHub ja que és gratuït i no cal configurar cap servidor. Es treballa amb Git, així que queda un historial de canvis i control de versions.

## 9. Webgrafia
\[1\] Parlament Europeu i Consell de la Unió Europea. (2016). Reglament (UE) 2016/679 (RGPD). <https://eur-lex.europa.eu/eli/reg/2016/679/oj>

\[2\] Jefatura del Estado. (2018). Ley Orgánica 3/2018, de Protección de Datos Personales y garantía de los derechos digitales. BOE. <https://www.boe.es/buscar/act.php?id=BOE-A-2018-16673>

\[3\] GitHub. (2026). Documentación de GitHub Pages. <https://docs.github.com/es/pages>

\[4\] draw.io. (2026). draw.io. <https://www.drawio.com>

\[5\] Figma. (2026). Figma. <https://www.figma.com>

\[6\] Penpot. (2026). Penpot. <https://penpot.app>

\[7\] Balsamiq. (2026). Balsamiq Wireframes. <https://balsamiq.com>

\[8\] TechnicalSEO.com. (2026). Schema Markup Generator. <https://technicalseo.com/tools/schema-markup-generator/>

\[9\] W3Schools. (2026). Meta Tag Generator. <https://www.w3schools.com/tools/tool_meta_generator.php>

\[10\] Elfsight. (2026). Meta Tag Generator. <https://elfsight.com/tools/meta-tag-generator/>

\[11\] OpenReplay. (2026). Meta tag generator. <https://openreplay.com/tools/meta-tag-generator/>

\[12\] Schema.org. (2026). Schema Markup Validator. <https://validator.schema.org>

\[13\] W3C. (2026). Nu Html Checker. <https://validator.w3.org/nu/>

\[14\] W3C. (2026). CSS Validation Service. <https://jigsaw.w3.org/css-validator/>
