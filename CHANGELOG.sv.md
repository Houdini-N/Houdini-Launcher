# Versionshistorik

[English](CHANGELOG.md) · [العربية](CHANGELOG.ar.md)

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

**Inte bekräftat än, och kända problem:** [KNOWN-LIMITATIONS.md](KNOWN-LIMITATIONS.md) (på engelska)

Tidigare versioner: [CHANGELOG.md](CHANGELOG.md) (på engelska).
