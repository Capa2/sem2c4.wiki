## ..
* [L] Som kunde kan jeg se en liste over løsningsforslag, så jeg kan konkretisere mine muligheder
- givet jeg finder en løsning så kan jeg sende en forespørgsel til en sælger når jeg har valgt mit produkt

Scenario: Browsing

Given: Brugeren har navigeret til løsningsforslagssiden

When: The user selected forgot password option

And: Entered a valid email to receive a link for password recovery

Then: The system sent the link to the entered email

Given: The user received the link via the email

When: The user navigated through the link received in the email

Then: The system enables the user to set a new password


* [M] sortere og filtrerer løsningsforslag, så jeg kan få overblik over de tilbud der er relevante for mig
- givet at en eller flere løsningsforslag matcher, når jeg har krav til min løsning, så kan jeg isolere de relevante løsninger.

* [L] se detaljeret information om de forskellige løsningsforslag i form af en beskrivelse, leveringsomkostninger og pdf tegning.
- givet at jeg har fundet et løsningsforslag, når jeg er browser løsningsforslagslisterne, så jeg få løsningen uddybet og visualiseret.

* [M] bestille en løsning baseret på et løsningsforslag.
- givet at jeg har de relevante mål, så jeg kan sende en passende forespørsel, når jeg er afklaret med mine valg.

* [L] bestille et brugerdefineret produkt, så jeg kan designe en skræddersyet løsning
- givet at jeg kender mål og materiale, når jeg ønsker at sammensætte løsning fra bunden, så kan jeg sende en passende forespørgsel 

* [?] se en visualisering af min valgte løsning.
- givet at jeg har taget nogle valg, så løsningen er fastlagt, når jeg bestiller.

* [S] Anmode om henvisning til håndværkere, så jeg ikke selv skal bygge min løsning 
- givet at jeg ikke selv kan udføre arbejdet, når jeg har fundet en løsning, så vil jeg sættes i kontakt med de rigtige fagfolk

## Som sælger vil jeg kunne..
* [L] se alle forespørgsler, så jeg proaktivt kan vejlede vores kunder
- givet at den enkelte kunde har udfyldt formularen, når de vil have et løsningsforslag, så jeg kan vejlede dem på det enkelte produkt.

* [M] godkende brugerdefinerede forespørgsler, så jeg kan sikre at vores løsninger er levedygtige
- givet at løsningen er komplet, når der sendes en forespørgsel, så levedygtigheden bevares.

* [L] se forespørgslernes indkøbspris og anbefalet salgspris, så jeg kan prissætte kundens ønske
- givet kundens valg er prissat i databasen, når jeg processere en forespørgelse, så kan jeg prissætte uden en detaljeret gennemgang af løsningen.

* [L] Som sælger ønsker jeg kun at have holdbare og færdige løsninger sådan at jeg kan give et tilbud på en holdbar løsning.
- givet at listen over mål og valg er komplet og uden mangler, når kunden eller jeg skal vælge materiale etc. så jeg eller kunden kun kan vælge en komplet løsning.

## Noter fra video
Service: vejledning, produkt tegning, byggevejledning, og byggematrialer.
Krav til materiale, stolper m.m. baseret på vægt/størrelse

* Brugerdefinere: bredde, længde, tag, tilføjelse af skur: beklædning, størrelse og gulv, placering (hvilket hjørne)