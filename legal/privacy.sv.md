# Integritetspolicy – Houdini & Twitch

Version 2026-12-25-alpha-6

1. **Kort sagt.** Launchern fungerar utan konto och skickar ingen användningsstatistik och inga kraschrapporter på egen hand. Uppgifter lämnar din dator bara när du använder en tjänst som behöver dem. Vi säljer inga uppgifter och visar ingen reklam. Skulle det ändras får du veta det i förväg, och vi ber om samtycke när lagen kräver det.
2. **Ansvarig.** Jaafar Jameel, som ger ut projektet Houdini & Twitch under utvecklarnamnet Houdini-N, ansvarar för personuppgifterna i Community. Kontakt: houdiniandtwitch@gmail.com.
3. **Sparas bara på din dator.** Bibliotek, profiler, mätresultat, achievements, säkerhetskopior och inställningar finns i `%APPDATA%\dev.houdinitwitch.launcher`, eller i mappen `data` i en portabel kopia. Exporterade rapporter sparas där du väljer. Läs dem innan du skickar dem: sökvägar kan visa ditt Windows-namn. Launchern läser vilka program som körs, för att känna igen spel och räkna din speltid. Det stannar på din dator. Houdini försöker ta bort namn, sökvägar, adresser och nycklar ur en rapport om problem innan du ser den. Allt känns inte igen, så läs texten innan du skickar den. En rapport som du har godkänt men som inte kunde skickas väntar på din dator tills den har skickats eller du tar bort den.
4. **Tjänster du själv använder.** De får då din IP-adress och följer sina egna integritetspolicyer. Vi styr inte vad de gör med den. I spel, på spelservrar och i andra program kan din IP-adress också synas för andra spelare, även om ni träffades genom Houdini.
   - Steam: om du slår på ikoner och sällsynthet eller ansluter din egen Steam-nyckel. Då efterfrågas uppgifter om achievements för dina spel.
   - GitHub: när du trycker på Sök efter uppdateringar, i versioner där uppdateringar är påslagna.
   - Google och Supabase: om du använder Community.
   - Butiker och spel, som Steam och Roblox: när du startar ett spel, öppnar en inbjudningslänk eller en butikssida.
   - Vår röstserver hos Hetzner i Finland: när du är i ett samtal eller en röstkanal.
   - Discord och Ko-fi: bara om du trycker på deras knappar. De öppnas i din webbläsare.
5. **Community, om du skapar ett konto.** Det här sparas i en databas hos Supabase i Irland (EU):
   - namn, e-postadress, konto-id och länken till din profilbild från Google, men aldrig ditt lösenord
   - IP-adress och typ av program för dina inloggningar, hos inloggningstjänsten
   - användarnamn, profil, bilder, vänner, blockeringar, grupper och status
   - meddelanden, reaktioner, inbjudningar och anmälningar
   - att du har intygat att du är minst 18 år, och när
   - räknare och tider som behövs för gränser mot spam och missbruk
   - vem som är i vilket samtal eller vilken röstkanal just nu, vem som delar skärm, om en moderator har tystat någon och om vänner får ringa dig, men ingen samtalshistorik
   - spelet du spelar och hur länge, medan *Visa min spelaktivitet för vänner* är på. Valet är påslaget när du skapar din profil, det står på sidan där du gör det, och du kan stänga av det där eller när som helst senare. Då tas uppgiften bort och ingen ny sparas. Bara vänner ser den
   - delarna i din dator och namnen på dina spel, bara om du slår på det
   - rapporter om problem, bara om du själv skickar dem: exakt den text du såg innan du tryckte på Skicka, typ, ärendenummer, status, tider och det som skrivs i ärendet
