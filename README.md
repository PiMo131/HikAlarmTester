# Hikvision Alarm Tester

Een eenvoudige HTML-testpagina om alarmen en events te versturen naar **HikCentral Professional** en **Hikvision camera's** via HTTP/ISAPI.

> Geen installatie vereist — open het HTML-bestand in je browser en je bent klaar.

---

## Bestanden

| Bestand | Omschrijving |
|---|---|
| `hikcentral-alarm-test.html` | Test-events sturen naar HikCentral Professional via OpenAPI |
| `hikvision-alarm-test.html` | Alarmen sturen naar Hikvision camera's / NVR via ISAPI |

---

## HikCentral Professional (`hikcentral-alarm-test.html`)

### Werking

De pagina stuurt een `POST` request naar het HikCentral OpenAPI endpoint:

```
POST /openapi/v1/event/alarm/receive
```

Authenticatie gebeurt via **HMAC-SHA256 signing** — volledig in de browser berekend via de WebCrypto API. Er wordt geen externe server of library gebruikt.

### Vereisten

- HikCentral Professional **v2.0 of hoger**
- Een beheerdersaccount
- Een aangemaakte API-applicatie met App Key + App Secret

### API Key aanmaken in HikCentral

1. Log in als beheerder
2. Ga naar **Systeem → Algemeen → Openbaar API-beheer**  
   *(Engels: System → General → Open API Management)*
3. Klik op **Toevoegen**
4. Geef de applicatie een naam en klik op **Opslaan**
5. Kopieer de **App Key** en **App Secret**

> ⚠️ De App Secret is na het aanmaken maar één keer volledig zichtbaar. Sla hem direct op.

### Gebruik

1. Open `hikcentral-alarm-test.html` in je browser
2. Vul in:
   - IP-adres en poort van de HikCentral server (standaard poort `443`)
   - App Key en App Secret
   - Alarmnaam, niveau en omschrijving
3. Klik op **Stuur Test Event**
4. Controleer het log onderaan de pagina

---

## Hikvision Camera / NVR (`hikvision-alarm-test.html`)

### Werking

De pagina stuurt een `PUT` request naar het ISAPI-endpoint van het apparaat:

```
PUT /ISAPI/alarm/IO/outputs/{id}/trigger
PUT /ISAPI/alarm/virtual/{channel}/trigger
```

Authenticatie via **HTTP Digest Auth** — volledig in de browser berekend.

### Vereisten

- Hikvision camera, NVR of DVR met ISAPI ingeschakeld
- Beheerdersaccount

### ISAPI inschakelen

Ga op het apparaat naar:  
**Configuratie → Netwerk → Geavanceerd → Integratieprotocol → ISAPI inschakelen**

### Gebruik

1. Open `hikvision-alarm-test.html` in je browser
2. Vul IP, poort, gebruikersnaam en wachtwoord in
3. Kies het type alarm (IO uitgang of virtueel) en het kanaal
4. Klik op **Stuur Alarm**

---

## CORS

Browsers blokkeren standaard requests naar andere domeinen en lokale IP-adressen. Dit is een browserbeperking, geen bug in de tool.

**Oplossingen:**

- Open het HTML-bestand lokaal via `file://` met een CORS-browserextensie zoals [CORS Unblock](https://chrome.google.com/webstore/detail/cors-unblock/lfhmikememgdcahcdlaciloancbhjino)
- Draai een lokale webserver:
  ```bash
  python -m http.server 8080
  ```
  Open dan `http://localhost:8080/hikcentral-alarm-test.html`
- Zet een reverse proxy op (nginx, Caddy) die de requests doorstuurt

> ⚠️ GitHub Pages werkt **niet** voor deze tool, omdat HTTPS-pagina's geen requests mogen doen naar lokale HTTP-apparaten (mixed content beleid).

---

## Technische details

| Onderdeel | Technologie |
|---|---|
| HMAC-SHA256 signing | WebCrypto API (native browser) |
| MD5 voor Content-MD5 | Pure JavaScript implementatie |
| HTTP Digest Auth | Pure JavaScript implementatie |
| Dependencies | Geen — volledig standalone HTML |

---

## Licentie

MIT — vrij te gebruiken en aan te passen.
