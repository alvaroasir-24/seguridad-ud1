# UT1 · Actividades y prácticas — Fundamentos de la Seguridad Informática

**Módulo:** Seguridad y Alta Disponibilidad (SAD) · **Ciclo:** 2.º ASIR · **RA1**  
**Alumno:** Álvaro Martín

Material de la UT1 en dos ficheros:

| Fichero | Contenido |
| :--- | :--- |
| `UT1_apuntes.md` | Teoría para el alumnado: 14 temas (introducción, CIDAN, conceptos, física/lógica, activa/pasiva, buenas prácticas, control de acceso, ingeniería social, criptografía, vulnerabilidades, rootkits, perímetro, forense) y glosario. |
| `UT1_practicas.md` | Las actividades de aula (AA1–AA9), las prácticas de laboratorio (P1–P9) y un anexo docente con secuenciación, evaluación y claves de corrección. |

> **Fuentes:** apuntes originales en PDF aportados y guía del SAI del aula (`configuracion_sai.odt`, SAI Riello iDialog + PowerShield, Aula 16).  
> **Para el docente:** imprime solo las Partes A y B para el alumnado. Las claves de corrección y la evaluación están agrupadas en la Parte C.

---

## Índice General

| Bloque | Código | Título | CE | Sesión |
| :--- | :--- | :--- | :--- | :--- |
| Introducción | §0 | Mapa de criterios, ámbito de laboratorio y entregables | todos | — |
| A · Actividades de aula | AA1 | Matriz de riesgo | a | 2–3 |
| A · Actividades de aula | AA2 | Análisis de un incidente | a | 2–3 |
| A · Actividades de aula | AA3 | Clasificar medidas de seguridad | b | 4 |
| A · Actividades de aula | AA4 | Clasificar vulnerabilidades | c | 2–3 |
| A · Actividades de aula | AA5 | Ingeniería social | d | 7 |
| A · Actividades de aula | AA6 | Biometría: ventajas y límites | f | 8–9 |
| A · Actividades de aula | AA7 | Criptografía en reposo y en tránsito | g | 11 |
| A · Actividades de aula | AA8 | Diseño de protección perimetral | h | 14 |
| A · Actividades de aula | AA9 | Fases del análisis forense | i | 15 |
| B · Prácticas de laboratorio | P1 | Directivas de seguridad local en Windows | e | 8–9 |
| B · Prácticas de laboratorio | P2 | Política de contraseñas en Linux (PAM) | e | 8–9 |
| B · Prácticas de laboratorio | P3 | Cifrado de una carpeta con eCryptfs (optativa) | g | autónoma |
| B · Prácticas de laboratorio | P4 | Recuperación de credenciales (Ophcrack / John) | g | autónoma |
| B · Prácticas de laboratorio | P5 | Integridad y anti-rootkit: SFC, DISM y rkhunter | a | 10 + autónoma |
| B · Prácticas de laboratorio | P6 | Proteger el gestor de arranque GRUB | h | demo en 14 + autónoma |
| B · Prácticas de laboratorio | P7 | SAI: tipos, dimensionado y monitorización | a, b | 5 |
| B · Prácticas de laboratorio | P8 | Copias de seguridad incrementales con tar | a, b | 6 |
| B · Prácticas de laboratorio | P9 | Cifrado de volúmenes con LUKS | g | 12–13 |
| C · Anexo docente | C.1 | Secuenciación por sesiones (16 h) | — | — |

---

## 0. Mapa de criterios y ámbito de laboratorio

### Cobertura de criterios de evaluación (RA1)

| CE | Criterio | Peso | Teoría (apuntes) | Actividad de aula | Práctica |
| :--- | :--- | :--- | :--- | :--- | :--- |
| a | Valorar la importancia de asegurar privacidad, coherencia y disponibilidad | 1,59 | §3, §4, §6.2, §12 | AA1, AA2 | P5, P7, P8 |
| b | Describir las diferencias entre seguridad física y lógica | 1,59 | §5, §6 | AA3 | P7, P8 |
| c | Clasificar las principales vulnerabilidades según tipología y origen | 1,59 | §11 | AA4 | — |
| d | Contrastar la incidencia de la ingeniería social en los fraudes informáticos | 1,59 | §9 | AA5 | — |
| e | Adoptar políticas de contraseñas | 1,59 | §8.2 | — | P1, P2 |
| f | Valorar las ventajas de los sistemas biométricos | 1,59 | §8.3 | AA6 | — |
| g | Aplicar técnicas criptográficas en almacenamiento y transmisión | 1,59 | §10 | AA7 | P3, P4, P9 |
| h | Reconocer la necesidad de un plan integral de protección perimetral | 1,59 | §13, §8.1 | AA8 | P6 (arranque) |
| i | Identificar las fases del análisis forense ante ataques | 1,59 | §14 | AA9 | — |
| **Total** | **RA1** | **14,31** | | | |

Los 9 criterios quedan cubiertos, cada uno con teoría y al menos una actividad o práctica. Reparto del CE g: el almacenamiento se trabaja en P9 (y P3, optativa) y la transmisión en AA7.

### Ámbito de laboratorio

Las prácticas de recuperación de credenciales (P4) y de acceso por GRUB (P6) se realizan exclusivamente sobre máquinas virtuales propias o autorizadas por el centro, con fines de comprensión de la seguridad. No se aplican sobre sistemas de terceros. El objetivo pedagógico es entender por qué determinadas defensas (cifrado de disco, contraseñas robustas, control de arranque) son necesarias. En LUKS (P9) y en SSH (AA7) se hace una instantánea de la VM antes de empezar. La simulación de corte eléctrico de P7 se hace solo con equipos de prueba.

### Entregables mínimos exigibles

- **P1/P2:** capturas de la política de contraseñas aplicada en Windows y en Linux, incluyendo los mensajes de rechazo → CE e.
- **P5:** log de SFC (extracto CBS) + informe de `rkhunter` → CE a (integridad).
- **P7:** cálculo de dimensionado del SAI con el tipo elegido y justificado, y captura de la monitorización → CE a/b (disponibilidad).
- **P8:** salidas de las copias completa e incrementales, restauración verificada con `diff -r` y comprobación de hashes → CE a/b (disponibilidad).
- **P9 (y, opcionalmente, P3):** evidencias del volumen LUKS (ver su entrega y rúbrica propias) → CE g (reposo).
- **AA7:** capturas de GnuPG, TLS y SSH con respuestas → CE g (tránsito).
- **P4:** documento PDF del proceso Ophcrack/John con conclusiones sobre longitud y complejidad → CE g (refuerzo).
- **AA8:** esquema perimetral → CE h.

---

# Parte A · Actividades de aula

## AA1 · Matriz de riesgo — CE a

**Nombre/s:** Álvaro Martín · **Fecha:** 20/10/2026 · **Tiempo:** 20 min

> **Recordatorio:** Riesgo = Probabilidad × Impacto. Escala 1–4 (1 insignificante, 2 baja, 3 mediana, 4 alta). Niveles: bajo 1–6 · medio 8–9 · alto 12–16.

Completa la tabla para 6 activos del aula/centro. Asigna probabilidad e impacto, calcula el riesgo y su nivel.

| Activo | Amenaza principal | Prob. (1–4) | Impacto (1–4) | Riesgo (P×I) | Nivel |
| :--- | :--- | :---: | :---: | :---: | :---: |
| Servidor de archivos | Infección por ransomware / Pérdida de datos | 2 | 4 | 8 | Medio |
| Switch del aula | Fallo eléctrico / Sobretensión | 2 | 3 | 6 | Bajo |
| Portátil docente | Robo o pérdida del dispositivo | 3 | 3 | 9 | Medio |
| NAS de copias de seguridad | Ataque de ransomware / Borrado accidental | 2 | 4 | 8 | Medio |
| Web del centro | Ataque de denegación de servicio (DDoS) / Defacement | 3 | 2 | 6 | Bajo |
| Credenciales de usuarios | Phishing / Robo de credenciales | 3 | 4 | 12 | Alto |

**Pregunta:** *¿Qué activo tratarías primero y por qué?*  
Se trataría primero las **Credenciales de usuarios** por presentar un nivel de riesgo Alto (12), ya que el compromiso de acceso permite escalar privilegios y comprometer los demás activos (servidor, NAS, web).

---

## AA2 · Análisis de un incidente — CE a

**Nombre/s:** Álvaro Martín · **Fecha:** 20/10/2026 · **Tiempo:** 25 min

Lee el escenario asignado e identifica los 7 elementos. Recuerda: la vulnerabilidad es interna (se corrige); la amenaza es externa (no se controla).

