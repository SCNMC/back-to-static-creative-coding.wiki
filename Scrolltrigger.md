# Analyseren
Voor het maken van scrolltrigger heb ik gebruik gemaakt van de library gsap. Omdat ik nog nooit met deze library gewerkt heb ben ik begonnen met het lezen van de docs. Hiermee zocht ik meer naar het installeren van gsap en de scrolltriger animatie. Vervolgens ben ik voorbeelden op internet gaan zoeken die mij leuk leken om te gebruiken. Nadat ik klaar was met orienteren ben ik naar de ontwerpfase gegaan om mijn animatie te gaan schetsen.


# Ontwerpen

Ik heb een schets gemaakt waarin ik beschrijf wat mijn interactie moet doen, verder heb ik bij mijn schets beschreven hoe ik denk dit te gaan doen.

## schetst & breakdown schets


# Bouwen 

Ik ben begonnen met het opzetten van een svelte project. ik heb gekozen voor svelte omdat ik dit framework prettig vind werken en ik de samenwerking met sveltekit en gsap wou beleven. Ik heb vervolgens code van the client case overgezet naar dit project. Omdat ik al een ontwerp had kon ik gelijk beginnen met de animatie's. 
Om het werkend te maken moest ik eerst de onMount functie van svelte importeren en in mijn code zetten. Vervolgens kon ik eronder de gsap animatie zetten, die zag er op de volgende manier uit:

## Importeren
<img width="313" alt="Schermafbeelding 2022-12-22 om 23 05 20" src="https://user-images.githubusercontent.com/90189750/209233817-9ecc6fec-250c-4eb1-baff-da07165ef462.png">

## Scrolltrigger code 
<img width="238" alt="Schermafbeelding 2022-12-22 om 23 07 51" src="https://user-images.githubusercontent.com/90189750/209234098-ab9ba134-3127-41d6-8b84-225e8a99fecd.png">

De code zorgt ervoor dat wanneer je naar beneden scrolt "scrolltrigger" geactiveerd word. De class .hero-title heeft een xPercent van -150 wat betekent dat bij een scroll dit element links buiten van het scherm scrolt. Dit heb ik vervlogen ook met het volgende elemenr gedaan allen heb ik hem een ipv een -150 een 150 xPercent gegeven wat ervoor zorgt dat hij recht buiten het beeld scrolt. Op deze manier heb ik mijn animatie werkend gekregen.
Verder heb ik ook gebruikt gemaakt van Pin. Pin zorgt ervoor dat de section waarin jij je elementen scrolt vast word gezet. Hierdoor moet je eerst door de scroll animatie heen voordat je bij de volgende section komt. Hierdoor word de website een klein beetje meer interactief. Verder zijn de Start en End ervoor om te bepalen waar je animatie start een waar het eindigt.

# Integreren 

Integreren heb ik via Vercell gedaan.

# Testen

Ik heb tijdens het bouwen mijn animatie al getest. het heeft nog kleine aanpassingen nodig, maar dit zijn minimale aanpassingen de animatie werkt naar behoren. Daarnaast heb ik dit component door 3 1e jaars laten testen. Ik heb dit gedaan voor feedback die ervoor zorgt dat ik mijn animatie kan verbeteren.

Link naar issues met feedback: https://github.com/SCNMC/back-to-static-creative-coding/issues