6. **Varför och med vilket stöd.** Konto, vänner och meddelanden behövs för att uppfylla avtalet med dig. Det du själv slår på bygger på ditt samtycke, som du kan ta tillbaka när som helst genom att stänga av det. Det ändrar inte det som skett dessförinnan. Att vänner ser vilket spel du spelar bygger på ett berättigat intresse av en tjänst där vänner hittar varandra. Du kan när som helst säga nej genom att stänga av det. Uppgifterna från Google behövs för att kunna skapa ett konto. Skydd mot bottar, spam och annat missbruk, tekniska loggar och hantering av anmälningar bygger på ett berättigat intresse av en säker tjänst. Automatiska gränser kan tillfälligt stoppa för många meddelanden, men beslut om ditt konto fattas aldrig enbart automatiskt. Rapporter om problem behandlas för att svara dig och rätta fel. Det bygger på ett berättigat intresse av en tjänst som fungerar. Inget skickas förrän du har sett hela texten. Du kan radera ett ärende när som helst.
7. **Vem som ser det.** Andra användare ser din profil enligt dina inställningar och det du skriver till dem. I en grupp ser medlemmarna de kanaler de får läsa, ditt namn, din profil och om du är online. Den som kommer in senare ser bara det som skrivs därefter. Houdini visar inte din e-postadress för andra användare och skickar inte din IP-adress till dem. Det gäller inte spel och tjänster utanför Houdini, se punkt 4. Dina rapporter om problem visas inte för andra användare. Den som driver Houdini läser dem för att svara och rätta fel, och måste då använda tvåstegskontroll. Vi antecknar när ärenden har öppnats, besvarats eller ändrats, men inte vad som stod i dem.
8. **Meddelanden är inte totalsträckskrypterade.** Trafiken är krypterad, men den som driver databasen kan tekniskt läsa innehållet. Det görs bara när det behövs, till exempel vid en anmälan, ett tekniskt fel eller ett krav enligt lag. Skriv inget känsligt.
9. **Röst, kamera och skärmdelning.** Mikrofonen öppnas när ett samtal du har ringt eller svarat på kopplas upp, när du går med i en röstkanal eller när du provar den i inställningarna. Den stängs när du lämnar. Stänger du av mikrofonen i samtalet hörs du inte, men enheten kan vara öppen. Kameran är av tills du slår på den. Skärm eller fönster delas bara när du själv har valt vad, och delningen kan även ta med ljud.
   - Ljud, kamera och delad bild krypteras på din dator och packas upp hos de andra i samtalet. De går genom vår röstserver hos Hetzner i Finland (EU), som inte får nyckeln. Servern ser ändå vilka konto-id som är i ett rum, när och hur mycket som skickas.
   - Krypteringen är inte ett skydd mot den som driver tjänsten. Nyckeln skapas i och delas ut från databasen hos Supabase. Den som styr både databasen och röstservern skulle tekniskt kunna avlyssna ett samtal.
   - Nyckeln till ett samtal mellan två raderas när samtalet är slut. Nyckeln till en röstkanal byts när någon går in i en tom kanal och när någon tas ut. Däremellan ligger den kvar i databasen.
   - Houdini har ingen funktion som spelar in samtal och sparar inget av innehållet. En annan deltagare kan spela in med ett annat program. Spela inte in andra utan att fråga.
   - Alla i samtalet ansluter till röstservern, inte till varandra. Servern ser din IP-adress medan du är ansluten, men Houdini lämnar den inte till de andra.