- **Escenario A:** El servidor web del centro aparece un lunes con la portada modificada por un atacante. El gestor de contenidos (CMS) llevaba dos años sin actualizarse y tenía una vulnerabilidad pública conocida.
- **Escenario B:** Un docente pierde un pendrive, sin cifrar, con las notas y datos personales del alumnado. Cualquiera que lo encuentre puede leer su contenido.

| Elemento | Tu respuesta |
| :--- | :--- |
| **Activo** | Pendrive con notas y datos personales del alumnado (Escenario B) |
| **Amenaza** | Pérdida o extravío físico del dispositivo |
| **Vulnerabilidad** | Ausencia de cifrado en el dispositivo extraíble |
| **Incidente** | Extravío de soporte físico con información confidencial y de carácter personal |
| **Impacto** | Brecha de seguridad de datos personales, incumplimiento normativo (RGPD) y pérdida de privacidad |
| **Riesgo** | Alto debido a la exposición de datos personales sin cifrar |
| **Salvaguarda** | Cifrado obligatorio de soportes extraíbles y políticas de gestión de dispositivos |

---

## AA3 · Clasificar medidas de seguridad — CE b

**Nombre/s:** Álvaro Martín · **Fecha:** 20/10/2026 · **Tiempo:** 25 min

Clasifica cada medida en dos ejes: física / lógica y activa / pasiva. Añade una justificación breve. Algunas admiten debate: anótalo.

| # | Medida | Física / Lógica | Activa / Pasiva | Justificación |
| :---: | :--- | :--- | :--- | :--- |
| 1 | SAI | Física | Pasiva | Equipo físico que mitiga fallos de alimentación sin intervenir activamente en el tráfico. |
| 2 | RAID | Lógica / Física | Pasiva | Tolerancia a fallos de hardware mediante redundancia de datos. |
| 3 | Cortafuegos | Lógica | Activa | Analiza y filtra el tráfico de red en tiempo real bloqueando conexiones no autorizadas. |
| 4 | Antivirus | Lógica | Activa | Monitorea y neutraliza amenazas de software maligno en ejecución. |
| 5 | Cifrado de disco | Lógica | Pasiva | Protege la confidencialidad de los datos almacenados en caso de acceso no autorizado. |
| 6 | Vigilante de seguridad | Física | Activa | Interviene presencialmente para prevenir o responder a intrusiones físicas. |
| 7 | Copia de seguridad | Lógica | Pasiva | Permite la recuperación de la información tras un incidente informático. |
| 8 | Control de acceso al CPD (tarjeta) | Física | Pasiva | Restringe el acceso físico a instalaciones críticas mediante validación mecánica/electrónica. |
| 9 | IDS/IPS | Lógica | Activa | Detecta y/o bloquea patrones de tráfico malicioso en la red en tiempo real. |
| 10 | Política de contraseñas | Lógica | Pasiva | Establece reglas organizativas sobre la fortaleza de claves de acceso. |
| 11 | Actualización de software (parches) | Lógica | Activa | Elimina vulnerabilidades conocidas en el software mediante la aplicación de parches. |
| 12 | Sistema de extinción de incendios | Física | Activa / Pasiva | Mitiga o elimina incendios en instalaciones físicas para proteger el equipamiento. |
| 13 | Formación de usuarios | Física | Pasiva | Reduce la probabilidad de errores humanos e ingeniería social. |
| 14 | Videovigilancia (CCTV) | Física | Pasiva | Disuade y registra eventos de seguridad en las instalaciones. |
| 15 | Plan de recuperación ante desastres | Lógica | Pasiva | Guía de actuación para restaurar las operaciones tras una contingencia grave. |

---

## AA4 · Clasificar vulnerabilidades — CE c

**Objetivo (CE c):** clasificar un conjunto de vulnerabilidades por tipología y origen, y puntuar una con CVSS.  
**Duración:** ~45–50 min · **Agrupamiento:** parejas · **Entregable:** ficha cumplimentada.

### Parte 1 — Clasificación (tabla de doble entrada)

Clasificar cada vulnerabilidad de la lista en tipología (`técnica` / `humana` / `física`) y origen (`diseño` / `implementación` / `configuración` / `formación` / `procedimiento` / `ambiental o acceso físico`), y proponer una salvaguarda.

Lista propuesta (15 ítems):
1. Inyección SQL en el formulario de acceso de una web.
2. XSS reflejado en el buscador del portal.
3. Router con las credenciales por defecto (`admin`/`admin`) sin cambiar.
4. Servidor con OpenSSL sin actualizar (CVE conocida publicada).
5. Puerto de administración (SSH/RDP) accesible desde Internet.
6. Un empleado reutiliza la misma contraseña en varios servicios.
7. Contraseña apuntada en un post-it pegado al monitor.
8. CPD sin sistema de extinción de incendios.
9. Sala de servidores con la puerta abierta, sin control de acceso.
10. Carpeta con datos sensibles con permisos `777`.
11. La organización no tiene política de copias de seguridad.
12. No se dan de baja las cuentas de los empleados que causan baja.
13. Desbordamiento de búfer en un servicio escrito en C.
14. La aplicación transmite credenciales por HTTP (sin TLS).
15. Personal que abre adjuntos de correos sin verificar el remitente.

### Parte 2 — Puntuación CVSS

Elegir una vulnerabilidad técnica (p. ej. la nº 1) y construir su vector en la calculadora oficial CVSS v4.0 (`first.org/cvss/calculator/4.0`). Anotar el vector, la nota y la banda de severidad, y justificar dos métricas Base (p. ej. por qué `AV:N` y `PR:N`). Discusión final: ¿cambiaría la prioridad si esa web fuera interna y sin datos personales? → introducción a las métricas *Environmental*.

### Ficha cumplimentada (alumnado)

**Nombre/s:** Álvaro Martín · **Fecha:** 20/10/2026

#### Parte 1. Completa la tabla para los 15 ítems

| # | Tipología (técnica/humana/física) | Origen | Salvaguarda propuesta |
| :---: | :--- | :--- | :--- |
| 1 | Técnica | Diseño / Implementación | Uso de consultas preparadas (*Prepared Statements*) y validación de entradas |
| 2 | Técnica | Implementación | Sanitización y codificación de salidas de datos HTML/JavaScript |
| 3 | Técnica | Configuración | Cambiar las credenciales predeterminadas por una clave robusta en el primer uso |
| 4 | Técnica | Procedimiento / Mantenimiento | Gestión de parches y actualización inmediata del software crítico |
| 5 | Técnica | Configuración | Restringir acceso a puertos de administración mediante cortafuegos/VPN y bastionado |
| 6 | Humana | Formación / Procedimiento | Implantar gestores de contraseñas y política de claves únicas |
| 7 | Humana / Física | Procedimiento / Acceso físico | Política de mesa limpia y concienciación en seguridad física |
| 8 | Física | Ambiental / Diseño | Instalación de sistema automático de extinción por gas inocuo |
| 9 | Física | Acceso físico / Procedimiento | Control de acceso con cerradura electrónica/tarjeta y registros de entrada |
| 10 | Técnica | Configuración | Aplicar el principio de mínimo privilegio asignando permisos restringidos (ej. `750` / `640`) |
| 11 | Humana / Org. | Procedimiento | Definir y documentar una política oficial de copias de seguridad (regla 3-2-1) |
| 12 | Humana / Org. | Procedimiento | Procedimiento automatizado de *offboarding* y deshabilitación de cuentas en IAM/AD |
| 13 | Técnica | Implementación / Diseño | Uso de lenguajes seguros o verificación estricta de límites en buffers (compiladores con depuración) |
| 14 | Técnica | Configuración / Diseño | Implementar protocolos seguros HTTPS/TLS y cabecera HSTS |
| 15 | Humana | Formación | Plan de concienciación sobre phishing y filtrado antispam en correo |

#### Parte 2. Vulnerabilidad elegida

- **N.º:** 1 (Inyección SQL en el formulario de acceso de una web)
- **Vector CVSS v4.0:** `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N`
- **Nota:** `9.3` · **Banda de severidad:** Crítica
- **Justifica dos métricas Base:** `AV:N` (*Network*) porque la vulnerabilidad es explotable remotamente a través de Internet sin acceso previo; `PR:N` (*Privileges Required*) porque cualquier usuario no autenticado puede enviar cargas maliciosas en el formulario.
- **¿Cambiaría la prioridad en otro contexto? ¿Por qué?** Sí, si la aplicación estuviera aislada en una red interna sin datos personales ni críticos, la métrica *Environmental* ajustaría el impacto a un nivel inferior, reduciendo la severidad efectiva para priorizar parches en servicios expuestos a Internet.

---

## AA5 · Ingeniería social — CE d

