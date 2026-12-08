<div align="center">

<h1 style="font-size:3.5em; font-weight:900; letter-spacing:-1px;">🎣 Gophish Lab</h1>

<h3>Del riesgo humano a una defensa medible</h3>
<h4>Simulación controlada de phishing · GoPhish + Mailpit · Kali Linux</h4>

![Version](https://img.shields.io/badge/version-1.1.0-blue?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)
![Platform](https://img.shields.io/badge/platform-Kali%20Linux-purple?style=for-the-badge&logo=linux)
![Status](https://img.shields.io/badge/status-lab%20completado-success?style=for-the-badge)

</div>

## 🚀 Descripción

Laboratorio práctico en el que construí y ejecuté una campaña completa de phishing simulado en un entorno aislado —Kali Linux + GoPhish + Mailpit en VirtualBox— para demostrar cómo se produce la exposición y qué controles la reducen.

El recorrido de la demostración es:

**SIMULACIÓN → EVIDENCIA → RIESGO → DEFENSA**

> ⚠️ Todos los escenarios son simulaciones de laboratorio con cuentas sintéticas. Las marcas visibles forman parte de escenarios imitados con fines educativos, sin afiliación, patrocinio ni endorsement de las empresas representadas. La demo pública no captura datos de visitantes.

---

## 🛠️ Tecnologías utilizadas

* 🐉 Kali Linux (VirtualBox)
* 🎣 GoPhish
* 📬 Mailpit
* 🌐 HTML5
* 🔧 Git / GitHub
* ☁️ Cloudflare Workers (publicación de la evidencia)

---

## 📂 Estructura del proyecto

```text
Gophish-Lab/
│
├── index.html               # Demo pública: recorrido Simulación → Evidencia → Riesgo → Defensa
├── app.js                   # Lightbox accesible + scrollspy
├── worker.js                # Headers de seguridad + CSP + 404 personalizada
├── wrangler.toml            # Deploy Cloudflare Workers
├── screenshots/
│   └── redesign/            # Derivadas publicadas: recortadas y con valores sensibles enmascarados
├── report/                  # Informe de hallazgos (agregados, sin PII)
├── templates/               # Email template (starter Acme, marca ficticia)
├── campaign/                # Runbook de campaña reutilizable
├── config/                  # Perfil SMTP Mailpit de ejemplo (sin credenciales)
└── README.md
```

> 📝 Las capturas originales del laboratorio se conservan en un archivo local, fuera de Git y del despliegue. En este repositorio solo circulan las versiones derivadas de `screenshots/redesign/`, recortadas al panel de la herramienta y con identidad y valores enmascarados.

---

## 01 · Simulación — cómo se construyó la campaña

### Correo simulado renderizado en Mailpit

![Email simulado en Mailpit](screenshots/redesign/03-mailpit-email-rendered.png)
> Comunicación imitada dentro del laboratorio (saludo personalizado enmascarado), verificada en Mailpit local. El remitente del escenario es ficticio (`@empresa-ficticia.com`).

### Plantillas en GoPhish

![Plantillas de correo en GoPhish](screenshots/redesign/02-email-template-editor.png)
> Plantilla HTML con variables de GoPhish (`{{.FirstName}}`, `{{.URL}}`). El nombre de la plantilla evidencia el escenario interno del lab; no implica afiliación con la marca.

### Landing de laboratorio

![Configuración de landing en GoPhish](screenshots/redesign/04-landing-page-login.png)
> Configuración interna del laboratorio aislado. Esta opción de captura existe solo dentro del lab: la demo pública de este sitio no recoge datos de visitantes.

---

## 02 · Evidencia — qué registraron las herramientas

### Dashboard GoPhish

![Dashboard GoPhish](screenshots/redesign/01-gophish-dashboard.png)
> Resultados registrados de la campaña “Viernes 12”: Sent 1/1 · Opened 1/1 · Clicked 1/1 · Submitted 1/1 · Reported 0/1.

### Timeline forense

![Timeline forense](screenshots/redesign/07-credentials-captured.png)
> Secuencia completa con horarios. La identidad, el correo, el identificador del resultado y los **valores** de los parámetros están enmascarados: GoPhish registró los parámetros `username` y `password` de la cuenta de prueba, pero sus valores no se publican.

| Evento | Timestamp | Delta |
|---|---|---|
| Email Sent | 7:17:49 pm | baseline |
| Email Opened | 7:17:59 pm | +10 seg |
| Clicked Link | 7:18:05 pm | +16 seg |
| Submitted Data | 7:20:55 pm | +3 min 06 seg |

> OS/navegador informados por el cliente (User-Agent): Linux x86_64 · Firefox 140.0. Es información declarada por el navegador, no una identificación concluyente del dispositivo.

---

## 03 · Riesgo — qué significa lo registrado

- **Muestra del caso:** 1 destinatario de prueba (n=1). Los conteos describen este laboratorio; no son estadística de ninguna empresa.
- `Opened` y `Clicked` son eventos que registra GoPhish: no prueban por sí solos una acción humana (puede haber escáneres y aperturas automáticas).
- `Submitted Data` demuestra que la landing simulada recibió parámetros de la cuenta de prueba; **no** que una cuenta real haya sido comprometida.
- `Reported 0/1`: no hubo eventos de reporte en el registro de la campaña. La instrumentación se limita al registro de GoPhish de este caso.
- Tiempo entre el envío y el registro de datos: **3 min 06 seg**.

---

## 04 · Defensa — qué controles reducen el riesgo

| Control | Qué aporta | Momento que corta |
|---|---|---|
| SPF / DKIM / DMARC + protección de enlaces | Autentican el dominio y ayudan a decidir sobre correo no autenticado; se complementan con confirmación por canal independiente | Clicked Link |
| MFA resistente al phishing (passkeys / FIDO2) | Reduce el riesgo de que una contraseña capturada termine en una cuenta comprometida —no impide por sí solo que alguien la escriba en una landing falsa— | Uso de la credencial en Submitted Data |
| Botón de reporte + triage | Convierte cada correo sospechoso en telemetría medible (tiempo hasta el primer reporte) | Reported 0/1 |

El starter versionado en `templates/email-template.html` usa la marca ficticia **Acme S.A.**

---

## 🌐 Demo pública

**[gophishlab.lucaslean1806.workers.dev](https://gophishlab.lucaslean1806.workers.dev)**

> 🛡️ La demo es material demostrativo sin captura de datos. El laboratorio real corre aislado en Kali + Mailpit; los targets y valores de prueba nunca salen del lab.

## 📊 Resultados de la Campaña (caso de laboratorio, n=1)

| Métrica | Resultado registrado |
|---|---|
| Email Sent | 1/1 |
| Email Opened | 1/1 |
| Clicked Link | 1/1 |
| Submitted Data | 1/1 |
| Email Reported | 0/1 |
| Tiempo hasta el registro de datos | 3 min 6 seg |

---

## 📚 Aprendizajes

* Diseño de campañas de phishing controladas y autorizadas
* Configuración de perfiles SMTP locales (Mailpit)
* Creación de plantillas de correo y landings simuladas de laboratorio
* Análisis de evidencia: timeline, eventos y User-Agent informado
* Traducción de hallazgos en controles defensivos medibles

---

## ⚖️ Aviso ético

Este repositorio tiene fines exclusivamente educativos, demostrativos y de capacitación en ciberseguridad. El laboratorio se ejecutó en un entorno aislado, con cuentas sintéticas y sin sistemas de producción. No se promueve el uso indebido ni ofensivo de las herramientas documentadas.
