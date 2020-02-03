# [VertretungToday](https://vertretungtoday.de/)
* App ausprobieren
* Technologie dahinter
* Kleine Tour durch Teile des Codes
  * JSON Web Tokens
  * Moodle "Api"/Scraper

## Technologie
### [Backend](https://github.com/Kage0x3B/vertretung-today-backend)
Spring Boot
### [Frontend](https://github.com/Kage0x3B/vertretung-today-frontend)
[Svelte](https://svelte.dev/)
## JSON Web Tokens
[JSON Web Token Flow](https://cloud.syscy.de/index.php/s/8SL72TzGcGEGkYz/preview)
```json
{
  "sub": "1234567890",
  "name": "John Doe",
  "admin": true
}
```

wird zu:

![JSON Web Token Structure](https://cloud.syscy.de/index.php/s/QbgPrMFCNa5EWCL/preview)

## Moodle Api/Scraper

![Moodle Vertretungsplan](https://cloud.syscy.de/index.php/s/F3cgdRH5DiMFcaK/preview)