**Nombre/s:** Álvaro Martín · **Fecha:** 20/10/2026 · **Tiempo:** 25 min

Para cada caso, identifica la técnica, dos señales de alerta y una contramedida.

- **Caso A:** Correo del "banco" avisando de un acceso sospechoso; pide entrar ya por un enlace para "verificar la cuenta".
- **Caso B:** Llamada del "soporte informático del centro": necesita tu usuario y contraseña para "arreglar tu correo antes de que se bloquee".
- **Caso C:** SMS de una "empresa de paquetería": tienes un envío retenido; paga una pequeña tasa en este enlace.
- **Caso D:** Aparece en el aparcamiento un USB etiquetado "Nóminas 2026".

| Caso | Técnica | Señales de alerta | Contramedida |
| :---: | :--- | :--- | :--- |
| A | Phishing | Urgencia artificial; enlace sospechoso/diferente al dominio oficial. | No hacer clic; verificar directamente en la app/web oficial o por teléfono institucional. |
| B | Vishing (Phishing de voz) | Petición no solicitada de credenciales; coacción con bloqueo inminente. | Ningún soporte legítimo pide claves; colgar y llamar a la extensión oficial TIC. |
| C | Smishing (Phishing vía SMS) | Enlace acortado/extraño; solicitud de cobro en un envío imprevisto. | Ignorar el mensaje y consultar el seguimiento directamente en la web del transportista. |
| D | Baiting (Gancho) | Soporte físico abandonado en lugar público; etiqueta llamativa/provocativa. | No conectar nunca dispositivos desconocidos; entregarlo al departamento de seguridad. |

**Pregunta:** *¿Qué tienen en común todos?*  
Explotan el factor humano manipulando emociones como el miedo, la urgencia, la curiosidad o la confianza para eludir controles técnicos.

---

## AA6 · Biometría: ventajas y límites — CE f

**Nombre/s:** Álvaro Martín · **Fecha:** 20/10/2026 · **Tiempo:** 20 min

> **Conceptos previos:** `FAR` (tasa de falsa aceptación): aceptar a un impostor. `FRR` (tasa de falso rechazo): rechazar al usuario legítimo. Ajustar el umbral para bajar una sube la otra.

| Ventajas | Limitaciones / riesgos |
| :--- | :--- |
| Comodidad (no requiere memorizar claves); dificultad de suplantación directa. | Imposibilidad de cambiar el dato si se compromete; falsos positivos/negativos (FAR/FRR). |
| Mayor rapidez en la autenticación e identificación del usuario. | Posibles problemas de aceptación por privacidad o motivos religiosos/culturales. |

- **Dato biométrico y RGPD:** Porque es una categoría especial de dato personal e irrevocable; su filtrado supone un riesgo de discriminación e identidad permanente para la persona.
- **Toma de postura (2–3 líneas):** La usaría como factor combinado (MFA) junto con algo que se sabe (contraseña) o se tiene (token), ya que ningún sistema biométrico es 100 % infalible ante falsos rechazos o ataques de reproducción.

---

## AA7 · Criptografía en reposo y en tránsito — CE g

**Nombre/s:** Álvaro Martín · **Fecha:** 20/10/2026 · **Tiempo:** 50–60 min  
**Material:** dos usuarios (o dos VM Linux en red interna), `gnupg`, `openssl`, Wireshark o `tshark`, `openssh-client` / `openssh-server`. Ámbito: solo máquinas propias o del aula. Teoría: apuntes §10 y §10.8.

### Parte 1 · GnuPG: almacenamiento y envío

- Genera tu par de claves (`gpg --full-generate-key`, caducidad de 1 año) y anota tu huella: `gpg --list-keys --fingerprint`.
- Simétrico: `gpg --symmetric --cipher-algo AES256 informe.txt` y descífralo. ¿Qué clave usa cada extremo?
- Exporta tu clave pública (`gpg --armor --export tu@correo > pub_tuyo.asc`), intercámbiala con un compañero e impórtala (`gpg --import`). Verifica su huella por voz antes de confiar en ella.
- Asimétrico (envío): cifra para tu compañero (`gpg --encrypt --armor --recipient su@correo informe.txt`), envíaselo y que lo descifre (`gpg --decrypt`).
- Firma: `gpg --detach-sign --armor informe.txt`; el compañero ejecuta `gpg --verify informe.txt.asc informe.txt`. Cambia un solo byte del fichero y repite la verificación.

![Evidencia GnuPG: huella, importación, cifrado, firma válida y fallo tras modificar 1 byte](./capturas/12_aa7_gnupg_pc214.png)

### Parte 2 · TLS: inspeccionar el canal

- Consulta el certificado de una web:
  ```bash
  openssl s_client -connect <dominio>:443 -servername <dominio> </dev/null | openssl x509 -noout -subject -issuer -dates -fingerprint -sha256
  ```

![Inspección del certificado TLS con openssl s_client](./capturas/13_aa7_tls_pc214.png)
- Con Wireshark (o `tshark`), captura mientras abres esa web con `https://`. Filtra `tls.handshake.type == 1` (ClientHello) y `== 2` (ServerHello). Anota: versión de TLS, *cipher suite* elegida, nombre del servidor (SNI) y el certificado.
- Comprueba que los paquetes *Application Data* no muestran el contenido.
- Contraste: captura una página servida por HTTP (p. ej. un Apache sin TLS en una VM del aula) y usa *Follow TCP stream*. ¿Qué se lee ahora?

### Parte 3 · SSH con par de claves

- `ssh-keygen -t ed25519`, `ssh-copy-id usuario@servidor` y accede sin contraseña.
- En el primer acceso anota la huella del servidor y compárala con la real (`ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` en el servidor). Localiza la entrada en `~/.ssh/known_hosts`.
- En el servidor del laboratorio (con otra sesión abierta por seguridad) pon `PasswordAuthentication no` en `sshd_config`, recarga el servicio y comprueba que ya no admite contraseña.

![Generación de par de claves SSH Ed25519 y huella SHA-256](./capturas/14_aa7_ssh_pc214.png)

### Cierre

| Aspecto | En reposo | En tránsito |
| :--- | :--- | :--- |
| **Mecanismo usado en esta actividad** | Cifrado simétrico (GnuPG AES256) | TLS / SSH / GnuPG asimétrico |
| **Amenaza que cubre** | Acceso no autorizado a archivos almacenados o soporte físico robado | Intercepción, modificación e inspección del tráfico en red (*Eavesdropping* / MitM) |
| **Amenaza que no cubre** | Compromiso del equipo mientras está encendido y la clave cargada en memoria | Vulnerabilidades en los extremos (*endpoint*) o ingeniería social previa |

**Cuestiones:**
1. Se cifra con la clave pública del destinatario para que solo él (poseedor de la privada) pueda descifrarlo; se firma con la privada del emisor para garantizar autenticidad e indiscutibilidad mediante la verificación pública con su clave.
2. Riesgo de ataque *Man-in-the-Middle* (MitM), confiando en la clave de un suplantador y enviándole información confidencial cifrada.
3. En HTTP ve las cabeceras, peticiones, cookies y contraseñas en texto claro; en HTTPS ve solo las direcciones IP de origen y destino, puerto y el SNI (nombre del servidor), permaneciendo el contenido cifrado.
4. Usa cifrado asimétrico para la autenticación e intercambio seguro de una clave de sesión, y simétrico para la transferencia de datos por su mayor eficiencia y rendimiento computacional.

> **Entregable:** capturas de cada parte (huellas, handshake, verificación de firma, fallo de verificación tras alterar el fichero) y respuestas a las cuestiones.

---

## AA8 · Diseño de protección perimetral — CE h

**Nombre/s:** Álvaro Martín · **Fecha:** 20/10/2026 · **Tiempo:** 30 min

**Escenario:** Pyme con: servidor web/correo público, servidores internos (ficheros, BD), puestos de empleados, wifi de invitados y personal en teletrabajo.

Dibuja el esquema de red (a mano o en herramienta) colocando y conectando los elementos. Justifica cada capa en la tabla (principio de defensa en profundidad):

```mermaid
flowchart TB
    INET(("Internet")) --- FW["Router / Cortafuegos frontera"]
    FW --- DMZ["DMZ (Servidor Web / Correo público)"]
    FW --- IPS["IDS / IPS"]
    IPS --- SW["Red interna segmentada en VLANs"]
    SW --- V1["VLAN Servidores internos (Ficheros, BD)"]
    SW --- V2["VLAN Puestos de empleados"]
    SW --- V3["VLAN Wi-Fi de invitados (aislada)"]
    TELE["Personal en teletrabajo"] -. "Túnel cifrado VPN" .-> FW
```

