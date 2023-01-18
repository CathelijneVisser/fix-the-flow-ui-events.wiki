Welcome to the fix-the-flow-ui-events wiki!
## Analyseren:
Ik heb de uitleg gevolgd. Ik heb de bronnen door gelezen, en ik heb alvast een paar interacties bedacht die mij leuk leken om te maken. Ik heb bedacht hoe ik het schetsen en bouwen handig zou gaan aanpakken.

## Ontwerpen:

<img src=https://user-images.githubusercontent.com/112855711/211020804-83466155-80d4-4c2d-9be4-9681f4b59afc.png alt="" width=60% >

Als je op de knop frontend drukt dan verandert de achtergrond in een gradient.
Ik heb met javascript een eventlistener voor click op de knop knop gezet, die geeft de body een class en in css staat bij die class een gradient als achtergrond.

<img src=https://user-images.githubusercontent.com/112855711/211020877-c6df8d10-83e9-4a31-a342-440f64b8b031.png alt="" width=60% >

Als je op de knop design drukt dan wordt de site ipv links rechts uitgelijnt.
Ik door middel van javascript een eventlister voor click op de knop gezet. Die geeft de knop een class waarop in css een flex direction row-revers gestyled staat.

<img src=https://user-images.githubusercontent.com/112855711/211020948-d2577115-cf92-4e06-991b-d0faf5a89d46.png alt="" width=60% >

Als je op de knop & drukt valt de knop langsaam naar beneden, en dan springt de knop weer omhoog.
Ik heb met javascript een eventlistener voor click op de knop gezet, die geeft de knop een class. In css staat die class gekoppeld aan een keyframe animatie die dan door middel van transform voor de bewegingen van de knop zorgt.

<img src=https://user-images.githubusercontent.com/112855711/211021762-eea695e9-4824-4860-9bc3-ba6221d8e72e.png alt="" width=60% >

Als je op de knop development klikt dan wordt de knop groter en dan weer kleiner.
Ik heb met javascript een eventlistener voor click op de knop gezet, die geeft de knop een class. In css staat die class gekoppeld aan een keyframe animatie die dan door middel van scale voor de vergroting van de knop zorgt.

<img src=https://user-images.githubusercontent.com/112855711/211021849-11baf27d-4c3b-4ad1-958a-118a5334dcb5.png alt="" width=60% >

Als je je muis over de knop sprint 5 hovert en dan er weer uit haalt dan wordt de knop rood.
Ik heb met javascript een eventlistener voor mouseout op de knop gezet, die geeft de knop een class. In css geeft die class de knop een rode kleur.

<img src=https://user-images.githubusercontent.com/112855711/211021895-111954c9-59fc-431d-af4d-cf0a02b62379.png alt="" width=60% >

Als je dubbel clickt op de knop code dan springt de knop 2x de lucht in.
Ik heb met javascript een eventlistener voor dbclick op de knop gezet, die geeft de knop een class die gekoppelt is aan een keyframe animatie in css.

<img src=https://user-images.githubusercontent.com/112855711/211021955-b0037b2e-3174-4ad1-aaac-d5e2c050e3f9.png alt="" width=60% >

Als je op een touchscreen over de knop fix heen beweegt dan verspringt de knop heen en weer.
Ik heb bij javascript de eventlistener touchmove gebruikt die de knop dan een class geeft waardoor er een animatie aan springt die de knop heen en weer schud door middel van rotate z.

<img src=https://user-images.githubusercontent.com/112855711/211022001-50fc2a54-5ad5-45d8-9dd3-c58bf98c67ae.png alt="" width=60% >

Als de pagina geladen word dan vallen alle knoppen naar de onderkant van je scherm en zweven daarna weer omhoog.
Ik heb bij javascript de eventlistener load gebruikt, die geeft de body een class en in css krijgt die class een animatie die het scherm door middel van translate y omhoog en omlaag verplaatst.

![ktia 9](https://user-images.githubusercontent.com/112855711/213174026-90bcbf80-3f59-42e4-9532-d7cd61426276.png)

Als de window groter of kleiner gemaakt word, dan schudden alle element daarna horizontaal heen en weer.
Ik heb in javascript de eventlistener resize gebruikt, die geeft de body een class en in css krijgt die class een animatie die het scherm heen en weer verplaatst.

<img src=https://user-images.githubusercontent.com/112855711/211022038-8a6812ca-3558-4adc-9d18-be0894f3e1fc.png alt="" width=60% >

Als je een wilikeurige toets indrukt dan verandert de achtergrond van kleur, de achtergrond gaat de kleuren van de regenboog af.
Ik heb een eventlistener keydown gebruikt, die zorgt ervoor dat een variable met een omhoog gaat in zijn waarde. Die variable verteld welke kleur er uit een string met de kleuren moet worden gepakt. 

## Bouwen:

Het bouwen ging redelijk soepel omdat er een voorbeeld stond waar je kon kijken hoe het ookal weer precies moest. Ik had wat moeite met de keyframes maar na een beetje struggels klikt het ineens en ging het een stuk beter.

Ik ben er tijdens het bouwen achter gekomen dat je in javascript geen load en rezise addeventlisteners tegelijk moet gebruiken, want ze triggeren elkaar. Ik heb de load addeventlistener uitgecomment waardoor je niet in een infined loop vast zit.

Ik had bij de laatste wat problemen omdat ik in javascript niet helemaal wist hoe ik arrays moest gebruiken. En omdat ik onnodig een for loop gebruikte, ik heb toen samen met Koop het werkend gekregen en ik heb in een comment uitgelegd hoe het werkt.

## Integreren:
Ik heb de reposetory van fdnd geforked. En ik heb de site via github pages live gezet.

## Testen:
Ik heb tijdens het bouwen getest zodat ik problemen meteen kon vinden en oplossen. 