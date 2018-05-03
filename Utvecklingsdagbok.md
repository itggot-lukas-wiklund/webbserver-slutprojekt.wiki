### 2018-03-22
Idag har jag skapat en projektbeskrivning för mitt projekt. Nu kan jag börja koda webbservern.

### 2018-03-23
Idag har jag skapat grunden på sidan. Än så länge har jag gjort temporära system för inloggning.

### 2018-04-12
Idag har jag skapat en databas samt implementerat sessioner. Jag hade stora problem med sessions först då jag försökte använda det i en modul, vilket inte fungerar. Efter lång tid av felsökning visade det sig att man bara kan använda sessions i huvudfilen, och inte i moduler. Nästa gång ska jag fixa inloggning och registrering.

### 2018-04-13
Idag har jag fixat inloggning, registrering, samt lite layout-objekt. Jag fick lägga mycket tid till att felsöka sessions då de inte fungerade. Efter timmar av googlande upptäckte jag till slut att man endast kunde komma åt sessions i sin app-fil. Det tyckte jag var synd då jag ville ha det i andra moduler för att skriva koden på en högre nivå i app, så man blir av med all databaskod osv. Lösningen jag fick göra var att ha sessions som ett argument till vissa funktioner i en av modulerna. Det var kanske inte lika bra som det kunde varit, men jag är nöjd med lösningen. Nästa gång ska jag fixa stöd för frågor.

### 2018-04-23
Idag har jag lagt till frågor och lagt till lite info på sin profil. När jag skulle få reda på information om frågeställaren fick jag lite problem då jag bara hade dess ID och inte objektet. Jag tänkte skicka in två listor, en med frågorna och en med frågeställarna. Problemet med det är att det är onödigt krångligt och ville inte ta risken att något skulle bli fel, så det står fel avsändare på fel fråga. Det är en integritetsfråga, så det inte ser ut som att någon annan ställt en fråga de inte har. För att eliminera de riskerna och svårigheterna skapade jag en klass, eller modell, för en fråga, där jag har frågeställarens hash/dictionary samt dess likes med. Jag är nöjd med den lösningen. Nästa gång ska jag fixa kommentarer till frågorna.

### 2018-04-24
Idag har jag lagt till en "like"-knapp på frågor. Nästa gång får jag fixa kommentarer till frågorna istället.

### 2018-04-26
Idag har jag lagt till svar på frågorna. Jag döpte om dem från "comments" till "answers" då jag ansåg det mer relevant. Jag har även lagt till så den sorterar svaren efter likes och inte efter publiceringsdatum. Här hade jag förväntat mig att jag hade behövt göra en algoritm för att fixa detta, men det visade sig att det fanns en inbyggd funktion för att sortera en lista baserat på en variabel i klassen som man har en lista på. Det gjorde allt mycket lättare. Jag har även lagt till uppladdning av avatar. I början hade jag problem med att om man laddade upp en bild med samma namn som en som redan fanns skrev den nya bilden över den gamla. Jag gjorde då en nödlösning då jag inte ville lägga för mycket tid på en grej som slutanvändaren inte ens kommer märka. Jag lade bara till en nolla efter namnet tills det är unikt. Detta kan skapa riktigt långa filnamn, men kände inte att jag behövde lägga massa tid på det nu. Nästa gång ska jag fixa "account settings"-sidan.

### 2018-04-29
Idag har jag lagt till möjligheten att byta lösenord på "account settings"-sidan, samt flertalet finjusteringar. Jag gjorde det mer användarvänligt genom att visa felmeddelanden när man loggar in och registrerar sig. Jag ordnade även så att sin email och användarnamn inte är beroende av stora och små bokstäver. Tidigare kunde två olika registrera samma mail och/eller användarnamn om man hade stora bokstäver på olika ställen. Jag har även lagt till titlar på sidor för att bättre kommunicera med användaren om var den befinner sig på sidan. Sedan har jag även gjort formulär snyggare, då de var väldigt enkla innan. Det som återstår nu är bara små finjusteringar och säkerhetsfixar.

### 2018-05-03
Idag har jag fixat "escaping" för att förhindra "Cross-site scripting", validering av formulär, möjligheten att se andras profiler, kön på sin profil, samt flera buggfixar och förbättringar. Jag är helnöjd med slutresultatet, det känns jättebra att navigera runt! Är nog mest nöjd med min lösning i JavaScript där jag skickar requests när användaren trycker på "like" och skriver sedan ut hur många likes den har efter det, helt utan att ladda om sidan! Det är bra då man inte vill scrollas upp helt bara för att man trycker på gilla, samt att sidan inte laddar om och fryser användningen i någon sekund. Detta är helt "seamless".