| Elemento | Función | Qué protege / de qué |
| :--- | :--- | :--- |
| Router / cortafuegos frontera | Filtrado de paquetes e inspección del tráfico de red externo. | Red interna de accesos externos directos no autorizados. |
| DMZ (web/correo) | Aislamiento de servicios públicos expuestos. | Servidores internos si los servicios públicos resultan comprometidos. |
| Segmentación en VLAN | División lógica de la red interna por departamentos. | Movimiento lateral no autorizado de amenazas dentro de la LAN. |
| IDS/IPS | Análisis de patrones de intrusión y firma de ataques. | Ataques conocidos, malware y escaneos maliciosos. |
| VPN (teletrabajo) | Canal cifrado y autenticado para clientes remotos. | Intercepción de credenciales e información en redes públicas. |
| Red de invitados aislada | Acceso exclusivo a Internet sin acceso a la LAN. | Infección o accesos no deseados desde dispositivos no corporativos. |

**Pregunta:** *¿Por qué el servidor web va en la DMZ y no en la LAN interna?*  
El servidor web va en la DMZ para evitar que un atacante que logre comprometer la aplicación web pueda acceder de forma directa e irrestricta a la red local sensible (LAN) y sus bases de datos.

---

## AA9 · Fases del análisis forense — CE i

**Nombre/s:** Álvaro Martín · **Fecha:** 20/10/2026 · **Tiempo:** 20 min

Numera del 1 al 9 las fases en su orden correcto:
1. Cumplimiento legal y ético
2. Estudio inicial (asegurar la escena)
3. Identificación de evidencias (inventario)
4. Preservación de evidencias
5. Adquisición de datos (copia bit a bit)
6. Análisis de la evidencia
7. Análisis de malware
8. Recuperación de datos
9. Documentación y reporte

**Cadena de custodia:** Es el registro cronológico e ininterrumpido que documenta el hallazgo, custodia, control, transferencia y análisis de las evidencias. Una mala manipulación puede provocar la contaminación de la prueba o falta de veracidad, invalidándola legalmente en un proceso judicial.

**Relaciona cada fin del análisis forense con un ejemplo (`preventivo` / `correctivo` / `probatorio` / `auditor`):**
- **Preventivo:** Identificar vulnerabilidades antes de que ocurra un ataque.
- **Correctivo:** Determinar la causa raíz para aplicar parches tras un incidente.
- **Probatorio:** Obtener evidencias válidas para un proceso judicial.
- **Auditor:** Evaluar el grado de cumplimiento de normativas de seguridad.

**Caso práctico:** Un lunes, el portátil del jefe de administración muestra una nota de rescate y varios documentos cifrados. Está encendido y conectado a la red del centro.
- **(a) ¿Qué haces en los primeros minutos y qué no harías?** Desconectar inmediatamente el cable de red/Wi-Fi. No apagar ni reiniciar el equipo para no perder la memoria RAM volátil.
- **(b) ¿Qué copias tomas y en qué orden de volatilidad?** Extraer la memoria RAM en caliente y luego realizar una copia bit a bit del almacenamiento.
- **(c) ¿Cómo demuestras que la copia es fiel al original?** Mediante el cálculo y comparación de valores hash (SHA-256) antes y después del duplicado.
- **(d) ¿Qué anotarías en la cadena de custodia?** Registro con fecha, hora, identidad del custodio, acción realizada y hash verificado de la imagen creada.

---

# Parte B · Prácticas de laboratorio

## P1 · Directivas de seguridad local en Windows (CE e)

**Objetivo:** aplicar una política de contraseñas y de bloqueo, y habilitar la auditoría de accesos.  
Abrir *Directiva de seguridad local* (`secpol.msc`) → *Directivas de cuenta*.

### 1) Directiva de contraseñas

| Requisito | Directiva | Valor |
| :--- | :--- | :--- |
| Longitud mínima 8 | Longitud mínima de la contraseña | 8 |
| 3 de 5 grupos + no contener nombre de cuenta | La contraseña debe cumplir los requisitos de complejidad | Habilitada |
| Actualizar cada mes | Vigencia máxima de la contraseña | 30 días |

La directiva de complejidad de Windows exige exactamente: caracteres de al menos 3 de 5 grupos (mayúsculas, minúsculas, dígitos, símbolos, otros caracteres Unicode) y que no contenga 3 o más caracteres consecutivos del nombre de cuenta.

![Política de contraseñas y bloqueo en Windows](./capturas/01_p1_politica_contrasenas_windows.png)

### 2) Directiva de bloqueo de cuenta

| Requisito | Directiva | Valor |
| :--- | :--- | :--- |
| Bloquear a los 3 intentos | Umbral de bloqueo de la cuenta | 3 intentos |
| Durante 15 min | Duración del bloqueo de cuenta | 15 min |
| Ventana de conteo | Restablecer contador tras | 15 min |

### 3) Auditoría de accesos

*Directivas locales* → *Directiva de auditoría* → *Auditar sucesos de inicio de sesión* → marcar **Correcto** y **Erróneo**.  
Luego provocar inicios de sesión fallidos y correctos y revisar en *Visor de eventos* (`eventvwr.msc`) → *Registros de Windows* → *Seguridad* los eventos **4624** (inicio correcto) y **4625** (inicio fallido).

> **Evidencias a entregar:** capturas de (a) cada directiva configurada, (b) el mensaje de rechazo al intentar una contraseña que no cumple complejidad/longitud, (c) el mensaje de cuenta bloqueada tras 3 fallos, y (d) los eventos 4624/4625 en el Visor.

![Auditoría de eventos 4624 y 4625 en Windows](./capturas/02_p1_auditoria_eventos_windows.png)

---

## P2 · Política de contraseñas en Linux con PAM (CE e)

**Objetivo:** replicar en Linux (Ubuntu/Debian) la misma política. Se usan tres piezas: `pwquality` (complejidad), `login.defs`/`chage` (caducidad) y `faillock` (bloqueo por intentos).

> **Actualización:** en Ubuntu/Debian actuales se usa `pam_pwquality` (no `pam_cracklib`) y `pam_faillock` (no `pam_tally2`, eliminado).

### 1) Complejidad — `pwquality`

Instalar el paquete necesario:
```bash
sudo apt update && sudo apt install libpam-pwquality
```

Editar `/etc/security/pwquality.conf` (o la línea PAM en `/etc/pam.d/common-password`):
```ini
# /etc/security/pwquality.conf
minlen = 8        # longitud mínima
minclass = 3      # al menos 3 clases (mayús, minús, dígitos, otros)
usercheck = 1     # rechaza contraseñas que contengan el nombre de usuario
maxrepeat = 3     # evita repeticiones tipo 'aaaa'
difok = 3         # nº mínimo de caracteres distintos respecto a la anterior
enforce_for_root  # aplica también a root
```

Línea equivalente en `/etc/pam.d/common-password`:
```text
password requisite pam_pwquality.so retry=3 minlen=8 minclass=3 usercheck=1 enforce_for_root
password [success=1 default=ignore] pam_unix.so obscure use_authtok try_first_pass yescrypt
```

### 2) Caducidad mensual — `login.defs` / `chage`

Para usuarios nuevos, configurar en `/etc/login.defs`:
```text
PASS_MAX_DAYS 30
```

Para usuarios existentes y comprobación:
```bash
sudo chage -M 30 usuario
chage -l usuario
```

### 3) Bloqueo tras 3 intentos, 15 min — `faillock`

Configurar en `/etc/security/faillock.conf`:
```ini
deny = 3
unlock_time = 900 # 15 min = 900 s
```

![Ejemplo de configuración de pwquality.conf y faillock.conf en nano](./capturas/20_p2_pam_pwquality_faillock_nano.png)

Añadir en `/etc/pam.d/common-auth`:
```text
auth required pam_faillock.so preauth silent deny=3 unlock_time=900
auth [default=die] pam_faillock.so authfail deny=3 unlock_time=900
account required pam_faillock.so
```

Gestión y comprobación:
```bash
faillock --user usuario           # ver intentos fallidos
sudo faillock --user usuario --reset # desbloquear manualmente
```

### 4) Comprobar la política

Con el comando `passwd`, intentar contraseñas que no cumplan la directiva y capturar cada mensaje de aviso. Después, provocar 3 inicios fallidos consecutivos y comprobar el bloqueo de la cuenta.

### 5) Monitorización de accesos

Los intentos se registran en `/var/log/auth.log`:
```bash
sudo grep -iE "authentication failure|Failed password|invalid user" /var/log/auth.log
lastb # lista de inicios de sesión fallidos
```

