<!--
{
    "source": "https://guide.joomla.org/user-guide/configuration/sending-email-using-oauth-2-0",
    "title": "E-mail verzenden met OAuth 2.0",
    "description": " ",
    "author": ""
}
-->

Sinds versie 6.2 ondersteunt Joomla OAuth 2.0-authenticatie voor SMTP-verbindingen.

In plaats van het wachtwoord van het SMTP-account op te slaan, autoriseert Joomla de toegang via de mailprovider. De provider retourneert een langlevend **refresh token**, dat Joomla later kan gebruiken om kortlevende **access tokens** aan te vragen voor SMTP-authenticatie.

De basisstroom is:

    Joomla
      ↓
    Autorisatiepagina van de OAuth-provider
      ↓
    Gebruiker meldt zich aan en verleent toegang
      ↓
    Provider stuurt de gebruiker terug naar Joomla
      ↓
    Joomla ontvangt een autorisatiecode
      ↓
    Joomla wisselt de code in voor tokens
      ↓
    Refresh token wordt opgeslagen
      ↓
    Access tokens worden aangemaakt wanneer SMTP-authenticatie vereist is

Het SMTP-wachtwoord wordt daarom niet gebruikt voor OAuth 2.0-authenticatie.

## Voordat u begint

De configuratie bestaat uit verschillende stappen.

1.  Maak een OAuth-toepassing bij uw mailprovider of registreer deze.
2.  Configureer de toegestane omleidings-URI van de toepassing.
3.  Configureer de vereiste SMTP-machtigingen of OAuth-scopes.
4.  Maak een Client ID en Client Secret aan.
5.  Publiceer, implementeer of activeer de OAuth-toepassing als dit door de provider wordt vereist.
6.  Wacht totdat wijzigingen aan de kant van de provider zijn doorgevoerd. Afhankelijk van de provider- en tenantconfiguratie kan dit ongeveer een uur duren.
7.  Voer de OAuth-instellingen in Joomla in.
8.  Sla de Joomla-configuratie op.
9.  Start de OAuth-autorisatie vanuit Joomla.
10.  Meld u aan bij het SMTP-account en verleen de gevraagde toestemming.
11.  Controleer of Joomla een refresh token heeft ontvangen en opgeslagen.
12.  Verstuur een test-e-mail.

Ga er niet van uit dat een nieuw gemaakte of gewijzigde OAuth-toepassing direct bruikbaar is. Het kan enige tijd duren voordat configuratiewijzigingen aan de kant van de provider effectief worden.

## Joomla OAuth 2.0-instellingen

Open:

    Systeem
    → Algemene configuratie
    → Server
    → Mail

Selecteer:

    Mailer: SMTP
    SMTP-authenticatie: OAuth 2.0

Joomla toont vervolgens de configuratievelden voor OAuth 2.0.

### E-mailadres van afzender

Het geconfigureerde **E-mailadres van afzender** moet overeenkomen met de mailbox die als SMTP-gebruikersnaam wordt gebruikt.

Voorbeeld:

    E-mailadres van afzender:
    user@example.com
    
    SMTP-gebruikersnaam:
    user@example.com

Voor de standaardconfiguratie van OAuth 2.0 voor SMTP moeten beide waarden naar dezelfde mailbox verwijzen.

Het gebruik van een ander afzenderadres kan aanvullende machtigingen aan de kant van de provider vereisen, zoals **Verzenden als**, aliassen of gedelegeerde mailboxmachtigingen. Anders kan de provider het bericht weigeren.

### SMTP-gebruikersnaam

De SMTP-gebruikersnaam identificeert de mailbox die Joomla gebruikt voor SMTP-authenticatie.

Meestal is dit het volledige e-mailadres:

    user@example.com

Het account dat tijdens de OAuth-stroom wordt geautoriseerd, moet normaal gesproken hetzelfde account zijn.

### OAuth2 Client ID

De Client ID identificeert de OAuth-toepassing die bij de mailprovider is geregistreerd.

Deze wordt door de provider gegenereerd wanneer de OAuth-toepassing of OAuth-client wordt aangemaakt.

Voorbeeld:

    aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee

De Client ID is geen geheim.

### OAuth2 Client Secret

De Client Secret authenticeert de Joomla OAuth-toepassing bij de provider.

Deze wordt door de provider aangemaakt samen met, of na het aanmaken van, de OAuth-toepassing.