10. **Hur länge.** Rensningen sker när tjänsten används, så tiderna är ungefärliga.
   - Bilder i meddelanden raderas efter 14 dagar.
   - En anmälan, med en kopia av meddelandet, sparas i 90 dagar, även om kontot raderas under tiden.
   - Vem som är i ett samtal eller en röstkanal raderas när du lämnar, eller vid nästa rensning om anslutningen bröts. Vi för ingen samtalshistorik. Att en moderator har tystat eller tagit ut någon sparas tills kanalen eller kontot raderas.
   - Röstserverns tekniska loggar raderas inom 6 veckor. De kan innehålla konto-id, rum och tider och, vid fel, IP-adresser.
   - Raderar du kontot tas det bort ur den aktiva databasen direkt. Kopior kan finnas kvar i den tillfälliga kön för direktmeddelanden i upp till 4 dagar, i säkerhetskopior som vi gör före uppdateringar i högst 30 dagar och i anmälningar enligt ovan.
   - Leverantörernas egna loggar och säkerhetskopior följer deras regler och kan innehålla till exempel e-postadress och IP-adress. Vi kan därför inte lova att allt försvinner genast.
   - Den tekniska delen av en rapport om problem raderas 30 dagar efter att ärendet stängts, och senast 90 dagar efter den senaste händelsen i ärendet, även om det fortfarande är öppet. En händelse är att du eller vi skriver i ärendet eller att dess status ändras. Att vi läser det räknas inte.
   - Det du skrev om vad som hände och konversationen finns kvar så länge ärendet är öppet, och raderas 90 dagar efter att det stängts.
   - Har vi ställt en fråga, så att ärendet har status *Behöver ditt svar*, stängs det av sig självt om du inte svarar inom 30 dagar efter den senaste händelsen. Du får då en notis i Houdini. Ett ärende som vi har angett som rättat stängs också efter 30 dagar om du inte svarar. Andra ärenden är öppna tills du eller vi stänger dem.
   - Raderar du ett ärende eller kontot tas ärendet bort ur den aktiva databasen direkt.
   - Anteckningen om vad vi gjort med ett ärende sparas i ett år. Den innehåller ärendets nummer, men inte ditt namn eller något du har skrivit.
   - Annat finns kvar tills du raderar det eller kontot.
11. **Mottagare och länder utanför EU.**
   - Supabase Pte. Ltd. i Singapore är vårt personuppgiftsbiträde för databasen och inloggningstjänsten. Databasen finns i Irland, men support, drift och vissa loggar kan hanteras i andra länder, bland annat Singapore och USA. Supabase databehandlingsavtal innehåller EU:s standardavtalsklausuler för sådana överföringar.
   - Hetzner Online GmbH i Tyskland är vårt personuppgiftsbiträde för röstservern i Finland. Vi har ett databehandlingsavtal med dem.
   - Google ansvarar självt för inloggningen med ditt Google-konto och för sina överföringar till andra länder.
   - Tjänsterna i punkt 4 ansvarar själva för det du lämnar till dem.
12. **Dina rättigheter.** Du har rätt att:
   - få veta vilka uppgifter vi har om dig och få en kopia av dem
   - få fel rättade
   - få uppgifter raderade
   - få ut dina uppgifter i ett maskinläsbart format och flytta dem till en annan tjänst
   - begära att behandlingen begränsas
   - invända mot behandling som bygger på ett berättigat intresse
   - ta tillbaka ett samtycke när som helst

   Under Community, din bild, Konto kan du själv spara en kopia av din profil, dina vänner, grupper, ärenden och meddelanden, rätta profilen och radera kontot. Då försvinner även dina privata samtal för dem du skrev med, och det du har skrivit i grupper. Kopian innehåller inte tekniska loggar och inloggningsuppgifter.

   För allt annat, även de uppgifter som inte är med i kopian: skriv till houdiniandtwitch@gmail.com och ange ditt användarnamn, men aldrig ditt lösenord. Vi kan behöva kontrollera att kontot är ditt. Du får svar utan kostnad inom en månad. Är begäran komplicerad kan tiden förlängas med högst två månader, och då säger vi till. Du kan alltid klaga hos Integritetsskyddsmyndigheten (imy.se) eller myndigheten i ditt land.
13. **Lämnar du en grupp** utan att radera kontot finns det du har skrivit kvar i gruppen.
14. **Nycklar.** Din Steam-nyckel och din inloggning sparas krypterade för din Windows-användare och skickas bara till tjänsten de hör till.
15. **Spelfiler.** Achievement- och inställningsfiler, till exempel för Minecraft och, om du tillåter det, Steam, läses på din dator och laddas inte upp. Delar du själv ett resultat i en chatt skickas just det.
16. **Ålder.** Community är bara för dig som är 18 år eller äldre.
17. **Ändringar.** Ändras policyn visar launchern den igen.