> **Evidencias:** capturas de cada mensaje de rechazo de `passwd`, del bloqueo por `faillock`, y de las líneas de `auth.log`.

---

## P3 · Cifrado de una carpeta con eCryptfs (CE g · optativa)

> **Optativa.** La práctica principal de cifrado en reposo es P9 (LUKS); P3 se mantiene como contraste o refuerzo de trabajo autónomo.

**Objetivo:** cifrar la carpeta de datos del usuario a nivel de sistema de archivos apilado para que, ante robo/pérdida del equipo o arranque con Live CD, los datos sean ilegibles.

| Característica | `eCryptfs` (P3) | `LUKS` (P9) |
| :--- | :--- | :--- |
| **Nivel** | Sistema de archivos (directorio `~/Private` o `$HOME`) | Dispositivo de bloque (partición/disco completo) |
| **Granularidad** | Por usuario / carpeta | Por volumen / partición (incluye *swap* y metadatos) |
| **Desbloqueo** | Automático al iniciar sesión con PAM o manual | Al arrancar (`crypttab`) o manual (`cryptsetup open`) |

### 1) Instalación y configuración de `~/Private`

```bash
sudo apt update && sudo apt install ecryptfs-utils
# Crear carpeta cifrada privada (~/Private cifrada sobre ~/.Private)
ecryptfs-setup-private
```

Cerrar sesión y volver a entrar (o montar/desmontar manualmente):
```bash
ecryptfs-mount-private
ecryptfs-umount-private
```

### 2) Verificación de cifrado en reposo

```bash
# 1. Con la carpeta montada, crear un archivo de prueba legible
echo "Documento confidencial" > ~/Private/secreto.txt
cat ~/Private/secreto.txt

# 2. Comprobar que en ~/.Private los datos y nombres están cifrados
ls -la ~/.Private

# 3. Desmontar y comprobar que ~/Private deja de mostrar el contenido en claro
ecryptfs-umount-private
ls -la ~/Private
```

### 3) Migrar el directorio personal completo (opcional)

Para cifrar todo el `$HOME` de un usuario existente (debe ejecutarse desde otro usuario con `sudo` mientras el usuario destino tiene la sesión cerrada):
```bash
sudo ecryptfs-migrate-home -u usuario
```

![Ejemplo de configuración y flujo de eCryptfs en nano](./capturas/17_p3_ecryptfs_conf_nano.png)

---

## P4 · Recuperación de credenciales: por qué la longitud importa (CE g)

**Trabajo autónomo guiado.** Solo en VM propias del laboratorio. El objetivo es evidenciar la debilidad de contraseñas cortas/simples y la fortaleza del cifrado, el *salting* y la longitud.

### A) Windows 7 — Ophcrack (LiveCD, tablas rainbow)

- En una VM de Windows 7, poner contraseñas cortas y simples a los usuarios. Apagar.
- Arrancar desde el LiveCD de Ophcrack (`ophcrack.sourceforge.net`) en modo gráfico automático. Ophcrack lee los hashes NTLM de `C:\Windows\System32\Config\SAM` y los ataca mediante **tablas rainbow** (hashes precalculados que intercambian almacenamiento por tiempo de cálculo, posibles porque NTLM no utiliza *salt*).
- Repetir cambiando una contraseña recuperada por otra larga (≥ 14 caracteres), con espacios y caracteres especiales, comprobando que las tablas rainbow estándar no logran revertirla.

### B) Linux — John the Ripper sobre `/etc/shadow`

En Linux, `/etc/shadow` (solo legible por `root`) almacena los hashes con **salt** aleatorio por usuario, lo que inutiliza las tablas rainbow y obliga a probar candidatas una a una:

| Prefijo | Algoritmo | Fortaleza relativa |
| :---: | :--- | :--- |
| `$1$` | MD5 (obsoleto) | Muy débil (rápido de crackear) |
| `$5$` | SHA-256 | Media |
| `$6$` | SHA-512 | Alta |
| `$y$` | `yescrypt` (Debian/Ubuntu actuales) | Muy alta (resistente a GPU/ASIC por uso de memoria) |

```bash
# Combinar passwd y shadow
sudo unshadow /etc/passwd /etc/shadow > crackme.txt

# Ataques de menor a mayor coste
john --single crackme.txt                                   # reglas simples + nombre de usuario
john --wordlist=/usr/share/wordlists/rockyou.txt crackme.txt # diccionario
john --incremental crackme.txt                             # fuerza bruta
john --show crackme.txt                                    # ver resultados
```

### Conclusiones sobre longitud y complejidad

| Tipo de contraseña | Ejemplo | Resultado frente a Ophcrack / John |
| :--- | :--- | :--- |
| Corta solo minúsculas (6 car.) | `carlos` | Cae en segundos por diccionario o fuerza bruta. |
| Corta con número final (8 car.) | `Madrid24` | Cae rápidamente con diccionario + reglas (`--rules`). |
| Larga con mezcla y símbolos (≥ 14 car.) | `C4fe_Largo!2026#` | Inviable por fuerza bruta y ausente en diccionarios; cada carácter añadido multiplica exponencialmente el espacio de búsqueda. |

![Ejemplo de prefijos de /etc/shadow y comandos de John the Ripper en nano](./capturas/18_p4_shadow_hashes_nano.png)

---

## P5 · Integridad y anti-rootkit: SFC, DISM y rkhunter — CE a

**Modalidad:** se inicia en clase (1 h); los logs y el informe se completan como trabajo autónomo.

### 1. ¿Qué es y cómo funciona un ROOTKIT?

Un rootkit es un conjunto de herramientas de software malicioso diseñado para obtener y mantener acceso privilegiado (*root*/administrador) a un sistema ocultando su propia presencia y la de otros componentes. Su rasgo definitorio es el sigilo: manipula lo que el SO y las herramientas de administración "ven".

- **Rootkit de espacio de usuario (*userland*):** sustituye o "parchea" binarios y bibliotecas del sistema (`ls`, `ps`, `netstat`). Es el más sencillo de detectar.
- **Rootkit de kernel (nivel núcleo):** se carga como módulo/driver y modifica estructuras internas del kernel. La detección "desde dentro" es poco fiable.
- **Bootkit / rootkit de firmware:** se aloja antes del SO (MBR/VBR, UEFI). Persiste tras reinstalar el SO.

### 2. Software libre para combatir rootkits

| Herramienta | Plataforma | Autor / proyecto oficial | Licencia |
| :--- | :--- | :--- | :--- |
| rkhunter (Rootkit Hunter) | Linux/UNIX | `rkhunter.sourceforge.net` | GPL |
| chkrootkit | Linux/UNIX | `chkrootkit.org` | BSD |
| Lynis | Linux/UNIX | `cisofy.com/lynis` | GPL |
| ClamAV | Multi | `clamav.net` | GPL |
| GMER (gratuito) | Windows | `gmer.net` | freeware |

### 3. Comando SFC de Windows

`SFC` (*System File Checker*) examina la integridad de todos los archivos de sistema protegidos de Windows y reemplaza las versiones dañadas por las correctas guardadas en `WinSxS`.

```cmd
sfc [/scannow] [/verifyonly] [/scanfile=<archivo>] [/verifyfile=<archivo>]
```

### 4. Práctica SFC (entregable: log)

```cmd
net stop TrustedInstaller
del "%WinDir%\Logs\CBS\CBS.log"
sfc /scannow
findstr /c:"[SR]" "%WinDir%\Logs\CBS\CBS.log" > "%USERPROFILE%\Desktop\sfc_detalles.txt"
```

Interpretación de los posibles resultados en `sfc_detalles.txt` (líneas `[SR]`):
- *«No se encontraron infracciones de integridad»*: todos los archivos protegidos coinciden con el almacén `WinSxS`.
- *«Encontró archivos dañados y los reparó correctamente»*: SFC sustituyó los ficheros alterados usando copias sanas de `WinSxS`.
- *«Encontró archivos dañados y no consiguió reparar algunos de ellos»*: el almacén `WinSxS` también está dañado; es necesario ejecutar primero `DISM /RestoreHealth` y volver a lanzar `sfc /scannow`.

### 5. Comando DISM de Windows

`DISM` (*Deployment Image Servicing and Management*) repara el almacén de componentes (`WinSxS`) del que depende SFC. Debe ejecutarse **antes** que `sfc /scannow` cuando el almacén local presenta corrupción:

```cmd
DISM /Online /Cleanup-Image /CheckHealth
DISM /Online /Cleanup-Image /ScanHealth
DISM /Online /Cleanup-Image /RestoreHealth
sfc /scannow
```

![Secuencia de comandos DISM y SFC en Windows](./capturas/19_p5_sfc_dism_cmd_nano.png)

