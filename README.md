# CertSentinel

## Fuentes de datos

Límites de peticiones comprobados el 1 de diciembre de 2026.

1. **Certificate Transparency logs** (Google, Cloudflare, DigiCert, Sectigo, Let's Encrypt y otros) · streaming · https://www.gstatic.com/ct/log_list/v3/log_list.json
   Registros públicos donde se apunta cada certificado HTTPS que se emite en el mundo. Permiten ver los dominios nuevos en el momento en que nacen, tanto los de webs falsas como los servidores reales de las organizaciones. El enlace es la lista oficial de logs que publica Google.
   **Límite:** no hay un límite común publicado; cada operador pone el suyo. En los logs clásicos, cada petición devuelve un máximo de entradas que varía según el log (unas 32 en los de Google, 256 en los de Let's Encrypt y 1.024 en los de Cloudflare, según medidas de terceros), y quien pide demasiado rápido puede quedar bloqueado temporalmente. Los logs nuevos (*tiled*) se leen como ficheros cacheables y, con un cliente que se identifica y no se adelanta, no se llega al límite.

2. **URLhaus** (abuse.ch) · streaming · https://urlhaus.abuse.ch/api/
   Base de datos de URLs que distribuyen malware, confirmadas por la comunidad de seguridad.
   **Límite:** no publica una cifra. Es gratuita bajo una política de uso justo, y abuse.ch puede cortar el acceso si se abusa. Requiere una clave gratuita (Auth-Key).

3. **ThreatFox** (abuse.ch) · streaming · https://threatfox.abuse.ch/api/
   Base de datos de indicadores de compromiso (IPs, dominios y hashes) asociados a familias de malware.
   **Límite:** el mismo que URLhaus: uso justo sin cifra publicada y clave gratuita obligatoria. Para uso comercial puede hacer falta la API de pago.

4. **OpenPhish** (OpenPhish) · batch · https://openphish.com/feed.txt
   Lista gratuita de URLs de phishing confirmadas.
   **Límite:** no publica límite de peticiones. El feed gratuito se actualiza unas cada 12 horas (según fuentes de terceros), así que basta con descargarlo un par de veces al día.

5. **NVD: National Vulnerability Database** (NIST) · batch · https://services.nvd.nist.gov/rest/json/cves/2.0
   Base de datos del Gobierno de EEUU con todas las vulnerabilidades conocidas (CVE): su descripción, su gravedad (CVSS), el tipo de fallo (CWE) y los productos afectados.
   **Límite:** 5 peticiones cada 30 segundos sin clave y 50 peticiones cada 30 segundos con clave gratuita.

6. **CVE List** (CVE Program, MITRE/CISA) · batch · https://github.com/CVEProject/cvelistV5
   Lista oficial de vulnerabilidades CVE, con los datos que aporta quien publica cada una, entre ellos el fabricante y el producto afectado. Se actualiza cada pocos minutos.
   **Límite:** al ser un repositorio de GitHub, se descarga con `git clone` y `git pull`, que no tienen un límite publicado. Si se usa la API de GitHub: 60 peticiones por hora sin autenticar y 5.000 por hora con token.

7. **KEV: Known Exploited Vulnerabilities** (CISA) · batch · https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
   Catálogo de la agencia de ciberseguridad de EEUU con las vulnerabilidades que se sabe que se están explotando en ataques reales, e indica si se han usado en campañas de ransomware.
   **Límite:** no publica límite. Es un único fichero JSON, cacheado unos 27 minutos, así que basta con descargarlo una vez al día.

8. **EPSS: Exploit Prediction Scoring System** (FIRST) · batch · https://api.first.org/data/v1/epss
   Para cada vulnerabilidad, la probabilidad de que se explote en los próximos 30 días. La calcula a diario un modelo de machine learning.
   **Límite:** 1.000 peticiones por minuto sin autenticación (si se supera, error 429 y bloqueo temporal). Cada petición puede devolver hasta 10.000 registros. También hay un CSV diario con todas las puntuaciones.

9. **RIPEstat** (RIPE NCC) · batch · https://stat.ripe.net/
   Servicio del registro oficial de direcciones IP de Europa. Indica a qué red, organización y país pertenece cada IP.
   **Límite:** no publica un límite general, pero pide registrarse si se van a hacer más de 1.000 peticiones al día e identificarse con el parámetro `sourceapp`. Algunos endpoints tienen límites propios y responden con error 429.

10. **RDAP** (registros de dominios, vía rdap.org) · batch · https://rdap.org/
    Protocolo estándar para consultar los datos de registro de un dominio, como su fecha de creación. Sustituye al antiguo WHOIS.
    **Límite:** 10 peticiones cada 10 segundos (si se supera, error 429). No cubre los dominios `.es`.

11. **Avisos de INCIBE-CERT** (INCIBE) · batch · https://www.incibe.es/incibe-cert/alerta-temprana/avisos/feed
    Avisos oficiales de seguridad del Instituto Nacional de Ciberseguridad de España sobre vulnerabilidades y campañas de fraude.
    **Límite:** no publica límite. El RSS devuelve los 10 últimos avisos, así que basta con consultarlo unas pocas veces al día.

12. **Tranco** (KU Leuven y TU Delft) · batch · https://tranco-list.eu/
    Ranking académico del millón de dominios más populares del mundo. Sirve para distinguir las webs legítimas conocidas.
    **Límite:** la descarga de la lista no tiene límite publicado y se actualiza una vez al día. Su API permite 1 consulta por segundo y generar 1 lista a la vez.

13. **crt.sh** (Sectigo) · batch · https://crt.sh/
    Buscador sobre los Certificate Transparency logs para hacer consultas históricas, por ejemplo todos los certificados de un dominio.
    **Límite:** 5 peticiones por minuto por IP en la web, y 5 conexiones simultáneas en su base de datos pública (según el equipo de Sectigo en 2023). Además es lento: unos 44 segundos por consulta en nuestra prueba.

14. **MITRE ATT&CK** (MITRE) · batch · https://github.com/mitre/cti
    Enciclopedia de las técnicas que usan los atacantes, publicada en formato STIX.
    **Límite:** el mismo que la CVE List, porque también es un repositorio de GitHub. Se actualiza un par de veces al año.

## Referencias de los límites

- NVD: https://nvd.nist.gov/developers/start-here
- EPSS (API de FIRST): https://api.first.org/
- RIPEstat: https://stat.ripe.net/docs/data_api
- RDAP: https://about.rdap.org/
- Tranco: https://tranco-list.eu/api_documentation
- abuse.ch (condiciones de uso): https://abuse.ch/terms-of-use/
- GitHub: https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api
- crt.sh: https://groups.google.com/g/crtsh/c/QXQFoy331pE y https://groups.google.com/g/crtsh/c/NZJntKrBdmg
- CT logs: https://groups.google.com/a/chromium.org/g/ct-policy/c/ENqNiijc-O4 y https://groups.google.com/a/chromium.org/g/ct-policy/c/KCzYEIIZSxg
- OpenPhish (frecuencia del feed): https://bolster.ai/blog/phishing-threat-intelligence
