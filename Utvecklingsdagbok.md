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