### 6. ¿Qué es `rkhunter`? Sintaxis y parámetros (Arch Linux)

`rkhunter` es un script de shell que detecta rootkits, puertas traseras y vulnerabilidades analizando hashes y archivos críticos.

```bash
sudo pacman -S rkhunter
sudo rkhunter --propupd
```

### 7. Práctica `rkhunter` en Ubuntu (entregable: informe)

```bash
sudo apt update && sudo apt install rkhunter
sudo rkhunter --update
sudo rkhunter --propupd
sudo rkhunter --check --sk --report-warnings-only --logfile "$HOME/informe_rkhunter.log"
```

#### Evidencias en Debian 13

Actualización de la base de datos de propiedades (`rkhunter --propupd`) e inicio de comprobación (`rkhunter -c`):

![rkhunter --propupd y rkhunter -c](./capturas/08_p5_rkhunter_propupd.png)

Resumen de comprobaciones del sistema (`138` ficheros verificados, `495` rootkits comprobados, `0` posibles rootkits):

![Resumen de comprobaciones de rkhunter](./capturas/09_p5_rkhunter_summary.png)

Salida de advertencias (`rkhunter --check --rwo`):

![Advertencias de rkhunter con --rwo](./capturas/10_p5_rkhunter_warnings.png)

Simulación de alteración en `/bin/whoami` y detección del cambio de hash, tamaño y fecha de modificación con `rkhunter --check --enable properties --rwo`:

![Detección de alteración en /usr/bin/whoami con rkhunter](./capturas/11_p5_rkhunter_deteccion_whoami.png)

### 8. Entrega final

Subir a la plataforma: `sfc_detalles.txt` e `informe_rkhunter.log`.

---

## P6 · Proteger el gestor de arranque GRUB (CE h)

**Objetivo:** impedir la edición de entradas y el acceso a la consola de GRUB sin contraseña para evitar la escalada a `root` mediante acceso físico.

### ¿Por qué es necesario?

Por defecto, cualquier persona frente al equipo puede reiniciar, pulsar `e` en el menú de GRUB y añadir `init=/bin/bash` (o `rw init=/bin/sh`) a la línea `linux` del kernel. Esto arranca el sistema directamente con una shell de `root` sin pedir contraseña, permitiendo cambiar la clave de cualquier usuario o leer archivos del sistema.

### 1. Generar el hash PBKDF2 de la contraseña

Ejecuta en terminal e introduce la contraseña deseada para el superusuario de GRUB:

```bash
grub-mkpasswd-pbkdf2
```

Salida esperada (copia la cadena completa desde `grub.pbkdf2.sha512...`):

```text
Enter password:
Reenter password:
PBKDF2 hash of your password is grub.pbkdf2.sha512.10000.<salt>.<hash>
```

### 2. Definir el superusuario en `/etc/grub.d/40_custom`

Añade al final de `/etc/grub.d/40_custom`:

```text
set superusers="admin"
password_pbkdf2 admin grub.pbkdf2.sha512.10000.<hash_generado>
```

![Ejemplo de configuración de /etc/grub.d/40_custom en nano](./capturas/16_p6_grub_40_custom_nano.png)

### 3. Permitir arranque normal sin pedir contraseña (`--unrestricted`)

Para que el sistema arranque con normalidad sin pedir clave a los usuarios, pero siga exigiendo autenticación al pulsar `e` (editar) o `c` (consola), añade `--unrestricted` en la definición `CLASS` o en las líneas `menuentry` de `/etc/grub.d/10_linux`:

```bash
# Ejemplo en /etc/grub.d/10_linux (o sustituyendo en menuentry)
CLASS="--class gnu-linux --class gnu --class os --unrestricted"
```

![Ejemplo de configuración de /etc/grub.d/10_linux con --unrestricted en nano](./capturas/21_p6_grub_10_linux_nano.png)

### 4. Regenerar la configuración y verificar

```bash
sudo update-grub
grep -E "superusers|password_pbkdf2|--unrestricted" /boot/grub/grub.cfg | head -n 5
```

### 5. Comprobación en el arranque

- **Arranque normal:** el equipo inicia el sistema operativo automáticamente tras el tiempo de espera sin pedir contraseña de GRUB.
- **Intento de edición (`e`) o consola (`c`):** GRUB bloquea la acción y muestra:
  ```text
  Enter username: admin
  Password:
  ```
  Sin credenciales válidas, no es posible modificar parámetros del kernel ni usar `init=/bin/bash`.

### 6. Demostración de bypass con Live CD/USB (límite de la defensa)

Si el equipo permite arrancar desde un Live USB/CD y el disco **no está cifrado**, un atacante con acceso físico puede eludir GRUB fácilmente:

```bash
# Desde un Live USB: montar la partición raíz del sistema
sudo mount /dev/sda2 /mnt
# Acceder con chroot o editar directamente /mnt/etc/grub.d/40_custom y /mnt/etc/shadow
sudo chroot /mnt passwd root
```

**Conclusión:** proteger GRUB frena modificaciones casuales desde el menú de arranque, pero **no sustituye al cifrado de disco**. La defensa completa frente a acceso físico combina: contraseña en **BIOS/UEFI** (deshabilitar arranque por USB) + **Secure Boot** + **cifrado de disco completo con LUKS (P9)**.

---

## P7 · SAI: tipos, dimensionado y monitorización — CE a/b

### 1) Elegir el tipo

| Tipo | Funcionamiento | Tiempo de transferencia | Uso típico |
| :--- | :--- | :--- | :--- |
| Offline / standby | Alimenta de la red; conmuta a batería al fallar | Mayor (unos ms) | Equipos no críticos, ofimática |
| Línea interactiva | Regula tensión con AVR sin pasar a batería | Bajo | Servidores pequeños, pymes |
| Online / doble conversión | Siempre alimenta desde inversor/batería | Nulo | CPD, equipos críticos |

### 2) Método de dimensionado

1. Sumar el consumo real en vatios (W).
2. Aplicar un margen de crecimiento (~25 %).
3. Convertir a potencia aparente: `VA = W / FP` (con `FP ≈ 0,9`).

### 3) Ejercicio: armario de comunicaciones del aula

| Equipo | Consumo real (W) |
| :--- | :---: |
| Servidor de ficheros | 300 |
| NAS de copias | 60 |
| Switch | 40 |
| Router/cortafuegos | 30 |

- **a) Carga total:** `300 + 60 + 40 + 30 = 460 W`.
- **b) Con margen del 25 %:** `460 × 1,25 = 575 W`.
- **c) Potencia aparente (FP = 0,9):** `575 W / 0,9 ≈ 638,89 VA`.
- **d) Modelo comercial y tipo de SAI:** Se selecciona un SAI comercial de `750 VA` / `1000 VA`. Tipo: **Línea interactiva** o **Doble conversión (Online)** para garantizar mínimo o nulo tiempo de transferencia a los servidores.
- **e) Autonomía estimada:** Aproximadamente 10–15 minutos a media carga, suficiente para realizar un apagado controlado.

### 4) Monitorización y apagado controlado

Un SAI sin monitorización solo aguanta unos minutos hasta agotar la batería y provoca igualmente un apagado brusco. Para evitarlo se conecta el SAI al servidor por **USB** o **RS-232** y se configura el apagado automático:

#### Opción A · Software del fabricante (SAI Riello iDialog + PowerShield en el aula)
1. Conectar el cable USB del SAI Riello iDialog al equipo y comprobar que el sistema lo detecta.
2. Abrir **PowerShield** (cliente de monitorización) y verificar los parámetros en tiempo real:
   - **Estado de entrada:** `Normal` (alimentado por red) o `En batería` (corte eléctrico).
   - **Carga conectada (`Load %`):** porcentaje de capacidad usada respecto al máximo del SAI.
   - **Nivel de batería (`Battery %`)** y **autonomía restante estimada** (minutos).
   - **Tensión de entrada / salida:** ~`230 V` / `50 Hz`.
3. Configurar la **regla de apagado controlado**: ordenar el cierre limpio del sistema operativo cuando la batería baje de un umbral seguro (por ejemplo, `20 %` o `5 minutos` restantes, o tras `2 minutos` de corte eléctrico sostenido), evitando la corrupción de datos en disco.

#### Opción B · Monitorización en Linux con NUT (*Network UPS Tools*)
```bash
sudo apt update && sudo apt install nut
```
Configuración básica en `/etc/nut/ups.conf` (para un SAI USB estándar o Riello):
```ini
[sai_aula]
    driver = riello_usb   # o usbhid-ups según modelo
    port = auto
    desc = "SAI Armario Comunicaciones"
```