Voorbeeld:

    OAuth2 Client Secret:
    ••••••••••••••••

De Client Secret moet privé worden gehouden.

Deze mag niet:

*   worden gepubliceerd
*   worden vastgelegd in een openbare repository
*   worden opgenomen in documentatie
*   worden gedeeld tussen niet-gerelateerde Joomla-installaties, tenzij bewust dezelfde OAuth-toepassing wordt gebruikt

### OAuth2-scope

De scope vertelt de provider welke machtigingen Joomla aanvraagt.

Scopes zijn providerspecifiek.

Voor SMTP-authenticatie verleent de scope meestal toestemming om via de mailbox van de gebruiker e-mail te openen of te verzenden.

Er kunnen een of meer scopes worden aangevraagd.

Als meerdere scopes vereist zijn, worden deze normaal gesproken gescheiden door spaties:

    scope1 scope2 scope3

De exacte scopewaarde is afhankelijk van de mailprovider.

### OAuth2-autorisatie-URL

De autorisatie-URL is het provider-eindpunt waar de gebruiker zich aanmeldt en Joomla toegang verleent.

Joomla stuurt de beheerder naar deze URL wanneer de OAuth-autorisatie wordt gestart.

De provider:

1.  authenticeert de gebruiker
2.  toont de gevraagde machtigingen
3.  vraagt indien nodig om toestemming
4.  stuurt de browser terug naar Joomla

De exacte URL is afhankelijk van de provider.

### OAuth2-token-URL

De token-URL is het provider-eindpunt dat Joomla gebruikt om OAuth-referenties uit te wisselen.

Deze wordt gebruikt voor twee belangrijke bewerkingen.

Ten eerste, na de autorisatie:

    autorisatiecode
        ↓
    token-eindpunt
        ↓
    access token + refresh token

Later:

    refresh token
        ↓
    token-eindpunt
        ↓
    nieuw access token

De beheerder heeft normaal gesproken geen directe interactie met dit eindpunt.

## OAuth-omleidings-URI

OAuth-providers vereisen dat de callback-URL van Joomla bij de OAuth-applicatie wordt geregistreerd.

Voor Joomla is de callback-URL:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

Vervang:

    https://www.example.com

door de daadwerkelijke Joomla-site-URL.

De bij de provider geconfigureerde omleidings-URI moet overeenkomen met de URI die Joomla tijdens de autorisatie verzendt.

Controleer met name:

*   protocol
*   hostnaam
*   pad
*   querystring
*   Joomla-beheerderspad

Bijvoorbeeld:

    https://example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

en:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

zijn verschillende omleidings-URI's.

## Samenvatting van Microsoft 365

Gebruik voor een typische Microsoft 365-configuratie met één tenant:

    SMTP-host:
    smtp.office365.com
    
    SMTP-poort:
    587
    
    SMTP-beveiliging:
    STARTTLS
    
    SMTP-authenticatie:
    OAuth 2.0
    
    Van-e-mailadres:
    user@example.com
    
    SMTP-gebruikersnaam:
    user@example.com
    
    OAuth2-client-ID:
    <Toepassings-id (client-ID)>
    
    OAuth2-clientgeheim:
    <Waarde van clientgeheim>
    
    OAuth2-bereik:
    https://outlook.office.com/SMTP.Send offline_access
    
    OAuth2-autorisatie-URL:
    https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/authorize
    
    OAuth2-token-URL:
    https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/token

Registreer deze omleidings-URI in Microsoft Entra:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

Zorg er ook voor dat **Authenticated SMTP** is ingeschakeld voor de mailbox.

Wacht na het wijzigen van de applicatie, machtigingen of Exchange-instellingen maximaal ongeveer één uur totdat de wijzigingen zijn doorgevoerd.

### Overzicht van Microsoft 365

De Microsoft-configuratie bestaat uit:

1.  Een applicatie registreren in Microsoft Entra.
2.  De Joomla-omleidings-URI configureren.
3.  Gedelegeerde SMTP-machtigingen configureren.
4.  Een clientgeheim maken.
5.  Controleren of SMTP AUTH is ingeschakeld voor de mailbox.
6.  Indien nodig wachten totdat configuratiewijzigingen zijn doorgevoerd.
7.  De applicatie-instellingen invoeren in Joomla.
8.  De mailbox autoriseren via Joomla.

