# Tårnforsvar

Et tårnforsvarsspil i anden verdenskrig til mobil og browser. Forsvar hovedkvarteret mod bølger af soldater, køretøjer, kampvogne og fly.

- 11 baner fra de største slag i anden verdenskrig 1939–1945, alle åbne fra start: Warszawa (1939), Frankrig (1940), Dunkerque (1940), England (1940), Moskva (1941), El Alamein (1942), Stalingrad (1942–43), Kursk (1943), Normandiet (1944), Ardennerne (1944) og Berlin (1945). Hver bane har egen sværhedsgrad, eget udseende og egen bølgeliste (fx mange fly over Storbritannien og tunge kampvogne ved Kursk). Man får 1–3 stjerner pr. bane efter hvor mange liv man har tilbage (≥15 = 3, ≥8 = 2) Alle baner er lige store (15×18 felter), og hele banen er altid synlig uden scroll
- Terræn (skov, ruiner, sten) kan ikke bebygges
- 10 forsvar: MG-rede, Snigskytte, Pigtråd, Flamme, Morter, Pakkanon, Luftværn, Haubits samt Barrikade og Pindsvin (spærringer på vejen). Alle kan opgraderes 2 gange
- 11 fjendetyper: soldat, motorcykel, jeep, halvbælte, panserkampvogn, tungt kampvogn, faldskærmssoldat, styrtbomber, bombefly samt 2 bosser (bølge 10 og 20)
- Fly kan kun rammes af MG-rede og Luftværn. Pansrede fjender tager lidt skade fra svage våben; Pakkanon og Haubits er bedst mod dem
- 20 bølger, hurtig-knap (×2), pause, bedste bølge gemmes pr. bane

## Lyd
Spillet bruger kun rigtige optagelser. Læg mp3-filer i mappen `sounds/` med disse navne:
`mg`, `sniper`, `morter`, `pak`, `flak`, `flamme`, `haubits`, `pigtraad`, `doed`, `byg`, `liv`, `vinde`, `tabt`
Mangler en fil, er der bare stille. Der er ingen syntetiske lyde.

