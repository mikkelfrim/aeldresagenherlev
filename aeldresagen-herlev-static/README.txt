ÆLDRE SAGEN HERLEV – FILBASERET UDGAVE

Start:
1. Pak mappen ud.
2. Åbn index.html i en moderne browser (Chrome, Edge eller Firefox).
3. Ved første åbning opretter du adgangskoder til mikkelfrimodt og hellejacobsen.
4. Log ind med et af brugernavnene.

Funktioner:
- Brugerlogin og opsætning af to faste superadministratorer.
- Admin kan oprette/redigere/deaktivere brugere og tildele roller.
- Invitationer til selvoprettelse.
- Brugerprofiler med e-mail, telefon, fødselsdato og avatar.
- Informationer/opslag til alle eller bestemte roller.
- Supportsager og svar.
- Portalnavn, accentfarve og standard tekststørrelse.
- Eksport/import af backup.

VIGTIGE BEGRÆNSNINGER:
Dette er en ren statisk filudgave. Data gemmes i localStorage i den browser/enhed,
hvor index.html åbnes. Den er ikke en online, fælles database. Brugere på andre
computere ser ikke de samme data. Browserbaseret login kan omgås af en teknisk
bruger og er ikke egnet til fortrolige personoplysninger. Adgangskoder hashes
kun som en simpel klient-side kontrol, ikke som rigtig serverautentificering.
MitID, e-mail og SMS kan ikke implementeres sikkert alene i index.html.

Hvis portalen skal bruges online af flere personer med fælles brugere og sikker
adgang, kræves en backend/server og database. Ingen af de nævnte funktioner i
denne filudgave kræver npm, localhost eller installation.