Wijzigingen in applicatieregistraties, machtigingen, toestemming of Exchange-instellingen worden mogelijk niet onmiddellijk actief. In sommige omgevingen kan het maximaal ongeveer één uur duren voordat wijzigingen zijn doorgevoerd.

### 1. De applicatie registreren

Open het Microsoft Entra-beheercentrum.

Ga naar:

    Identiteit
    → Applicaties
    → App-registraties
    → Nieuwe registratie

Voer een naam in, zoals:

    Joomla SMTP OAuth

Voor een Joomla-installatie die met één Microsoft 365-organisatie wordt gebruikt, is een registratie voor één tenant doorgaans geschikt:

    Alleen accounts in deze organisatiemap

Noteer na de registratie:

    Toepassings-id (client-ID)
    Directory-id (tenant-id)

Beide waarden zijn beschikbaar op de overzichtspagina van de applicatie.

### 2. De omleidings-URI configureren

Open:

    App-registraties
    → Joomla SMTP OAuth
    → Verificatie

Voeg een platform toe:

    Web

Registreer de Joomla-callback-URL:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

Gebruik de daadwerkelijke Joomla-site-URL.

### 3. SMTP-machtigingen configureren

Joomla vereist gedelegeerde SMTP-toegang.

De SMTP-machtiging is:

    https://outlook.office.com/SMTP.Send

Joomla vereist ook een vernieuwingstoken, zodat SMTP-authenticatie blijft werken zonder dat de beheerder zich opnieuw hoeft aan te melden.

Daarom moet het Joomla-bereik het volgende bevatten:

    offline_access

Het uiteindelijke bereik is:

    https://outlook.office.com/SMTP.Send offline_access

Afhankelijk van het Microsoft Entra-beleid van de organisatie kan toestemming van een beheerder vereist zijn.

### 4. Het clientgeheim maken

Ga naar:

    App-registraties
    → Joomla SMTP OAuth
    → Certificaten en geheimen
    → Clientgeheimen
    → Nieuw clientgeheim

Maak een geheim.

Microsoft toont waarden zoals:

    Geheim-id
    Waarde

Joomla vereist de daadwerkelijke:

    Waarde

Voer niet de geheim-id in.

Sla het geheim onmiddellijk op, omdat Microsoft de waarde mogelijk maar één keer weergeeft.

### 5. SMTP AUTH inschakelen

Alleen OAuth-autorisatie is niet voldoende als SMTP AUTH is uitgeschakeld voor de mailbox.

Controleer de betreffende gebruiker in het Microsoft 365-beheercentrum.

Ga ongeveer naar:

    Gebruikers
    → Actieve gebruikers
    → Gebruiker
    → E-mail
    → E-mailapps beheren

Zorg ervoor dat:

    Authenticated SMTP

is ingeschakeld.

Organisatiebrede Exchange Online-beleidsregels of Microsoft-beveiligingsinstellingen kunnen SMTP AUTH ook uitschakelen.

Als de OAuth-flow slaagt, maar SMTP nog steeds mislukt, moet deze instelling een van de eerste dingen zijn die u controleert.

Het kan enige tijd duren voordat wijzigingen in Exchange- of mailboxinstellingen zijn doorgevoerd.

### 6. Joomla configureren

Gebruik:

    SMTP-host:
    smtp.office365.com
    
    SMTP-poort:
    587
    
    SMTP-beveiliging:
    STARTTLS
    
    SMTP-verificatie:
    OAuth 2.0
    
    Afzender-e-mailadres:
    user@example.com
    
    SMTP-gebruikersnaam:
    user@example.com

Het **Afzender-e-mailadres** en de **SMTP-gebruikersnaam** moeten normaal gesproken identiek zijn.

Het gebruik van een ander afzenderadres kan aanvullende Microsoft 365-machtigingen vereisen, zoals **Verzenden als**.

#### Microsoft 365 OAuth2-client-ID

Gebruik de:

    Toepassings-ID (client-ID)

uit de Entra-toepassing.

#### Microsoft 365 OAuth2-clientgeheim

Gebruik de **Waarde** van het clientgeheim.

#### Microsoft 365 OAuth2-bereik

https://outlook.office.com/SMTP.Send offline_access

#### Microsoft 365 OAuth2-autorisatie-URL

Voor een toepassing met één tenant:

    https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/authorize

Vervang `TENANT_ID` door de Directory-ID (tenant-ID).