![Ejemplo de configuración de /etc/nut/ups.conf en nano](./capturas/15_p7_nut_ups_conf_nano.png)
En `/etc/nut/nut.conf`:
```ini
MODE=standalone
```
Reiniciar el servicio y consultar el estado del SAI por consola:
```bash
sudo systemctl restart nut-server nut-monitor
upsc sai_aula@localhost
```

![Ejemplo de configuración de nut.conf y upsmon.conf en nano](./capturas/22_p7_nut_upsmon_nano.png)
Variables clave devueltas por `upsc`:
- `ups.status: OL` (*On Line*, red eléctrica normal) o `OB` (*On Battery*, funcionando con batería; `LB` = *Low Battery*, dispara el apagado automático).
- `battery.charge`: porcentaje actual de carga de la batería.
- `ups.load`: porcentaje de carga conectada.
- `battery.runtime`: autonomía restante estimada en segundos.

---

## P8 · Copias de seguridad incrementales con tar — CE a/b

### 1) Preparar el laboratorio

```bash
mkdir -p ~/lab/{datos,copias,restore} && cd ~/lab
for i in 1 2 3; do echo v1 > datos/doc$i.txt; done
```

### 2) Nivel 0: copia completa

```bash
tar --listed-incremental=copias/datos.snar -czf copias/full.tar.gz datos
sleep 2
```

### 3) Primera incremental

```bash
echo v2 >> datos/doc1.txt
echo nuevo > datos/doc4.txt
tar --listed-incremental=copias/datos.snar -czf copias/inc1.tar.gz datos
sleep 2
```

### 4) Segunda incremental (con un borrado)

```bash
rm datos/doc2.txt
echo v2 >> datos/doc3.txt
tar --listed-incremental=copias/datos.snar -czf copias/inc2.tar.gz datos
```

### 5) Restaurar la cadena y verificar

```bash
for f in full inc1 inc2; do tar --listed-incremental=/dev/null -xzf copias/$f.tar.gz -C restore; done
diff -r datos restore/datos && echo "Sin diferencias"
```

> **Nota técnica:** el fichero `datos.snar` guarda las marcas de tiempo e inodos de cada nivel para calcular qué ha cambiado en la siguiente incremental (debe conservarse junto a las copias). Al restaurar, se pasa `--listed-incremental=/dev/null` para que `tar` aplique también los borrados registrados en `inc2.tar.gz` (como la eliminación de `doc2.txt`) y deje `restore/datos` idéntico al estado final de `datos`.

### 6) Integridad con hashes

```bash
cd copias
sha256sum *.tar.gz > SHA256SUMS
sha256sum -c SHA256SUMS
```

![Verificación de copias incrementales con tar y hashes SHA-256](./capturas/03_p8_copias_tar_sha256.png)

---

## P9 · Cifrado de volúmenes con LUKS (CE g)

### 0. Fundamentos y arquitectura de la pila

| Pieza | Dónde vive | Qué hace |
| :--- | :--- | :--- |
| `dm-crypt` | Kernel (*device mapper*) | Cifra y descifra sectores al vuelo. No guarda nada en disco. |
| `LUKS` | Formato en disco | Cabecera estándar que guarda los parámetros y la clave maestra (*master key*). |
| `cryptsetup` | Espacio de usuario | Lee la cabecera LUKS, obtiene la clave maestra y configura `dm-crypt`. |

La pila completa de almacenamiento cifrado queda estructurada en capas:

```text
/dev/sdb (disco físico)
 └─ /dev/sdb1 (partición GPT)
     └─ LUKS2 + dm-crypt ──► /dev/mapper/datos_cifrados (dispositivo descifrado)
         └─ LVM: PV ─► VG (vg_seguro) ─► LV (lv_proyectos, 1 GiB)
             └─ ext4 ──► /srv/proyectos (punto de montaje)
```

---

### 1. Crear el contenedor, la pila LVM y leer la cabecera

1. **Particionar el disco (`/dev/sdb`) con tabla GPT:**
   ```bash
   sudo parted -s /dev/sdb mklabel gpt mkpart datos 1MiB 100%
   ```
2. **Formatear la partición como contenedor LUKS2** (pedirá confirmación en mayúsculas `YES` y la *Passphrase A* para el `slot 0`):
   ```bash
   sudo cryptsetup luksFormat --type luks2 /dev/sdb1
   ```
3. **Inspeccionar la cabecera LUKS2** (UUID, cifrado `aes-xts-plain64`, función de derivación `argon2id` y *keyslots* activos):
   ```bash
   sudo cryptsetup luksDump /dev/sdb1
   ```
4. **Abrir el contenedor cifrado** (crea el mapeo `/dev/mapper/datos_cifrados`):
   ```bash
   sudo cryptsetup open /dev/sdb1 datos_cifrados
   ```
5. **Crear la pila LVM sobre el dispositivo descifrado, formatear en `ext4` y montar:**
   ```bash
   sudo pvcreate /dev/mapper/datos_cifrados
   sudo vgcreate vg_seguro /dev/mapper/datos_cifrados
   sudo lvcreate -L 1G -n lv_proyectos vg_seguro
   sudo mkfs.ext4 /dev/vg_seguro/lv_proyectos
   sudo mkdir -p /srv/proyectos
   sudo mount /dev/vg_seguro/lv_proyectos /srv/proyectos
   ```

![Creación y montaje del volumen cifrado con LUKS y LVM](./capturas/04_p9_luks_volumen_montaje.png)

---

### 2. Verificación de la pila, escritura y cierre seguro

1. **Comprobar la jerarquía completa y el estado del cifrado:**
   ```bash
   lsblk -f /dev/sdb
   sudo cryptsetup status datos_cifrados
   ```
2. **Probar lectura/escritura en el volumen montado:**
   ```bash
   echo "Datos confidenciales del proyecto" | sudo tee /srv/proyectos/secreto.txt
   cat /srv/proyectos/secreto.txt
   ```
3. **Comprobar que en el disco físico los datos no son legibles sin abrir LUKS:**
   ```bash
   sudo blkid /dev/sdb1                  # Tipo: crypto_LUKS
   sudo hexdump -C -n 64 /dev/sdb1       # Solo cabecera LUKS; el resto es ruido cifrado
   ```
4. **Desmontar y cerrar el contenedor en orden inverso** (primero sistema de archivos, luego LVM, por último `dm-crypt`):
   ```bash
   sudo umount /srv/proyectos
   sudo vgchange -an vg_seguro
   sudo cryptsetup close datos_cifrados
   ```
   Tras ejecutar `cryptsetup close`, `/dev/mapper/datos_cifrados` y `/dev/vg_seguro/lv_proyectos` desaparecen y los datos quedan inaccesibles hasta volver a abrir el volumen.

---

### 3. Gestión de credenciales (*keyslots*) y recuperación de cabecera

LUKS2 permite múltiples credenciales independientes (*keyslots* `0`–`31`), todas capaces de descifrar la misma clave maestra (*master key*):

1. **Añadir una segunda contraseña (*Passphrase B*, slot 1):**
   ```bash
   sudo cryptsetup luksAddKey /dev/sdb1
   ```
2. **Crear y añadir un *keyfile* aleatorio de 512 bits (64 bytes, slot 2):**
   ```bash
   sudo install -d -m 700 /etc/cryptsetup-keys.d
   sudo dd if=/dev/urandom of=/etc/cryptsetup-keys.d/datos_cifrados.key bs=64 count=1
   sudo chmod 400 /etc/cryptsetup-keys.d/datos_cifrados.key
   sudo cryptsetup luksAddKey /dev/sdb1 /etc/cryptsetup-keys.d/datos_cifrados.key
   ```
3. **Verificar los *keyslots* activos:**
   ```bash
   sudo cryptsetup luksDump /dev/sdb1 | grep -A2 "Keyslots:"
   ```
4. **Revocar una credencial** (por ejemplo, eliminar el slot `1` si una contraseña se compromete o un usuario deja la organización):
   ```bash
   sudo cryptsetup luksKillSlot /dev/sdb1 1
   ```
5. **Copia de seguridad y restauración de la cabecera LUKS:**
   ```bash
   # Guardar copia de seguridad fuera del volumen cifrado
   sudo cryptsetup luksHeaderBackup /dev/sdb1 --header-backup-file /root/sdb1-cabecera.img
   sudo chmod 600 /root/sdb1-cabecera.img

   # En caso de corrupción de la cabecera, restaurarla desde la copia:
   sudo cryptsetup luksHeaderRestore /dev/sdb1 --header-backup-file /root/sdb1-cabecera.img
   ```

![Gestión de claves y copia de seguridad de cabecera LUKS](./capturas/05_p9_luks_claves_cabecera.png)

---

