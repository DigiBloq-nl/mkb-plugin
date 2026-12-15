> Gewijzigd door Pitije (DigiBloq), 2026, op basis van Anthropic small-business v1.35.3 (Apache-2.0).

# Naslag campagnes klaarzetten in HubSpot

Vereist: **HubSpot Marketing Hub Professional** (of hoger).  
Basis-URL: `https://api.hubapi.com`  
Authenticatie: Bearer-token (OAuth 2.0 of token van een private app).

---

## Inhoud

1. [Abonnement controleren](#abonnement-controleren)
2. [Een campagne aanmaken](#een-campagne-aanmaken)
3. [Een socialmediabericht aanmaken](#een-socialmediabericht-aanmaken)
4. [De ingeplande wachtrij controleren](#de-ingeplande-wachtrij-controleren)
5. [CSV-uitweg (zonder Professional)](#csv-uitweg-zonder-professional)
6. [Veldenoverzicht](#veldenoverzicht)

---

## Abonnement controleren

Weet je niet zeker of de gebruiker Marketing Hub Professional heeft:

```
GET /crm/v3/objects/companies?limit=1
```

Kijk naar het `subscriptionType` van het account. Geeft de API een 403 op de
social-eindpunten, zeg dan tegen de gebruiker: "Campagnes klaarzetten in HubSpot
vraagt Marketing Hub Professional. Je huidige abonnement heeft dat niet. Ik kan
in plaats daarvan een CSV met de planning maken. Is dat goed?"

---

## Een campagne aanmaken

```
POST /marketing/v3/campaigns
{
  "name": "Zomeractie 2026: social",
  "startDate": "2026-06-01",
  "endDate":   "2026-06-30",
  "currencyCode": "<valuta uit het blok met bedrijfsgegevens, bijvoorbeeld EUR>",
  "utm": {
    "source": "social",
    "medium": "owned",
    "campaign": "zomeractie-2026"
  }
}
```

Antwoord: `{ "id": "<campaign_id>", ... }`; bewaar dit om socialmediaberichten aan te koppelen.

---

## Een socialmediabericht aanmaken

Eén aanroep per planningsregel. Klaarzetten als `SCHEDULED`, nooit als `PUBLISHED`.

```
POST /marketing/v3/social/posts
{
  "campaignId": "<campaign_id>",
  "channelId":  "<hubspot_channel_id>",
  "content": {
    "body": "<approved caption text>"
  },
  "scheduledAt": "2026-06-03T10:00:00+02:00",
  "attachments": [
    {
      "url": "<canva_export_png_url>"
    }
  ],
  "status": "SCHEDULED"
}
```

**`channelId`**: het HubSpot Social-account-ID (niet de naam van het platform).
Gekoppelde accounts opvragen:
```
GET /marketing/v3/social/channels
```
Koppel op `type` (`INSTAGRAM`, `FACEBOOK`, `TWITTER`, `LINKEDIN`) en gebruik het veld `id`.

**`scheduledAt`**: moet in de toekomst liggen (ten opzichte van het moment van
de API-aanroep). Gebruik 12:00 uur lokale tijd van de ondernemer (standaard
Europe/Amsterdam) tenzij hij iets anders opgeeft, en neem de tijdzoneverschuiving
op (zomertijd +02:00, wintertijd +01:00).

---

## De ingeplande wachtrij controleren

Na het klaarzetten van alle berichten:

```
GET /marketing/v3/social/posts?status=SCHEDULED&campaignId=<campaign_id>
```

Toon de resultaten in een tabel: datum, kanaal, eerste 60 tekens van het bijschrift, status.
Geef de directe URL van de campagne in HubSpot:
`https://app.hubspot.com/content/{portalId}/social/campaigns/{campaign_id}`

Zeg tegen de gebruiker: "De berichten zijn ingepland en worden automatisch
gepubliceerd. Je kunt elk bericht vóór het verzendmoment in HubSpot annuleren of aanpassen."

---

## CSV-uitweg (zonder Professional)

Is klaarzetten in HubSpot niet beschikbaar, exporteer dan een CSV die de gebruiker
kan importeren in Buffer, Later of de planner van zijn keuze.

Kolomkoppen:
```
Date,Time,Channel,Caption,ImageURL,Status
```

Voorbeeldregel:
```
2026-06-03,10:00 CEST,Instagram,"Zomeractie: 30% korting op kaarsen ☀️ ...",https://canva.com/export/...,Scheduled
```

Zeg tegen de gebruiker: "Ik heb een CSV met de planning gemaakt, omdat je
HubSpot-abonnement geen klaarzetten van socialmediaberichten heeft. Je kunt hem
importeren in Buffer of Later. [bestandspad]"

---

## Veldenoverzicht

| Veld | Type | Opmerkingen |
|-------|------|-------|
| `campaignId` | string | UUID uit het aanmaken van de campagne |
| `channelId` | string | Uit `GET /social/channels` |
| `content.body` | string | Bijschrift; maximaal 2.000 tekens |
| `scheduledAt` | ISO 8601 | Moet in de toekomst liggen; neem de tijdzoneverschuiving op |
| `attachments[].url` | string | Openbare URL (een Canva-export-URL werkt) |
| `status` | enum | Altijd `"SCHEDULED"`, nooit `"PUBLISHED"` |