#### Microsoft 365 OAuth2-token-URL

https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/token

Gebruik dezelfde tenant-ID.

### 7. Het account autoriseren

Sla de Joomla-configuratie op.

Start de OAuth-autorisatie.

Joomla verwijst de browser door naar Microsoft.

Meld u aan met het account dat is geconfigureerd als:

    SMTP-gebruikersnaam

Keur de aangevraagde machtigingen goed.

Microsoft verwijst de browser terug naar Joomla.

Joomla wisselt de autorisatiecode vervolgens in voor OAuth-tokens en slaat het vernieuwingstoken op.

Daarna kan Joomla nieuwe toegangstokens verkrijgen zonder dat een interactieve aanmelding nodig is.

## Samenvatting van Google Gmail en Google Workspace

Gebruik voor Gmail of Google Workspace:

    SMTP-host:
    smtp.gmail.com
    
    SMTP-poort:
    587
    
    SMTP-beveiliging:
    STARTTLS
    
    SMTP-verificatie:
    OAuth 2.0
    
    Afzender-e-mailadres:
    user@example.com
    
    SMTP-gebruikersnaam:
    user@example.com
    
    OAuth2-client-ID:
    <Google OAuth Client ID>
    
    OAuth2-clientgeheim:
    <Google OAuth Client Secret>
    
    OAuth2-bereik:
    https://mail.google.com/
    
    OAuth2-autorisatie-URL:
    https://accounts.google.com/o/oauth2/v2/auth
    
    OAuth2-token-URL:
    https://oauth2.googleapis.com/token

Registreer deze omleidings-URI voor de Google OAuth-client:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

De OAuth-client moet het toepassingstype gebruiken:

    Webtoepassing

Afhankelijk van de doelgroep, publicatiestatus, configuratie van testgebruikers en aangevraagde bereiken, moet de OAuth-toepassing mogelijk worden gepubliceerd of op een andere manier beschikbaar worden gesteld aan de SMTP-gebruiker.

Wacht na het wijzigen van de configuratie van de OAuth-toepassing maximaal ongeveer één uur totdat de wijzigingen zijn doorgevoerd.

### Overzicht van Google

De Google-configuratie bestaat uit:

1.  Een Google Cloud-project maken of selecteren.
2.  Google Auth Platform / OAuth-toestemming configureren.
3.  Het vereiste Gmail-bereik configureren.
4.  Een Web OAuth-client maken.
5.  De Joomla-omleidings-URI configureren.
6.  De OAuth-toepassing publiceren of beschikbaar maken voor de beoogde gebruikers.
7.  Indien nodig wachten totdat configuratiewijzigingen zijn doorgevoerd.
8.  De OAuth-clientgegevens in Joomla invoeren.
9.  Het Gmail- of Google Workspace-account autoriseren.

Wijzigingen in de Google OAuth-configuratie, toestemmingsconfiguratie, bereiken, configuratie van testgebruikers of publicatie van de toepassing worden mogelijk niet onmiddellijk actief. Wacht in sommige gevallen maximaal ongeveer één uur voordat u ervan uitgaat dat een configuratie niet werkt.

### 1. Een Google Cloud-project maken of selecteren

Open Google Cloud Console.

Maak een nieuw project of selecteer een bestaand project dat bedoeld is voor de Joomla-installatie.

De OAuth-configuratie en -referenties behoren tot dit project.

### 2. Google Auth Platform configureren

Open:

    Google Auth Platform

Configureer het volgende van de toepassing:

    Branding
    Doelgroep
    Gegevenstoegang

Configureer minimaal:

*   toepassingsnaam
*   ondersteunings-e-mailadres
*   contactpersoon voor ontwikkelaars
*   beoogde doelgroep

Voor een Google Workspace-organisatie kan een toepassing die uitsluitend bedoeld is voor gebruikers binnen de organisatie normaal gesproken een interne doelgroep gebruiken.

Configureer voor externe toepassingen de juiste publicatiestatus en testgebruikers.

### 3. Het Gmail-bereik configureren

Gebruik voor OAuth-toegang tot Gmail SMTP:

    https://mail.google.com/

Hiermee wordt de OAuth-toegang verleend die vereist is voor Gmail SMTP-verificatie.

Google beschouwt het bereik als gevoelig of beperkt. Daarom kunnen aanvullende verificatievereisten van Google gelden voor openbare toepassingen.