### 4. Arranque y desbloqueo (*Passphrase* vs. *Keyfile*)

Obtener el UUID de la partición cifrada con `sudo blkid -s UUID -o value /dev/sdb1`:

- **Opción A — Arranque interactivo con *passphrase*:**  
  En `/etc/crypttab` se coloca `none` como tercer campo para que el sistema solicite la contraseña por consola durante el arranque:
  ```text
  datos_cifrados UUID=<uuid_de_sdb1> none luks,nofail
  ```
- **Opción B — Desbloqueo automático con *keyfile*:**  
  En `/etc/crypttab` se indica la ruta al fichero clave:
  ```text
  datos_cifrados UUID=<uuid_de_sdb1> /etc/cryptsetup-keys.d/datos_cifrados.key luks,nofail
  ```

En `/etc/fstab` se configura el montaje automático del volumen lógico (la opción `nofail` evita que el sistema entre en *emergency mode* si el disco no está presente):
```text
/dev/mapper/vg_seguro-lv_proyectos /srv/proyectos ext4 defaults,nofail 0 2
```

Aplicar y comprobar antes y después de reiniciar:
```bash
sudo systemctl daemon-reload
sudo mount -a
# Tras reiniciar (sudo reboot):
lsblk -f /dev/sdb
df -h /srv/proyectos
```

![Configuración de /etc/crypttab y /etc/fstab](./capturas/06_p9_crypttab_fstab.png)

![Verificación de arranque y desbloqueo automático LUKS](./capturas/07_p9_arranque_desbloqueo.png)

---

### 5. Cuestiones (C1–C10)

1. **C1. Diferencia entre `dm-crypt`, `LUKS` y `cryptsetup`:**  
   `dm-crypt` es el subsistema del kernel Linux (*device mapper*) que cifra y descifra sectores en tiempo real; `LUKS` es el formato estándar de cabecera en disco que almacena la clave maestra cifrada y los parámetros; `cryptsetup` es la herramienta de espacio de usuario que lee la cabecera LUKS, valida la credencial y configura `dm-crypt`.
2. **C2. ¿Por qué se coloca LVM encima de LUKS (`LUKS → LVM`) y no al revés?**  
   Porque al cifrar el volumen físico completo con LUKS antes de crear el PV/VG/LV, todos los volúmenes lógicos (datos, *swap*, etc.) quedan protegidos bajo un único contenedor, basta con una sola contraseña/keyfile al arrancar y no se filtran metadatos de LVM (nombres de grupos o volúmenes) en claro.
3. **C3. ¿Por qué conviene sobrescribir el disco con datos aleatorios antes de `luksFormat`?**  
   Para evitar que queden restos de datos antiguos sin cifrar y para que un atacante no pueda distinguir qué sectores contienen datos cifrados reales y cuáles están vacíos (análisis de espacio libre).
4. **C4. ¿Qué función cumplen los *keyslots* en LUKS2?**  
   Permiten almacenar hasta 32 credenciales independientes (contraseñas o *keyfiles*) que descifran la **misma clave maestra** (*master key*). Así se pueden añadir, cambiar o revocar accesos de distintos administradores sin tener que volver a cifrar todo el disco.
5. **C5. ¿Por qué LUKS2 usa `argon2id` por defecto como PBKDF?**  
   Porque `argon2id` es una función de derivación de claves resistente a ataques de fuerza bruta con GPU y ASIC, al exigir gran cantidad de memoria RAM además de tiempo de CPU para probar cada contraseña.
6. **C6 (clave). ¿Qué ocurre si se corrompe o borra la cabecera LUKS y no existe `luksHeaderBackup`? ¿Basta con recordar la contraseña?**  
   **No.** Si la cabecera LUKS se destruye y no hay copia de seguridad, **todos los datos del volumen se pierden de forma irreversible**, aunque se conozca perfectamente la contraseña. La contraseña por sí sola no descifra los sectores: únicamente sirve para desbloquear la clave maestra almacenada dentro de la cabecera.
7. **C7. ¿Qué riesgo implica guardar el *keyfile* en `/etc/cryptsetup-keys.d/` si la partición raíz `/` no está cifrada?**  
   Si un atacante roba el equipo o arranca desde un Live USB, podrá leer el *keyfile* directamente desde `/` sin cifrar y utilizarlo para abrir `/dev/sdb1`, anulando por completo la protección del volumen de datos. El desbloqueo automático con *keyfile* solo es seguro si `/` también está cifrada (o si el *keyfile* reside en un token/USB externo que se retira).
8. **C8. ¿Para qué sirve la opción `nofail` en `/etc/crypttab` y `/etc/fstab`?**  
   Indica a `systemd` que el sistema debe continuar arrancando aunque ese disco cifrado falle, esté desconectado o tarde en responder, evitando que el servidor quede bloqueado en *emergency mode* sin acceso por red/SSH.
9. **C9 (clave). Un administrador que conocía la *Passphrase B* (slot 1) deja la empresa. ¿Hay que recifrar todo el volumen? ¿Qué se debe hacer?**  
   No es necesario recifrar los datos: basta con revocar su credencial eliminando el slot correspondiente mediante `sudo cryptsetup luksKillSlot /dev/sdb1 1` (o `luksRemoveKey`). *Matiz importante:* si esa persona tuvo privilegios de `root` y pudo copiar el *keyfile*, una copia de la cabecera o extraer la clave maestra de memoria, entonces sí sería necesario rotar la clave maestra (`cryptsetup reencrypt`) o migrar los datos a un volumen nuevo.
10. **C10 (clave). ¿Frente a qué amenazas protege LUKS y frente a cuáles no cuando el sistema está encendido?**  
    LUKS es **cifrado en reposo**: protege frente al robo físico del disco, la entrega de discos averiados a garantía o el arranque mediante Live USB cuando el volumen está cerrado. **No protege** mientras el volumen está abierto y montado frente a un atacante que comprometa el sistema operativo o a un usuario con permisos de lectura sobre `/srv/proyectos`, ni protege la información cuando viaja por la red (para eso se requiere control de acceso lógico y cifrado en tránsito como TLS o SSH).

### Rúbrica de evaluación P9

| Criterio | Peso |
| :--- | :---: |
| Volumen creado, pila correcta y verificada (partes 1 y 2) | 25 % |
| Gestión de credenciales y recuperación de cabecera (parte 3) | 25 % |
| Arranque con passphrase y con keyfile funcionando (parte 4) | 20 % |
| Cuestiones, con especial peso de C6, C9 y C10 | 30 % |

---

# Parte C · Anexo docente

## C.1 Secuenciación por sesiones (16 h)

| Ses. | h | Bloque | Contenido | Actividad / práctica | CE |
| :---: | :---: | :--- | :--- | :--- | :--- |
| 1 | 1 | 0. Presentación | ¿Por qué/qué proteger?, proceso de protección; RA/CE | Diagnóstico inicial | — |
| 2–3 | 2 | 1. Conceptos y CIDAN | Confidencialidad, integridad, disponibilidad, autenticación, no repudio; activo, amenaza, vulnerabilidad, riesgo | AA1, AA2, AA4 | a, c |
| 4 | 1 | 2. Física / lógica | Barreras físicas y lógicas; medidas preventivas/reactivas | AA3 | b |
| 5 | 1 | 3. Seguridad pasiva I: SAI | Tipos, dimensionado W→VA, autonomía, monitorización | P7 | a, b |
| 6 | 1 | 4. Seguridad pasiva II: copias | Completa, incremental y diferencial; regla 3-2-1; `tar` y `.snar` | P8 | a, b |
| 7 | 1 | 5. Ingeniería social | Phishing, spear phishing, smishing, vishing, baiting | AA5 | d |
| 8–9 | 2 | 6. Control de acceso | Políticas de contraseñas; PAM; biometría | P1, P2, AA6 | e, f |
| 10 | 1 | 7. Integridad y anti-rootkit | Rootkits; SFC y DISM (Windows); `rkhunter` (Linux) | P5 | a |
| 11 | 1 | 8. Criptografía aplicada | Cifrado simétrico/asimétrico; hash; GnuPG, TLS, SSH | AA7 | g |
| 12–13 | 2 | 9. Cifrado de volúmenes | `dm-crypt`, LUKS, keyslots, cabecera, `crypttab` | P9 | g |
| 14 | 1 | 10. Perímetro y arranque | Cortafuegos, DMZ, VLAN, VPN; protección de GRUB | AA8, P6 | h |
| 15 | 1 | 11. Análisis forense | Fases del análisis forense; cadena de custodia | AA9 | i |
| 16 | 1 | 12. Evaluación | Prueba práctica / teórica global del RA1 | Examen UT1 | todos |
