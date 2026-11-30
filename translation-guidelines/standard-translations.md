# Standardöversättningar för svenska openEHR-arketyper

Vissa formuleringar är återkommande i många arketyper och bör översättas likadant varje gång (det kan röra sig om enstaka ord eller fraser). Använd översättningarna som anges i tabellerna nedan.

De föreslagna översättningarna är lämpliga i de flesta fall, men det kan förekomma situationer där det är lämpligare med en annan översättning. Gör därför alltid en noggrann bedömning av den aktuella kontexten.

Hittar du fler formuleringar som är återkommande än de nedan, föreslå gärna ett tillägg till denna lista under [Förslag och frågor](#förslag-och-frågor).

Tabellerna är uppdelade utifrån flikstrukturen för arketyper i CKM, med kompletterande avsnitt för löptext, anatomi, läkemedel och övriga regler.

## Innehåll

- [Fasta rubriker (Headerflik)](#fasta-rubriker-headerflik)
- [Formulering (Dataflik)](#formulering-dataflik)
- [Formulering (Stateflik)](#formulering-stateflik)
- [Formulering (Protocolflik)](#formulering-protocolflik)
- [Formulering (Eventsflik)](#formulering-eventsflik)
- [Formulering i löptext](#formulering-i-löptext)
- [Formulering av anatomi](#formulering-av-anatomi)
- [Formulering av läkemedel](#formulering-av-läkemedel)
- [Övrigt](#övrigt)
- [Förslag och frågor](#förslag-och-frågor)

## Fasta rubriker (Headerflik)

| Engelska / fält | Svensk översättning | Kommentar |
|---|---|---|
| Keywords | Anpassade svenska nyckelord | Ha ett fritt förhållningssätt till källspråket. Anpassa listan till svenska förhållanden: ta bort eller lägg till sökord som användare sannolikt söker efter, t.ex. ”snus” i *Smokeless tobacco summary*. Ta bort nyckelord från originalet som inte finns kvar i översättningen. |
| Purpose: To… | Att… | **Att + verb i infinitiv**, t.ex. ”Att mäta…”. |
| Use: Used to… | Används för att… | Verb i passiv form. |
| Misuse: Not to be used to… | Ska inte användas för att… | |

## Formulering (Dataflik)

| Engelska | Svensk översättning | Kommentar |
|---|---|---|
| Comment | Kommentar | |
| Additional narrative about X, not captured in other fields. | Kommentarer avseende X som inte beskrivs i övriga datafält. | Anpassa X efter sammanhanget. |
| Multimedia representation | Multimediarepresentation | |
| Clinical interpretation | Klinisk tolkning | |

## Formulering (Stateflik)

| Engelska | Svensk översättning | Kommentar |
|---|---|---|
| Confounding factors | Möjliga felkällor | Var aktsam vid översättning: i vissa sammanhang är en annan term lämpligare. |
| Narrative description of any issues or factors that may impact on the measurement. | Beskrivning av faktorer och felkällor som kan påverka bedömningen av X. | Alternativt ”mätningen”, beroende på kontext. Anpassa X. |
| Position | Kroppsställning | När kroppsställning avses. |

## Formulering (Protocolflik)

| Engelska | Svensk översättning | Kommentar |
|---|---|---|
| Device | Utrustning | |
| Extension | Tilläggsinformation | I arketypen *Blood pressure* har detta tidigare felöversatts till ”extrainformation”. |
| Additional information required to capture local content or to align with other reference models/formalisms. | Plats för tilläggsinformation som krävs för lokala anpassningar eller anpassning till andra referensmodeller eller formella krav. | |
| For example: local information requirements or additional metadata to align with FHIR or CIMI equivalents. | Exempelvis lokala informationskrav eller metadata för anpassning till FHIR. | CIMI utelämnas avsiktligt. Se diskussionen *Including FHIR, CIMI or other standard refs in archetypes* på openEHR Discourse. |

## Formulering (Eventsflik)

| Engelska | Svensk översättning | Kommentar |
|---|---|---|
| Any event | Ospecificerad händelse | Beskrivning: ”Ospecificerad standardhändelse vid en tidpunkt eller inom ett tidsintervall som explicit kan definieras i en template eller genereras automatiskt av vissa IT-system.” |
| Default, unspecified point in time or interval event which may be explicitly defined in a template or at run-time. | Ospecificerad standardhändelse vid en tidpunkt eller inom ett tidsintervall som explicit kan definieras i en template eller genereras automatiskt av vissa IT-system. | Beskrivning till *Any event*. |
| Any point in time event | Ospecificerad händelse vid specifik tidpunkt | Beskrivning: ”Ospecificerad standardhändelse vid en tidpunkt som explicit kan definieras i en template eller genereras automatiskt av vissa IT-system.” |
| Default, unspecified point in time event which may be explicitly defined in a template or at run-time. | Ospecificerad standardhändelse vid en tidpunkt som explicit kan definieras i en template eller genereras automatiskt av vissa IT-system. | Beskrivning till *Any point in time event*. |

## Formulering i löptext

| Engelska | Svensk översättning | Kommentar |
|---|---|---|
| at runtime | kan genereras automatiskt av vissa IT-system | Justera formuleringen så att den passar i meningen. |
| for example: | exempelvis | Ger bättre flyt i texten. |
| datetime eller date/time | tidpunkt | När det används som vanlig löptext; ändra inte tekniska datatyper. |
| clinician | vårdpersonal | Oftast vårdpersonal i svensk kontext, men ibland avses läkare. Bedöm sammanhanget. |
| container | behållare | |
| device | utrustning | |
| element / data element | datafält | Arketyper där ”data element” har översatts till ”fält” kan ändras vid nästa granskning. |
| exempel | Anpassa exempel till svensk kontext | Det kan vara lämpligt att lägga till eller ta bort exempel. |
| explicitly | explicit | |
| generic | generell | |
| incidental | påverkande | I sammanhanget ”påverkande faktorer”. Andra sammanhang kan kräva annan översättning. |
| note | observera | När det används som uppmaning. |
| to record | att registrera | I de flesta fall är ”registrera” bättre än ”dokumentera”. |
| over the age of X | X år eller äldre | Tydligare än ”äldre än X år”. **Kontrollera att översättningen inte ändrar om åldersgränsen är inkluderande eller exkluderande.** |
| under the age of X | X år eller yngre | Tydligare än ”yngre än X år”. **Kontrollera att översättningen inte ändrar om åldersgränsen är inkluderande eller exkluderande.** |
| range category | mätområde | Bedöm kontexten. |
| template | template | Inom openEHR används ”template” eftersom ”mall” i svensk vård kan förknippas med journalmall. |
| narrative description | beskrivning | ”Narrative” tillför normalt inget på svenska. |
| individual / person / patient | individ / person / patient | Välj utifrån sammanhanget och var konsekvent inom samma arketypöversättning. |
| Coding of ... with a terminology is preferred, where possible. | Kodning av … till en terminologi är att föredra i de fall det är möjligt. | |
| has been deliberately left unconstrained to maximise re-use of this archetype | *Ingen fastställd standardöversättning ännu.* | Översätt efter kontext och föreslå gärna en standardformulering under Förslag och frågor. |

## Formulering av anatomi

| Engelska | Svensk översättning | Kommentar |
|---|---|---|
| Body structure | Kroppsstruktur | |
| Body site | Kroppslokalisation | |
| Body site name | Kroppslokalisation | |
| Structured body site | Strukturerad kroppslokalisation | |
| Structured target body site | Strukturerad avsedd kroppslokalisation | |
| Target body site | Avsedd kroppslokalisation | |
| Location of measurement | Mätställe | |
| Structured location of measurement | Strukturerat mätställe | |
| Source site | Provtagningslokalisation | Om transplantat: ”ursprungslokalisation”. Om hudtransplantat: ”tagställe”. |
| Structured source site | Strukturerad provtagningslokalisation | |
| Specific source site | Preciserad kroppslokalisation | |
| Body segment name | Kroppssegment | |
| Alternativ structure | Alternativ kroppsstruktur | Kontrollera engelsk originalterm; i den tidigare filen anges *Alternative structure*. |
| System or structure examined | Kroppsstruktur | |

## Formulering av läkemedel

| Engelska | Svensk översättning | Kommentar |
|---|---|---|
| Medication | Läkemedel | |
| Medication component | Innehållsämne | |
| Prescription | Ordination | I underlaget stavas termen ”Perscription”; här används den korrekta engelska stavningen. |

## Övrigt

| Område | Regel | Kommentar / exempel |
|---|---|---|
| Arketypklassnamn | Översätt inte ACTION, CLUSTER, ADMIN, COMPOSITION, ENTRY, EVALUATION, INSTRUCTION, OBSERVATION eller SLOT. | Välj en svensk formulering där klassnamnet inte behöver böjas. |
| Referenser till datafält | Använd citattecken runt fältnamn för ökad läsbarhet. | |
| Referenser inom samma arketyp | Använd det svenska fältnamnet när det finns en svensk översättning. | |
| Referenser till en annan arketyp | Använd en delmängd av Archetype ID följt av arketypnamnet inom parentes. | Exempel: `CLUSTER.device (Medical device)`. Detta gör att referensen inte förutsätter att den andra arketypen har samma version eller är översatt. |
| Källhänvisningar under översättningsarbetet | Skriv tillfälliga källhänvisningar tydligt **MED VERSALER** så att de uppmärksammas och kan tas bort före publicering. | Exempel: `(KÄLLA FRÅN ZZZ)`. |

**Exempel – arketypklassnamn:**

Engelska:
> One or more instances of this archetype may be nested within the 'Test result' SLOT in the OBSERVATION.laboratory_test_result.

Svenska:
> En eller flera instanser av denna arketyp kan nästlas i den SLOT för ”Undersökningsresultat” som finns i arketypen OBSERVATION.laboratory_test_result.

**Exempel – referens till annan arketyp:**

Arketyp-ID `openEHR-EHR-CLUSTER.device.v1` skrivs i löptext som `CLUSTER.device (Medical device)`.

## Förslag och frågor

Använd detta avsnitt för att föreslå nya återkommande formuleringar, lyfta osäkra översättningar och dokumentera frågor som behöver avgöras innan de blir standard.

| Engelskt uttryck / fråga | Föreslagen svensk översättning | Motivering / status |
|---|---|---|
| has been deliberately left unconstrained to maximise re-use of this archetype | Ej fastställd | Behöver förslag och granskning. |
| Alternativ structure / Alternative structure | Alternativ kroppsstruktur | Verifiera den engelska originalformuleringen. |