Voor privégebruik binnen een organisatie, met name met Google Workspace, kunnen de vereisten anders zijn.

### 4. De OAuth-client maken

Open:

    Google Auth Platform
    → Clients

Maak een nieuwe OAuth-client.

Kies:

    Webtoepassing

Joomla is een webtoepassing aan de serverzijde en vereist een Web OAuth-client.

### 5. Configureer de omleidings-URI

Voeg onder de OAuth-client de geautoriseerde omleidings-URI toe:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

Gebruik de exacte Joomla-URL.

De volledige callback-URL moet worden geregistreerd.

Alleen het volgende registreren:

    https://www.example.com

is niet voldoende.

### 6. Publiceer of schakel de applicatie in

Afhankelijk van de geconfigureerde doelgroep en het type Google-account moet de applicatie mogelijk worden gepubliceerd of moeten gebruikers expliciet als testgebruikers worden toegevoegd.

Controleer voordat u problemen in Joomla onderzoekt of het account dat voor SMTP wordt gebruikt daadwerkelijk gemachtigd is om de OAuth-applicatie te autoriseren.

Geef na het wijzigen van:

*   doelgroep
*   testgebruikers
*   aangevraagde scopes
*   publicatiestatus
*   OAuth-clientconfiguratie

de wijzigingen enige tijd om zich te verspreiden.

In sommige gevallen kan dit ongeveer één uur duren.

### 7. Kopieer de OAuth-inloggegevens

Google verstrekt:

    Client ID
    Client Secret

Een Google Client ID ziet er normaal gesproken ongeveer als volgt uit:

    123456789012-example.apps.googleusercontent.com

Kopieer beide waarden naar Joomla.

Houd het Client Secret privé.

### 8. Configureer Joomla

Gebruik:

    SMTP Host:
    smtp.gmail.com
    
    SMTP Port:
    587
    
    SMTP Security:
    STARTTLS
    
    SMTP Authentication:
    OAuth 2.0
    
    From Email Address:
    user@example.com
    
    SMTP Username:
    user@example.com

Het **From Email Address** en de **SMTP Username** moeten normaal gesproken identiek zijn.

Het gebruik van een ander afzenderadres kan aanvullende alias- of delegatieconfiguratie in Google Workspace of Gmail vereisen.

#### Google OAuth2 Client ID

Gebruik de OAuth Client ID die in Google Cloud is aangemaakt.

#### Google OAuth2 Client Secret

Gebruik het geheim dat voor de Google OAuth-client is aangemaakt.

#### Google OAuth2 Scope

https://mail.google.com/

#### Google OAuth2 Authorize URL

https://accounts.google.com/o/oauth2/v2/auth

#### Google OAuth2 Token URL

https://oauth2.googleapis.com/token

### 9. Autoriseer het account

Sla de Joomla-configuratie op.

Start de OAuth-autorisatie.

Joomla leidt de beheerder door naar Google.

Meld u aan met het Gmail- of Google Workspace-account dat is geconfigureerd als:

    SMTP Username

Keur de aangevraagde Gmail-machtiging goed.

Google leidt u terug naar Joomla.

Joomla wisselt de autorisatiecode uit voor OAuth-tokens en slaat het vernieuwingstoken op.

Het vernieuwingstoken wordt vervolgens gebruikt om nieuwe kortstondige toegangstokens aan te vragen wanneer SMTP-authenticatie vereist is.

## Laatste controle

Controleer nadat de configuratie is voltooid het volgende:

*   SMTP-authenticatie is ingesteld op `OAuth 2.0`.
*   From Email Address komt overeen met de SMTP-gebruikersnaam.
*   De SMTP-gebruikersnaam komt overeen met de geautoriseerde mailbox.
*   De Client ID is correct.
*   Het Client Secret is correct.
*   De scope komt overeen met de provider.
*   De autorisatie-URL is correct.
*   De token-URL is correct.
*   De Joomla-callback-URL is exact bij de provider geregistreerd.
*   De OAuth-applicatie is ingeschakeld of gepubliceerd voor de betreffende gebruiker.
*   Wijzigingen aan de providerzijde hebben voldoende tijd gehad om zich te verspreiden.
*   Joomla heeft de OAuth-autorisatie succesvol voltooid.
*   Joomla heeft een vernieuwingstoken ontvangen.
*   Een Joomla-test-e-mail kan succesvol worden verzonden.

*Vertaald door openai.com*