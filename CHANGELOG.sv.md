# Versionshistorik

[English](CHANGELOG.md) · [العربية](CHANGELOG.ar.md)

## 0.6.0 Alpha, 26 December 2026

**Du får läsa och godkänna villkoren igen.** Integritetspolicyn har fått text om rapporter. Resten är oförändrat.

**Nytt**
- **Rapportera problem** finns under Inställningar, på spelets sida och när ett spel har kraschat. Har Houdini självt kraschat frågar det en gång vid nästa start.
- **Du ser hela texten först.** Inget skickas av sig självt. Houdini tar bort namn, sökvägar, adresser och nycklar, men känner inte igen allt, så läs texten innan du skickar den. Varje del går att stänga av.
- **Utan konto eller internet** kan du kopiera eller spara rapporten. Är du inloggad i Community men saknar anslutning väntar den på din dator och skickas en enda gång.
- **Mina ärenden** visar nummer, status och svar. Där kan du svara, säga om det hjälpte, eller radera ärendet.
- **En notis** kommer när du får svar, även om Houdini var stängt just då.

**Bra att veta:** ett ärende som väntar på ditt svar stängs efter 30 dagar. Den tekniska delen raderas 30 dagar efter att ärendet stängts, och senast 90 dagar efter det senaste som hände i det.

**Känt fel:** säkerhetskopior fungerar inte för spel från Xbox-appen än. Är **Säkerhetskopiera före varje start** på för ett sådant spel startar Houdini det inte. Stäng av valet så går spelet att starta.

**Inte provat än:** rapporter är provade i den riktiga tjänsten med ett konto, från att skicka till att få svar, stänga och radera. Att öppna ett ärende igen, automatisk stängning och radering, och två separata konton är hittills bara provade i en testmiljö. NVIDIA, Intel och Windows 10 är inte provade. Resten finns i [KNOWN-LIMITATIONS.sv.md](KNOWN-LIMITATIONS.sv.md).

## 0.5.2 Alpha, 25 December 2026

**Alla bör uppdatera.** 0.5.1 och tidigare kunde ändra ett spels sparfiler och spelfiler medan spelet var igång, om det startats utanför Houdini, till exempel från Steam. Då kunde framsteg gå förlorade. Det hände bara om du tryckte på Återställ, eller ändrade ett grafiktillägg, under spelet. 0.5.2 vägrar.

**Rättat**
- **Sparfiler återställs aldrig medan spelet är igång,** även när du startat det från Steam, en annan butik eller för hand.
- **Samma sak gäller grafiktillägg och spelets egna grafikinställningar.** Kan Houdini inte avgöra om spelet är stängt ändras inget.
- Över hundra texter som bara fanns på engelska, mest felmeddelanden, finns nu även på svenska och arabiska.

**Nytt**
- **Stäng spelet,** bredvid Spela, medan spelet är igång. Spelet ombeds att stänga sig och tvingas aldrig. Spara i spelet först.
- **Varför Återställ väntar** står medan spelet är igång, och vad ”Före återställning” betyder: återställ den kopian för att ångra.

**Känt fel:** säkerhetskopior fungerar inte för spel från Xbox-appen än. **Inte provat än:** knappen Stäng spelet med riktiga spel, skyddet med andra butiker än Steam eller med anti-cheat, World of Warcraft: Forever genom riktiga Battle.net, NVIDIA, Intel och Windows 10.

**Hitta dina säkerhetskopior:** öppna spelet i Biblioteket och välj **Säkerhetskopior**. Välj först sparmappen under **Profil**. Dina tidigare kopior finns kvar.

## 0.5.1 Alpha, 25 December 2026

Fel som ni rapporterade i 0.5.0, och det ni bad om kring röst och delning.

**Rättat**
- **World of Warcraft: Forever** har rätt namn och omslag och startas av Battle.net självt. Andra Battle.net-spel som 0.5.0 inte kände till hittas också, till exempel Cyberpunk 2077 och The Witcher 3.
- **Speltiden** räknar spelet, inte ett hjälpprogram som öppnas före det.
- **Notiser när fönstret är stängt.** Houdini frågar en gång om det får ligga kvar vid klockan och starta med Windows. Det som kom medan det var stängt får du veta när det startar.
- **Suddig delning.** Med svag anslutning blir bilden mindre i stället för suddig, och stor igen när den står still.
- **21, 24 eller 32 bilder per sekund** när man delade ett spel. Högst 60 skickas.
- **Bilder:** en långsam uppladdning avbryts inte efter 15 sekunder, fler filer godtas, och det som gick fel står där du ser det.
- Mätvärdena räknar varje delad bild för sig, inte tillsammans med kameror.

**Nytt**
- **Spel du startar utanför Houdini** känns igen och läggs till i biblioteket. Du kan stänga av det i Inställningar.
- **Upp till tre personer delar samtidigt.** Se dem bredvid varandra eller förstora en.
- **Se din egen delade bild**, eller dölj den medan delningen fortsätter.
- **Rörelse eller Skarp text:** välj vad som är viktigast i det du delar.
- **Bjud in vänner till en Live Lounge** med högerklick. De väljer Anslut eller Neka.
- **Visa min spelaktivitet för vänner** är på för nya medlemmar, och det står när du skapar din profil. Har du redan ett konto gäller ditt tidigare val.

**Om du kommer från 0.5.0:** integritetspolicyn säger mer om spelaktivitet, så du får godkänna villkoren igen. Vänner med 0.5.0 kan fortfarande chatta, prata och dela med dig. 0.5.0 finns kvar under Releases om du behöver gå tillbaka.

**Inte bekräftat än, och kända problem:** [KNOWN-LIMITATIONS.sv.md](KNOWN-LIMITATIONS.sv.md)

Tidigare versioner: [CHANGELOG.md](CHANGELOG.md) (på engelska).