## Versioner
- v1.10.1: liv i banen: svævende skyggerne fra skyer, snefald (Moskva, Ardennerne), sandfog (El Alamein), røg fra ruiner (Stalingrad, Berlin); Fortsæt-knappen er gjort robust mod fejl
- v1.10: grafik: terrænet tegnes i enhedens fulde opløsning (skarpere på iPhone/iPad/computer), fjender vibrerer/vipper og efterlader udstødning og støvspor, tårne drejer blødt mod målet, popper op med støv når de bygges og får et glimt ved opgradering
- v1.9: gem/fortsæt: spillet gemmes automatisk mellem bølgerne (og når en bølge startes); hovedmenuen viser en Fortsæt-knap med bane og bølge; gemningen slettes ved sejr/nederlag
- v1.8.1: banen låst til fuld bredde; tårnmenuen vokser lidt på høje skærme; layout genberegnes ved drejning
- v1.8: lys baggrund er standard; designet til iPhone 14–17: banen er altid 15 felter bred og fylder hele bredden uden scroll og har 18 rækker (16–17 hvis skærmen er meget lav, så bredden holdes); på iPad og computer er alt blot større
- v1.7: lys/mørk baggrund vælges med ☯-knappen på hovedmenuen (ved siden af liv); gælder hovedmenu, hjælp og baggrunden i spillet; valget huskes
- v1.6: kun 5 px mellem start-række og tårnmenu; banens højde (antal rækker) tilpasses skærmen, så al ledig plads bruges på banen uden at zoome eller strække
- v1.5.1: start-bølge-rækken løftet 26 px op, så der er luft mellem den og tårnmenuen
- v1.5: tårnmenu i layout A (ikon + pris øverst, navn nederst) og lavere, så start-knappen er fri; antal liv (10/30/50) vælges på hovedmenuen øverst til højre, og sværhedsgrad ligger i banernes design og bølgerne (nemme baner har svagere fjender); hjælpen kan scrolles med fast Luk-knap
- v1.4: 12 baner (ny: Pearl Harbor 1941); liv efter sværhed: Nem 50, Middel 30, Svær 10; detaljekortet ved hold er fjernet (detaljer står kun i Hjælp på hovedmenuen); hovedmenuen fylder skærmen med store farvede ikoner og farve for sværhed; stjerner efter andel af liv tilbage
- v1.3.2: hjælpeknappen er kun på hovedmenuen; hovedmenuen har lysere baggrund og lysere banefelter
- v1.3.1: Fortryd køb gælder i 3 sekunder (fuld refundering) og toner ud, til den forsvinder
- v1.3: hjælpeknap (❓) nederst: tabel med ét tårn pr. linje, navn og pris til venstre og forklaring, tal og styrker/svagheder til højre
- v1.2.2: tårnmenuen har fast højde som før, så banen aldrig ændrer størrelse; tårnets detaljer vises kun som et lille kort øverst, mens man holder på tårnet for at placere det
- v1.2.1: lysere menu med farve pr. tårntype og tårnikoner på lys plade, så forsvarene er lettere at kende
- v1.2: pænere grafik: terræn tegnet med varierede flader, græsstrå, blomster, småsten, sne og murbrokker og bløde kanter mellem vej og jord, hjulspor, blød skygge under tårne og mere varierede træer, lys og vignet; mundingsild, røg og støv ved skud, gnister ved træffere, eksplosioner med røg og gnister og sodpletter, der bliver liggende, og vrag der ryger
- v1.1.1: ingen scroll på banen (hele banen altid synlig), topbaren er rykket op, og basen i bunden er gjort smallere
- v1.1: træk et forsvar fra menuen ned på banen (rækkevidde og styrke vises under trækket, grøn/rød felt), Fortryd-knap efter køb (6 sek., fuld refusion), tydeligere markering af valgt tårn, liv vises som xx/20 øverst og basens tekst og bjælke er fjernet
- v1.0.3: toppen er samlet i én linje: liv og guld til venstre, bølgetal og kommende fjender ved siden af, så der er mere plads til banen
- v1.0.2: banenavne er nu stednavnene med årstal på linjen under (Sedan hedder nu Frankrig, Luftkrig hedder England)
- v1.0.1: mere sigende banenavne, med sted og år på linjen under
- v1.0: banerne dækker nu hele krigen 1939–1945 med de største slag (Moskva, El Alamein, Stalingrad, Kursk, Normandiet, Ardennerne og Berlin er nye). Hovedmenuen er gjort kompakt i to kolonner, så alle baner er på én skærm, og kan rulles, hvis skærmen er meget lille
- v0.9.3: alle baner har samme feltstørrelse (15 felter i bredden, aldrig sidescroll), og man kan trække lidt op/ned. Tobruk og Dunkerque er gjort smallere
- v0.9.2: Pigtråd er tilbage; Stab er fjernet i stedet (10 forsvar)
- v0.9.1: hele banen fylder én skærm uden scroll (alle baner er gjort lidt kortere), synlig base nederst, der blinker rødt og ryster, når en fjende kommer igennem, med livsbjælke
- v0.9: forsimplet: Mine og Pigtråd fjernet (10 forsvar), spærringer repareres gratis efter hver bølge (reparationsknap fjernet). Nyt infokort med søjler for skade, rækkevidde og tempo (grøn del = næste opgradering) og én linje om styrke og svaghed
- v0.8: 11 baner (var 6) baseret på de første slag 1939–41, ingen baner er længere låst, menuen kan rulles, nye baner: Westerplatte, Eben-Emael, Slaget om Storbritannien, Tobruk, Kreta
- v0.7.1: banen fylder altid hele skærmbredden (ingen scroll til siden, kun op/ned), zoom fjernet. Sælg, Start forfra og Menu kræver nu en ekstra bekræftelse
- v0.7: tre nye baner (Normandiet, Ruinbyen, Vinteroffensiven) med eget udseende og egne bølgelister, kampagne med oplåsning og stjerner (1–3) pr. bane, knap til næste bane efter sejr, menuen kan rulle
- v0.6: (1) Bølge-oversigt: se hvilke fjender der kommer i næste bølge, og hvor mange der kommer fra hver indgang. (2) Veteran-tårne: tårne får stjerner for drab (8/25/60) og skyder hårdere, og man vælger mål: Forreste, Stærkeste, Hurtigste eller Svageste. (3) Spærringer på vejen: Barrikade og Pindsvin. Fjenderne finder selv den billigste vej, så spærringer kan lede dem på omvej. Hvis der ingen omvej er, skyder de spærringen i stykker. Spærringer kan repareres og opgraderes. Gul stiplet linje viser fjendens rute, når man bygger spærringer
- v0.5: kortet er ca. 3× større med kamera (træk/knib/zoom), forgrenede ruter med flere indgange, hovedkvarter og indgangsmarkører, terræn der blokerer bygning
- v0.4: ny grafik på alle 11 fjender (animerede ben, hjul og bælter, camouflage, skygger, kampvogne med tårn og kanon, fly med propeller), hit-flash og eksplosioner når de dør
- v0.3: helt ny grafik på alle 10 forsvar: detaljeret kunst, drejer mod målet, rekyl og mundingsild, synlige opgraderinger (sandsække, flere løb, camo-net, rang-vinkler)
- v0.2: anden verdenskrig-tema, 10 forsvar (var 4), 11 fjender (var 5) inkl. fly og pansring
- v0.1: første version (middelalder)

### v1.11.0
- Tårne: rekyl, tomme hylstre, løbsrøg ved hurtig skydning, vimpel (opgraderet) og guldring (højeste niveau)
- Fjender: soldater vugger, kraftigere hvid blink ved træf
- Ødelæggelser: vragdele, brændende vrag, kratere med kant, to-trins eksplosion med trykbølge
