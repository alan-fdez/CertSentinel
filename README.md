# CertSentinel

## Fuentes de datos

1. **Certificate Transparency logs** (Google, Cloudflare, DigiCert, Sectigo, Let's Encrypt y otros) · streaming · https://www.gstatic.com/ct/log_list/v3/log_list.json
   Registros públicos donde se apunta cada certificado HTTPS que se emite en el mundo. Permiten ver los dominios nuevos en el momento en que nacen, tanto los de webs falsas como los servidores reales de las organizaciones. El enlace es la lista oficial de logs que publica Google.

2. **URLhaus** (abuse.ch) · streaming · https://urlhaus.abuse.ch/api/
   Base de datos de URLs que distribuyen malware, confirmadas por la comunidad de seguridad. Requiere una clave gratuita.

3. **ThreatFox** (abuse.ch) · streaming · https://threatfox.abuse.ch/api/
   Base de datos de indicadores de compromiso (IPs, dominios y hashes) asociados a familias de malware. Requiere una clave gratuita.

4. **OpenPhish** (OpenPhish) · batch · https://openphish.com/feed.txt
   Lista gratuita de URLs de phishing confirmadas.

5. **NVD: National Vulnerability Database** (NIST) · batch · https://services.nvd.nist.gov/rest/json/cves/2.0
   Base de datos del Gobierno de EEUU con todas las vulnerabilidades conocidas (CVE): su descripción, su gravedad (CVSS), el tipo de fallo (CWE) y los productos afectados.

6. **CVE List** (CVE Program, MITRE/CISA) · batch · https://github.com/CVEProject/cvelistV5
   Lista oficial de vulnerabilidades CVE, con los datos que aporta quien publica cada una, entre ellos el fabricante y el producto afectado. Se actualiza cada pocos minutos.

7. **KEV: Known Exploited Vulnerabilities** (CISA) · batch · https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
   Catálogo de la agencia de ciberseguridad de EEUU con las vulnerabilidades que se sabe que se están explotando en ataques reales, e indica si se han usado en campañas de ransomware.

8. **EPSS: Exploit Prediction Scoring System** (FIRST) · batch · https://api.first.org/data/v1/epss
   Para cada vulnerabilidad, la probabilidad de que se explote en los próximos 30 días. La calcula a diario un modelo de machine learning.

9. **RIPEstat** (RIPE NCC) · batch · https://stat.ripe.net/
   Servicio del registro oficial de direcciones IP de Europa. Indica a qué red, organización y país pertenece cada IP.

10. **RDAP** (registros de dominios, vía rdap.org) · batch · https://rdap.org/
    Protocolo estándar para consultar los datos de registro de un dominio, como su fecha de creación. Sustituye al antiguo WHOIS.

11. **Avisos de INCIBE-CERT** (INCIBE) · batch · https://www.incibe.es/incibe-cert/alerta-temprana/avisos/feed
    Avisos oficiales de seguridad del Instituto Nacional de Ciberseguridad de España sobre vulnerabilidades y campañas de fraude.

12. **Tranco** (KU Leuven y TU Delft) · batch · https://tranco-list.eu/
    Ranking académico del millón de dominios más populares del mundo. Sirve para distinguir las webs legítimas conocidas.

13. **crt.sh** (Sectigo) · batch · https://crt.sh/
    Buscador sobre los Certificate Transparency logs para hacer consultas históricas, por ejemplo todos los certificados de un dominio.

14. **MITRE ATT&CK** (MITRE) · batch · https://github.com/mitre/cti
    Enciclopedia de las técnicas que usan los atacantes, publicada en formato STIX.
