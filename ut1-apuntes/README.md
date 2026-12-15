# UT1 · Fundamentos de la Seguridad Informática — Apuntes

**Módulo:** Seguridad y Alta Disponibilidad (SAD) · **Ciclo:** 2.º ASIR · **RA1**

Material de estudio del alumnado. Desarrolla los contenidos del RA1 con explicaciones, ejemplos y esquemas. Cada tema termina con un recuadro de **Autoevaluación**: si sabes responderlo, lo has entendido.

---

## Índice

1. [Introducción: por qué y qué proteger](#1-introducción-por-qué-y-qué-proteger)
2. [Definición de seguridad informática](#2-definición-de-seguridad-informática)
3. [Objetivos: el modelo CIDAN](#3-objetivos-el-modelo-cidan)
4. [Conceptos clave: activos, amenazas, vulnerabilidades y riesgo](#4-conceptos-clave-activos-amenazas-vulnerabilidades-y-riesgo)
5. [Seguridad física y seguridad lógica](#5-seguridad-física-y-seguridad-lógica)
6. [Seguridad activa y seguridad pasiva](#6-seguridad-activa-y-seguridad-pasiva)
7. [Buenas prácticas](#7-buenas-prácticas)
8. [Control de acceso lógico](#8-control-de-acceso-lógico)
9. [Ingeniería social](#9-ingeniería-social)
10. [Criptografía aplicada](#10-criptografía-aplicada)
11. [Vulnerabilidades: clasificación y gestión](#11-vulnerabilidades-clasificación-y-gestión)
12. [Integridad del sistema: rootkits y verificación](#12-integridad-del-sistema-rootkits-y-verificación)
13. [Protección perimetral](#13-protección-perimetral)
14. [Análisis forense](#14-análisis-forense)
- [Glosario](#glosario)

---

## 1. Introducción: por qué y qué proteger

Trabajamos cada día con sistemas informáticos que almacenan, procesan y transmiten información, y buena parte de nuestra vida —y la de cualquier empresa— depende de que esa información esté disponible y no caiga en malas manos. Esa dependencia tiene una cara incómoda: nuestros equipos son, al mismo tiempo, muy potentes y muy frágiles. Un portátil guarda años de trabajo que un descuido, un robo o un programa malicioso pueden borrar o copiar en segundos.

Conviene fijar desde el principio una idea que recorre toda la unidad: la información tiene **tres momentos en su ciclo de vida**, y cada uno se protege de forma distinta:

- **Almacenamiento:** la información está guardada en un disco, un servidor, una copia de seguridad. Aquí el riesgo típico es el robo del soporte o el acceso no autorizado; la defensa principal es el cifrado en reposo y el control de acceso.
- **Procesamiento:** la información se usa dentro de un programa en memoria. Aquí el riesgo es el malware o un usuario con más permisos de los que debería; la defensa es el control de acceso lógico y el software limpio.
- **Transmisión:** la información viaja por la red hacia otro equipo o usuario. Aquí el riesgo es que alguien la intercepte o la altere por el camino; la defensa es el cifrado en tránsito (TLS, SSH, VPN).

Un ejemplo cotidiano reúne los tres: cuando consultas el correo, los mensajes están guardados cifrados en el servidor (almacenamiento), se descifran y muestran en tu cliente (procesamiento) y viajan por un canal cifrado entre el servidor y tu equipo (transmisión). Si descuidas cualquiera de los tres, la cadena se rompe por ahí.

### ¿Qué protegemos exactamente?

Cuando decimos "proteger el sistema informático" no hablamos solo del ordenador. Protegemos un conjunto de elementos, y conviene tenerlos todos en el radar:

- **Equipos (hardware):** Que no se sustraigan el equipo ni sus piezas —sobre todo los discos y los soportes de copia, que es donde están los datos—. En los portátiles, que por definición salen de la empresa, no podemos impedir que viajen, pero sí exigir cifrado de disco y contraseñas al día, de modo que un portátil perdido sea un problema de dinero y no de fuga de datos. También se evita que se conecten equipos no autorizados y se aplica mantenimiento preventivo para que un fallo no nos pille sin margen.
- **Aplicaciones (software):** Regla de oro: instalar solo lo estrictamente necesario. Cada programa añade código que puede tener fallos, así que cada aplicación de más es una puerta de más. Cuando llega un equipo nuevo, el personal de sistemas lo maqueta: instala y configura las aplicaciones de la organización con su configuración concreta, lo que ahorra trabajo, asegura que el software está licenciado y homogeneíza el parque (es mucho más fácil administrar cincuenta equipos iguales que cincuenta distintos).
- **Datos:** El activo más valioso, y la razón última de casi todo lo demás. Si los datos desaparecen, la organización se paraliza; si acaban en la competencia o se filtran, el daño puede ser irreparable (y, con datos personales, con sanción del RGPD). Por eso el almacenamiento de datos debe ser redundante (que el fallo de un disco no los pierda) y cifrado (que un soporte robado sea ilegible).
- **Comunicaciones:** Los datos no viven aislados: salen hacia quien los necesita. Esa transferencia también se protege con canales cifrados. Y hay que controlar quién se conecta a la red: con el teletrabajo y la nube las redes están más abiertas al exterior y, por tanto, más expuestas.
- **Personas y reputación:** El usuario es, a la vez, el activo a proteger y —como veremos en el tema 9— el eslabón más débil. Y la imagen de la organización es un activo real: un ataque que deja su web alterada hace un daño que va más allá de lo técnico.

### El proceso de protección

Proteger no es comprar un antivirus y olvidarse. Es un proceso con tres pasos que se repiten en el tiempo:

```text
     ¿Qué tengo?               ¿Qué me amenaza?           ¿Qué hago?
  1. IDENTIFICAR    ───►    2. CONOCER PELIGROS   ───►  3. IMPLEMENTAR MEDIDAS
  (activos: equipos,        (accidentales o             (conocer, prevenir,
   apps, datos, red)         provocados)                 impedir o controlar)
```

Primero identificamos los elementos del sistema (mediante entrevistas con los responsables y observación directa). Después conocemos los peligros que nos afectan, distinguiendo los accidentales (un corte de luz, un error humano) de los provocados (un ataque dirigido). Y por último implementamos las medidas para conocer, prevenir, impedir o controlar los riesgos.

> **Recuerda:** La seguridad completa no existe. El objetivo realista no es ser invulnerable, sino desplegar la máxima seguridad que permiten el presupuesto y la formación disponibles, asumiendo que siempre queda un **riesgo residual**. Lo resumió con ironía el experto Eugene Spafford: *el único sistema totalmente seguro sería uno apagado, desconectado y encerrado bajo llave… y aun así no apostaría la vida en ello*.

La pregunta que ordena todo el esfuerzo es la de la motivación: ¿a quién le interesa mi información? A un atacante le costaría poco entrar en un portátil doméstico, pero el esfuerzo no le compensa. Una empresa, en cambio, es un objetivo atractivo. Por eso existen las auditorías de seguridad y los *tiger teams*: empresas externas especializadas a las que se contrata para que ataquen nuestros sistemas de forma controlada y nos digan por dónde entrarían, porque si nosotros hemos cometido un error de concepto es muy difícil que lo encontremos solos.

> **Autoevaluación:** (1) Pon un ejemplo propio de un dato tuyo en los tres momentos del ciclo de vida. (2) ¿Por qué "instalar solo lo necesario" es una medida de seguridad y no solo de orden? (3) ¿Qué significa "riesgo residual" y por qué siempre existe?

---

## 2. Definición de seguridad informática

La Real Academia define *seguro* como lo que está "libre y exento de todo daño, peligro o riesgo". Llevada a la informática, esa definición es inalcanzable: ningún sistema conectado y en uso está libre de todo riesgo. Por eso, en la práctica, relajamos el adjetivo y hablamos de **fiabilidad**, que sí es medible: la probabilidad de que un sistema se comporte tal y como se espera de él.

El matiz no es un juego de palabras. "Seguro" suena a absoluto (lo es o no lo es); "fiable" es una cuestión de grado que podemos aumentar o disminuir con nuestras decisiones. Un servidor con copias de seguridad, redundancia de disco y actualizaciones al día es más fiable que otro sin ellas, aunque ninguno de los dos sea "seguro" en sentido estricto.

Dos definiciones de referencia, en nuestras palabras, completan la idea:
- La seguridad informática es el conjunto de medidas y controles que aseguran la confidencialidad, integridad y disponibilidad de los activos de un sistema de información —hardware, software, firmware y la propia información que almacenan, procesan y comunican—.
- Es también una serie de mecanismos que minimizan la vulnerabilidad de los bienes y recursos de una organización (así lo plantea la norma ISO 7498).

> **Idea:** No perseguimos un sistema "seguro" en abstracto, sino un sistema fiable: uno cuyo comportamiento podemos predecir y cuyos riesgos hemos reducido a un nivel que la organización acepta. Decidir cuál es ese nivel aceptable es, en el fondo, una decisión de negocio, no solo técnica.

> **Autoevaluación:** (1) Explica con tus palabras la diferencia entre "seguro" y "fiable". (2) ¿Por qué decimos que el nivel de seguridad aceptable es una decisión de negocio?

---

## 3. Objetivos: el modelo CIDAN

Todo lo que hacemos en seguridad persigue cinco objetivos. Sus iniciales forman el mnemotécnico **CIDAN**. Son la columna vertebral de la unidad: cada medida que estudies después (cifrado, RAID, firma digital, cortafuegos…) sirve a uno o varios de estos cinco objetivos.

```text
                          SISTEMA FIABLE
                                │
    ┌───────────────┬───────────┼───────────┬───────────────┐
    │               │           │           │               │
 Confidencial.  Integridad  Disponibil. Autenticación   No repudio
  (quién LEE)   (quién      (está cuando (quién ES)     (no puede
                MODIFICA)    se necesita)                NEGARLO)
```

### 3.1. Confidencialidad — ¿quién puede leer?

La información solo debe ser accesible por las entidades autorizadas. Es el objetivo más intuitivo: que lo privado siga siendo privado. Se consigue, sobre todo, con cifrado, que transforma la información en algo ilegible para quien no tiene la clave.

- **En el sistema operativo:** EFS o BitLocker en Windows, GnuPG o LUKS en Linux.
- **En las comunicaciones:** cifrado simétrico y asimétrico, que estudiaremos en el tema 10.

*Ejemplo:* si cifras con LUKS el disco de un portátil y te lo roban, el ladrón tiene el hardware pero no los datos: sin la contraseña, el contenido del disco es ruido.

### 3.2. Integridad — ¿quién puede modificar?

La información solo debe poder ser modificada por las entidades autorizadas, y debemos poder detectar si se ha alterado. No basta con que nadie la lea; también importa que nadie la cambie sin permiso ni por error.

- **En el sistema:** comprobación de integridad y herramientas anti-rootkit. En Windows, `sfc`; en Linux, `cksum` o `rkhunter` (tema 12).
- **En las comunicaciones:** funciones resumen (*hash*) y firma digital, que permiten comprobar que un mensaje llegó tal cual se envió.

> **Nota terminológica importante:** en el lenguaje del currículo oficial se habla de "coherencia" de la información. Es exactamente lo mismo que la integridad. Que no te despiste el cambio de palabra.

### 3.3. Disponibilidad — ¿está cuando hace falta?

Los recursos deben estar disponibles para las entidades autorizadas cuando los necesiten. De poco sirve que los datos estén a salvo si el día que los necesito el servidor está caído. La disponibilidad se apoya en la redundancia: tener repetido lo importante para que el fallo de una pieza no detenga el servicio.

- **RAID:** varios discos trabajando juntos de modo que si uno falla, el sistema sigue (tema 6).
- **Imágenes de disco y copias de seguridad** que permiten restaurar el servicio tras un desastre.
- **SAI** y una segunda conexión a Internet, para seguir funcionando ante un corte de luz o de red.

### 3.4. Autenticación — ¿quién eres realmente?

Permite verificar que un usuario es quien dice ser. Antes de dar acceso a alguien, hay que comprobar su identidad. Esa comprobación se basa en demostrar uno o varios factores:

1. **Algo que sabes:** una contraseña, un PIN.
2. **Algo que tienes:** una tarjeta, un token, el móvil con una app de códigos.
3. **Algo que eres:** la huella, el iris (biometría fisiológica).
4. **Algo que haces:** la firma manuscrita, el patrón de escritura (biometría conductual).

Combinar factores de categorías distintas da lugar a la **autenticación multifactor (MFA)**, mucho más robusta: aunque te roben la contraseña (algo que sabes), no podrán entrar sin el móvil (algo que tienes).

### 3.5. No repudio — no poder negar lo hecho

Impide que las partes nieguen haber participado en una comunicación. Tiene dos caras:
- **No repudio en origen:** el emisor no puede negar que envió el mensaje (la prueba la genera el propio emisor, con su firma).
- **No repudio en destino:** el receptor no puede negar que lo recibió (la prueba la genera el receptor, como un acuse de recibo firmado).

La diferencia con la autenticación es sutil pero clave: la autenticación prueba quién es el autor de un documento; el no repudio prueba que ese autor lo envió y que el destinatario lo recibió. Se consigue con firma digital y sellos de tiempo. Es lo que da validez legal a una factura electrónica o a un contrato firmado digitalmente.

> **Comprueba:** El objetivo que prima cambia según el entorno. En un sistema militar manda la confidencialidad (que el enemigo no lea). En un servidor de archivos compartido manda la disponibilidad (que el equipo pueda trabajar). En la banca manda la integridad: es menos grave que un usuario lea el saldo de otro que el hecho de que pueda modificarlo.

> **Autoevaluación:** (1) Clasifica estos factores de autenticación: contraseña, huella, DNI electrónico, código SMS. (2) ¿Por qué un cajero automático (tarjeta + PIN) es autenticación multifactor? (3) Un correo con firma digital, ¿qué objetivos CIDAN cumple a la vez?

---

## 4. Conceptos clave: activos, amenazas, vulnerabilidades y riesgo

Este es el vocabulario con el que se habla de seguridad en cualquier empresa o informe. Se confunden con facilidad, así que vamos a fijarlos con precisión y con un ejemplo que los enlaza a todos.

- **Activo o recurso:** Todo lo que hay que proteger: hardware, software, comunicaciones, información, locales, usuarios y reputación.
- **Amenaza:** Una posible causa de un incidente no deseado. Puede venir de un ataque (virus, robo), de un suceso físico (una inundación) o de una negligencia (un mal uso de contraseñas). *Rasgo clave:* la amenaza es **externa** al activo y **no la controlamos**; solo podemos estimar su probabilidad.
- **Vulnerabilidad:** Una debilidad del activo que una amenaza puede aprovechar. *Rasgo clave:* es **interna** y **sí la controlamos**; nuestra tarea es detectarla y eliminarla. Puede ser técnica (un fallo de diseño, de programación o de configuración) o humana (falta de formación, ausencia de procedimientos). Se estudia a fondo en el tema 11.
- **Incidente:** La materialización de una amenaza: el suceso no deseado ya ha ocurrido y causa daño. Puede ser de origen interno (un empleado) o externo (un proveedor, un atacante), y deliberado o involuntario.
- **Impacto:** La medición del daño que causa el incidente: pérdida de reputación, sanciones, pérdida económica, horas de servicio caído…
- **Riesgo:** La posibilidad de que se produzca un incidente. No es lo mismo que la amenaza: el riesgo combina lo probable que es la amenaza con lo grave que sería su impacto.
- **Salvaguarda (defensa o medida de seguridad):** Cualquier medio para eliminar o reducir un riesgo, actuando sobre la vulnerabilidad, sobre la probabilidad de la amenaza o sobre el impacto.

La forma más clara de no confundirlos es ver cómo encadenan:

```text
  AMENAZA ───aprovecha───► VULNERABILIDAD ───produce───► INCIDENTE ───causa───► IMPACTO
 (externa)                   (interna)
     └────────────── el RIESGO mide la probabilidad de que esto pase ──────────────┘
                 la SALVAGUARDA rompe la cadena en algún punto
```

> **Regla práctica para el examen:** Si algo no se puede controlar y viene de fuera, es una **amenaza**. Si es una debilidad nuestra que podemos corregir, es una **vulnerabilidad**. Una tormenta es una amenaza; tener el CPD en un sótano inundable es la vulnerabilidad.

### La matriz de riesgo

Para priorizar qué tratar primero, se cuantifica el riesgo con una fórmula sencilla:  
`Riesgo = Probabilidad de la amenaza × Magnitud del daño (impacto)`

Usando una escala de 1 a 4 en cada eje (1 insignificante, 2 baja, 3 media, 4 alta), el resultado va de 1 a 16 y se clasifica en tres niveles:

| Riesgo (P × I) | Nivel |
| :---: | :---: |
| 1–6 | Bajo |
| 8–9 | Medio |
| 12–16 | Alto |

Lo útil de la matriz es que obliga a priorizar por riesgo y no por intuición. A veces lo que más nos preocupa (un ataque sofisticado, poco probable) tiene menos riesgo que algo aburrido pero constante (contraseñas débiles, muy probable y de impacto alto).

> **Ejemplo integrador:** Un instituto tiene un único servidor de archivos.
> - **Activo:** el servidor y los datos del centro.
> - **Amenaza:** fallo de hardware del disco (probabilidad baja, digamos una vez cada 5 años → 2).
> - **Vulnerabilidad:** alta, porque no hay servidor alternativo ni discos redundantes.
> - **Incidente:** el disco muere y el servidor deja de dar servicio.
> - **Impacto:** 24 h sin acceso a los archivos de todo el centro → alto (4).
> - **Riesgo:** `2 × 4 = 8` → medio-alto.
> - **Salvaguarda:** montar RAID (redundancia de disco) y programar copias en otro edificio. Con ello la vulnerabilidad baja y el riesgo se reduce drásticamente.

> **Autoevaluación:** (1) Clasifica como amenaza o vulnerabilidad: "un empleado reutiliza contraseñas", "un ciberdelincuente lanza phishing", "el servidor no tiene copias", "hay una ola de calor". (2) Calcula el riesgo de un activo con probabilidad 3 e impacto 3 y di su nivel. (3) ¿Sobre cuál de los tres factores (amenaza, vulnerabilidad, impacto) actúa un cifrado de disco?

---

## 5. Seguridad física y seguridad lógica

Toda medida de seguridad cae en uno de dos grandes grupos según qué protege: el entorno material (**física**) o el acceso a los datos (**lógica**). No compiten, se complementan: de nada sirve la contraseña más fuerte si cualquiera puede llevarse el disco entero.

### 5.1. Seguridad física

Es la aplicación de barreras y procedimientos físicos para proteger el hardware y las instalaciones, en especial el **CPD** (Centro de Proceso de Datos), la sala donde viven los servidores. Las amenazas físicas y sus medidas:

- **Desastres naturales (terremotos, inundaciones):** Condicionan la ubicación del CPD: no se pone en un sótano ni en planta baja en zona inundable. Las inundaciones son una de las mayores causas de destrucción de datos.
- **Robos:** Se controla el acceso a la sala con vigilantes, tarjetas, identificación por usuario y contraseña, alarmas.
- **Fallos de suministro:** Baterías o un SAI para los cortes breves, un grupo electrógeno para los largos, y una segunda línea a Internet como respaldo.
- **Problemas eléctricos (picos de tensión, ruido electromagnético, daños en el cableado):** Se usan sistemas de alimentación estabilizada y se protege el cableado.
- **Temperatura y humedad:** El CPD se climatiza: un servidor que se sobrecalienta se apaga o se degrada.
- **Incendios:** Sistemas de detección y extinción adecuados a una sala con electrónica (no se apaga un servidor en llamas con agua a chorro), y vigilancia de la temperatura.
- **Interferencias electromagnéticas** (por ejemplo, señales de radar intensas): pueden alterar el procesamiento electrónico de la información cuando la señal que alcanza el equipo es de unos 5 V/m o mayor.

### 5.2. Seguridad lógica

Es la "aplicación de barreras y procedimientos que resguarden el acceso a los datos y solo permitan acceder a ellos a las personas autorizadas". Rige un viejo principio: **«todo lo que no está expresamente permitido, está prohibido»** (lista blanca, no lista negra).

Un matiz que a veces sorprende: por muy importante que sea la seguridad física, la mayoría de los daños no se producen contra el soporte, sino contra la información que contiene. De ahí que el activo más importante sea la información y que necesitemos técnicas específicas para ella:

- Restringir el acceso a programas y archivos mediante permisos y ACL.
- Asegurar que los operadores trabajan sin poder modificar lo que no les corresponde (confidencialidad e integridad).
- Garantizar que la información transmitida solo llega a su destinatario (confidencialidad) y llega íntegra (integridad).
- Disponer de vías alternativas de transmisión (redundancia).
- Contraseñas y 2FA, cortafuegos, IDS/IPS, antivirus y copias de seguridad.

| Aspecto | Seguridad FÍSICA | Seguridad LÓGICA |
| :--- | :--- | :--- |
| **Protege** | Hardware, instalaciones, personas | Datos, aplicaciones, accesos |
| **Ejemplos** | Vigilante, SAI, climatización, cerradura del CPD | Contraseñas, cifrado, firewall, permisos, antivirus |
| **Pregunta clave** | ¿Pueden tocar/llevarse el equipo? | ¿Pueden leer/modificar los datos? |

> **Autoevaluación:** Clasifica como física o lógica: un detector de incendios, un cortafuegos, una cámara en el CPD, el cifrado de un pendrive, una tarjeta de acceso a la sala, los permisos de una carpeta compartida.

---

## 6. Seguridad activa y seguridad pasiva

Este segundo eje clasifica las medidas según **cuándo actúan** respecto al incidente. Combinado con el eje físico/lógico del tema anterior, permite situar cualquier medida (una misma medida tiene las dos clasificaciones a la vez).

### 6.1. Seguridad activa

Son las medidas para anular o reducir el riesgo **antes o durante** el incidente. Tienen un enfoque dinámico: vigilan y reaccionan. Se subdividen en:
- **Preventivas (actúan antes):** control de acceso lógico, autenticación, política de contraseñas, aplicación de parches. Buscan que el incidente no llegue a ocurrir.
- **Reactivas (actúan durante):** IDS/IPS, análisis de registros, cortafuegos, antivirus. Detectan el ataque en marcha y responden.

### 6.2. Seguridad pasiva

Son las medidas para reducir el impacto **una vez que el incidente ya ha ocurrido** (corrección). Tienen un enfoque estático: no evitan el golpe, pero amortiguan sus consecuencias. Ejemplos: cifrado de datos (si roban el disco, el daño es menor), copias de seguridad (si se pierden los datos, se restauran), sistemas de redundancia como el SAI y el RAID, los planes de recuperación y la formación de los usuarios.

> **Analogía:** En un coche, el ABS y el control de estabilidad son seguridad activa (ayudan a evitar el accidente); el cinturón y el airbag son seguridad pasiva (reducen el daño cuando el accidente ya ocurre). En informática, el antivirus es activo; la copia de seguridad es pasiva.

### El SAI (Sistema de Alimentación Ininterrumpida)

El SAI es la salvaguarda pasiva clásica frente a los fallos del suministro eléctrico (cortes, picos, caídas de tensión): da un margen de batería para apagar ordenadamente o para aguantar hasta que arranque el grupo electrógeno. Protege la disponibilidad. Hay tres tipos, de menor a mayor protección y coste:

| Tipo | Cómo funciona | Tiempo de transferencia | Uso típico |
| :--- | :--- | :---: | :--- |
| **Offline / standby** | Alimenta de la red; conmuta a batería al fallar | Mayor (unos ms) | Equipos no críticos, ofimática |
| **Línea interactiva** | Regula pequeñas variaciones con un AVR sin gastar batería | Bajo | Servidores pequeños, pymes |
| **Online / doble conversión** | Alimenta siempre desde el inversor; la red solo carga la batería | Nulo | CPD, equipos críticos |

Para dimensionar un SAI: se suma el consumo real de los equipos a proteger en vatios (W), se añade un margen de crecimiento (~20–30 %) y se convierte a potencia aparente en voltamperios (VA) con `VA = W / FP`, donde `FP` es el factor de potencia (en SAI modernos, cercano a 1). La autonomía (los minutos que aguanta sin red) depende de la capacidad de la batería frente a la carga: cuanta más carga, menos autonomía.

### Las copias de seguridad

La otra gran salvaguarda pasiva. Según qué copian:
- **Completa:** copia todos los datos cada vez. Es la más simple de restaurar (todo está en un sitio) pero la más lenta y la que más ocupa.
- **Incremental:** copia solo lo que ha cambiado desde la última copia, sea del tipo que sea. Es rápida y pequeña, pero para restaurar se necesita la última completa y todas las incrementales posteriores, en orden.
- **Diferencial:** copia lo cambiado desde la última completa. Ocupa más que la incremental pero menos que la completa, y para restaurar bastan la completa y la última diferencial.

> **Ejemplo:** Completa el domingo; de lunes a sábado, incrementales. Si el disco muere el jueves, restauras la del domingo + las de lunes, martes y miércoles. Con diferenciales, restaurarías la del domingo + solo la del miércoles (que ya contiene lo acumulado), más rápido pero ocupando más cada día.

Buena práctica universal, la **regla 3-2-1**: **3** copias de los datos, en **2** soportes distintos, con **1** de ellas fuera de las instalaciones (y cifrada), para que un incendio o un robo no se lleve a la vez los datos y sus copias.

> **Autoevaluación:** (1) Clasifica en activa (preventiva/reactiva) o pasiva: parchear, hacer copias, el IDS, el RAID, la política de contraseñas. (2) Un equipo consume 300 W y quieres `FP ≈ 1`: ¿qué VA mínimos pide, con un 25 % de margen? (3) ¿Por qué una copia incremental es más rápida de hacer pero más lenta de restaurar que una diferencial?

---

## 7. Buenas prácticas

Una lista de "higiene" que toda organización debería mantener. No son medidas espectaculares, pero son las que de verdad evitan la mayoría de los sustos:

- **Inventariar los activos a proteger** (equipos, aplicaciones, datos, comunicaciones) y revisar la política de copias: no se puede proteger lo que no se sabe que se tiene.
- **Redactar y revisar periódicamente los planes ante catástrofes**, contemplando todos los casos: ataque, desastre natural, arranque parcial de servicios.
- **No instalar nada innecesario** y revisar la configuración por si se están concediendo más permisos de los imprescindibles (*principio de mínimo privilegio*).
- **Estar al día de los avisos de seguridad** suscribiéndose a listas y boletines de los proveedores.
- **Activar la actualización automática del software**, salvo en sistemas delicados donde cada actualización se prueba antes.
- **Formar a los usuarios** para que vean la seguridad como una ayuda y no como un estorbo (si la perciben como estorbo, la saltarán).
- **Revisar los registros (logs)** del sistema con regularidad; hay herramientas que recogen los logs y aplican patrones conocidos.
- **Considerar una auditoría externa:** unos ojos de fuera ven lo que los de dentro ya no.
- **Revisar la lista de equipos conectados** (por si hay alguno no autorizado) y la de **usuarios activos** (por si queda la cuenta de alguien que ya no está: una puerta abierta y olvidada).
- **Configurar avisos** por SMS o correo para enterarnos los primeros de cualquier problema.

> **Autoevaluación:** ¿Cuál de estas prácticas atacaría el riesgo de "un exempleado conserva acceso tras marcharse"? ¿Y el de "nos ataca un fallo recién descubierto en un software que usamos"?

---

## 8. Control de acceso lógico

### 8.1. Concepto y niveles

El control de acceso lógico es el conjunto de políticas, mecanismos y tecnologías que limitan quién accede a la información, qué puede hacer con ella y cómo accede. Es la principal línea de defensa de la mayoría de los sistemas. No es una única barrera, sino que se aplica en varios niveles, del más externo al más interno:

1. **Usuario:** permisos individuales; autenticación por contraseña, MFA o biometría.
2. **Arranque (BIOS/UEFI y gestor de arranque):** contraseña de firmware, arranque seguro (Secure Boot), deshabilitación de periféricos como el USB. Evita el malware de bajo nivel y el acceso antes de que cargue el sistema operativo. (Lo verás en la práctica de GRUB.)
3. **Sistema operativo:** permisos sobre archivos y carpetas; autenticación del SO.
4. **Aplicación:** roles y perfiles dentro de cada programa; reglas de negocio.
5. **Red y comunicaciones:** cortafuegos, ACL, segmentación, VLAN.
6. **Administración:** privilegios de los administradores y registros de auditoría.

La idea de fondo es la **defensa en profundidad**: quien supere un nivel aún tiene otros por delante.

### 8.2. Contraseñas

Siguen siendo el mecanismo de autenticación más extendido y, por eso mismo, un punto crítico. Los dos ataques clásicos contra contraseñas:
- **Fuerza bruta:** probar todas las combinaciones posibles. Cuanto más corta la contraseña y más pequeño el juego de caracteres, antes cae. Cada carácter añadido multiplica el tiempo necesario.
- **Diccionario:** probar palabras reales y sus variantes habituales (p. ej. `Madrid2024`). Funciona porque mucha gente elige palabras fáciles de recordar.

La defensa se apoya en tres palancas: limitar el número de intentos, exigir una longitud mínima y ampliar el conjunto de símbolos. Una contraseña se considera robusta si:
- Tiene longitud suficiente (cada carácter aumenta exponencialmente la protección; mínimo 8–14, y hoy mejor bastante más).
- Combina mayúsculas, minúsculas, dígitos y símbolos.
- No contiene secuencias, palabras del diccionario ni el nombre de usuario.
- Es distinta en cada servicio, no se reutiliza ni se comparte, y se cambia con cierta periodicidad.

En una organización no se deja esto a la voluntad del usuario: se fuerza por política desde la administración:
- **Windows:** *Directivas de seguridad local* → *Directivas de cuenta* define longitud, complejidad, vigencia y bloqueo por intentos. La auditoría de accesos se activa en *Directivas de auditoría* y se consulta en el *Visor de eventos* (evento `4624` = inicio correcto, `4625` = inicio fallido).
- **Linux:** el módulo PAM se encarga de la autenticación. Para la complejidad se usa `pam_pwquality` (configurado en `/etc/security/pwquality.conf`); para el bloqueo por intentos, `pam_faillock`; para la caducidad, `chage` y `/etc/login.defs`. Los accesos quedan registrados en `/var/log/auth.log`.

> **Recuerda:** La mejor contraseña no basta por sí sola: añade más barreras. La autenticación multifactor (MFA/2FA) combina algo que sabes con algo que tienes o eres, de modo que robar la contraseña ya no alcanza para entrar. Es, probablemente, la medida que más seguridad aporta por el esfuerzo que cuesta.

### 8.3. Sistemas biométricos

Usan características físicas o de comportamiento únicas de la persona para verificar o identificar su identidad. Se consideran más robustos que contraseñas o tarjetas porque esas características son difíciles de replicar, imitar o robar. Dos familias:
- **Biometría fisiológica (lo que eres):** huella dactilar, rostro, iris, voz.
- **Biometría conductual (cómo haces algo):** firma, patrón de escritura.

Ahora bien, ninguna tecnología es perfecta, y el alumnado de ASIR debe conocer sus limitaciones, no solo sus ventajas:
- Todo sistema biométrico tiene una **tasa de falsa aceptación (`FAR`)** —aceptar a un impostor— y una **tasa de falso rechazo (`FRR`)** —rechazar al usuario legítimo—. Se regulan con un umbral, pero bajar una sube la otra: no se pueden eliminar las dos a la vez.
- **El dato biométrico no es revocable:** si te roban una contraseña, la cambias; tu huella no puedes cambiarla. Una filtración biométrica es para siempre.
- Son vulnerables a suplantación (*spoofing*): fotos, moldes de silicona, voz sintética.
- Por el **RGPD**, el dato biométrico usado para identificar de forma única a una persona es una categoría especial (art. 9): su tratamiento está, en principio, prohibido salvo excepciones (como el consentimiento explícito) y exige protección reforzada.

> **Conclusión:** La biometría es excelente como un factor más dentro de la MFA, pero es arriesgado usarla como único mecanismo, por su carácter no revocable y por las tasas FAR/FRR.

### 8.4. Listas de Control de Acceso (ACL)

Una ACL define quién puede acceder a un recurso y qué acciones puede realizar sobre él. Es, literalmente, una lista de reglas que asignan permisos a sujetos sobre recursos. Sus elementos:
- **Sujeto:** quién o qué intenta acceder (un usuario, un grupo, un dispositivo, un proceso, una dirección IP).
- **Recurso:** el objeto protegido (un archivo, un directorio, una base de datos, un servicio, una red).
- **Acciones/permisos:** lo permitido o denegado (lectura, escritura, ejecución, borrado…).

Las ACL son la herramienta común para implementar políticas de seguridad detalladas en sistemas operativos (permisos de ficheros), redes (reglas en routers y firewalls) y bases de datos.

> **Autoevaluación:** (1) ¿Por qué una contraseña de 12 caracteres con símbolos resiste mucho mejor la fuerza bruta que una de 6? (2) Explica FAR y FRR y por qué no se pueden minimizar ambas. (3) Escribe una regla ACL en lenguaje natural: "el grupo profesores puede leer y escribir en la carpeta Actas, los alumnos solo leer".

---

## 9. Ingeniería social

La ingeniería social es la técnica que manipula a las personas —el eslabón más débil del sistema— para que entreguen información o acceso que de otro modo estarían protegidos. Es importante entender que no ataca la tecnología, sino la confianza: por muy bueno que sea el cortafuegos, no sirve de nada si un empleado le dicta su contraseña por teléfono a alguien que se hace pasar por soporte técnico.

El patrón del ataque casi siempre es el mismo: el atacante recopila información previa sobre la víctima, se infiltra para generar confianza, explota una debilidad (la prisa, el miedo, la cortesía) y ejecuta el engaño, desapareciendo después con habilidad —muchas víctimas tardan en darse cuenta de que las han estafado—.

Técnicas más habituales:
- **Pretexting:** inventar un escenario o una historia creíble (normalmente por teléfono) para que la víctima revele datos que en otra situación no daría.
- **Phishing:** el más común. Correo que suplanta a una entidad de confianza (un banco, una red social, la Administración) con un enlace a una web falsa o un adjunto infectado.
- **Spear phishing / whaling:** phishing dirigido a una persona concreta o a un alto cargo (*whaling* = "caza de ballenas", los peces gordos), con mensajes muy personalizados.
- **Vishing:** el mismo fraude por llamada de voz (*voice phishing*).
- **Smishing:** variante por SMS o mensajería (*SMS phishing*): el típico "tu paquete está retenido, paga aquí".
- **Baiting:** dejar un cebo, como un USB con una etiqueta atractiva ("Nóminas 2026"), para que la víctima lo conecte e infecte su equipo.
- **Quid pro quo:** ofrecer un beneficio (un premio, software gratis) a cambio de información.
- **Shoulder surfing:** espiar "por encima del hombro" mientras alguien teclea su PIN o contraseña.
- **Dumpster diving:** rebuscar en la basura (papeles, post-its, discos viejos) información útil para atacar.
- **Fraudes en redes sociales** (cupones, concursos falsos) y **sextorsión** (chantaje con supuesto contenido comprometido).

Como el modus operandi es siempre parecido, la defensa también lo es:
1. Verifica la identidad del remitente por un canal oficial independiente (llama tú al banco, no al número que te dan).
2. Pregúntate qué quieren de ti y desconfía de la urgencia: la prisa es la herramienta favorita del atacante.
3. Revisa la redacción: los errores ortográficos son típicos de los mensajes fraudulentos.
4. Comprueba los enlaces pasando el cursor por encima para ver la URL real antes de pulsar.
5. Analiza los adjuntos antes de descargarlos.
6. Ante la mínima sospecha, no sigas las indicaciones ni facilites ningún dato.

> **Recuerda:** Ninguna entidad legítima te pedirá nunca tu contraseña completa ni te meterá prisa para que actúes sin pensar. Si pasa, es fraude. Y tu banco ya tiene tus datos: no necesita que se los "confirmes".

> **Autoevaluación:** Identifica la técnica: (a) te llaman diciendo ser de Microsoft para "arreglar un virus"; (b) encuentras un pendrive en el parking; (c) recibes un SMS de una paquetería con un enlace de pago; (d) alguien mira tu pantalla mientras metes el PIN. ¿Qué paso de defensa frena a todos?

---

## 10. Criptografía aplicada

La criptografía es la base técnica de tres objetivos CIDAN: confidencialidad, integridad y no repudio. Conviene tener siempre presente que se aplica en dos escenarios distintos y complementarios: la información **en reposo** (guardada) y la información **en tránsito** (viajando por la red).

### 10.1. Cifrado simétrico

Emisor y receptor usan la **misma clave** para cifrar y para descifrar. Es rápido y eficiente, por lo que es ideal para grandes volúmenes de datos (el algoritmo de referencia es **AES**).

```text
Texto claro ──[cifrar con CLAVE K]──► Texto cifrado ──[descifrar con CLAVE K]──► Texto claro
```

Su gran problema es el **intercambio de la clave**: ¿cómo le hago llegar la clave K al otro extremo de forma segura? Si la mando por el mismo canal inseguro, quien espíe la captura. Este es, históricamente, el talón de Aquiles del cifrado simétrico.

### 10.2. Cifrado asimétrico

Resuelve ese problema. Cada usuario tiene un par de claves matemáticamente relacionadas: una **pública**, que reparte libremente, y una **privada**, que guarda en secreto. Lo que se cifra con una solo se descifra con la otra (algoritmos **RSA**, **ECC**). Se usa de dos maneras según el objetivo:

- **Para confidencialidad:** el emisor cifra con la clave pública del receptor. Como solo el receptor tiene la privada correspondiente, solo él puede descifrar.
  ```text
  Ana cifra con la CLAVE PÚBLICA de Beto ──► solo Beto descifra con su CLAVE PRIVADA
  ```
- **Para firma (autenticación + no repudio):** el emisor cifra un resumen del mensaje con su clave privada. Cualquiera puede comprobarlo con su clave pública, lo que demuestra que el mensaje lo envió él y no se ha alterado.
  ```text
  Ana firma con su CLAVE PRIVADA ──► cualquiera verifica con la CLAVE PÚBLICA de Ana
  ```

El asimétrico es lento, así que no se usa para cifrar archivos grandes. En la práctica se combinan los dos en un **esquema híbrido** (el que usa TLS): el asimétrico sirve para intercambiar de forma segura una clave simétrica de sesión, y con esa clave rápida se cifra ya toda la comunicación. Lo mejor de cada mundo.

```text
1. Asimétrico: Ana y Beto acuerdan en secreto una clave de sesión K
2. Simétrico (rápido): usan K para cifrar todos los datos de la conversación
```

### 10.3. Funciones hash e integridad

Una función resumen (*hash*) transforma un dato de cualquier tamaño en una huella de longitud fija (algoritmos **SHA-256**, **SHA-3**). Tiene dos propiedades clave: el mismo dato produce siempre la misma huella, y cualquier cambio mínimo en el dato produce una huella completamente distinta. Por eso sirve para comprobar la **integridad**: calculo el hash antes y después; si coincide, el dato no se ha alterado.

*Ejemplo:* cuando descargas una ISO de Linux, la web publica su hash SHA-256. Calculas el hash de tu descarga (`sha256sum archivo.iso`) y comparas: si coincide, la descarga es íntegra; si no, se corrompió o la manipularon. En Windows, `sfc` usa esta idea para verificar los archivos del sistema; en Linux, `cksum` o `rkhunter`.

### 10.4. Firma digital, certificados y PKI

La **firma digital** combina las dos ideas anteriores: se calcula el hash del documento y se cifra ese hash con la clave privada del firmante. El resultado aporta a la vez integridad (si el documento cambia, el hash no cuadra), autenticación (solo el firmante tiene su clave privada) y no repudio (no puede negar que firmó).

Queda un problema de confianza: ¿cómo sé que una clave pública es realmente de quien dice ser y no de un impostor? Lo resuelven los **certificados digitales**, documentos que vinculan una clave pública con una identidad y que emite una **Autoridad de Certificación (CA)** de confianza, dentro de una **Infraestructura de Clave Pública (PKI)**. Es el mecanismo que hay detrás del candado de las webs `https://`: el navegador confía en la web porque su certificado está firmado por una CA en la que el navegador ya confía.

### 10.5. Cifrado en reposo

Protege los datos almacenados por si se pierde o roba el soporte:
- **Windows:** EFS (cifra archivos y carpetas sueltos) y BitLocker (cifra el disco completo).
- **Linux:** LUKS (cifrado de disco/partición completo, la opción robusta y estándar), eCryptfs o fscrypt (a nivel de carpeta) y GnuPG (para ficheros concretos).

### 10.6. Cifrado en tránsito

Protege los datos mientras viajan por la red, aunque el fichero ya fuera cifrado en origen (el sobre, además del contenido):
- **TLS/HTTPS:** cifra el canal web mediante el esquema híbrido con certificados.
- **SSH:** administración remota cifrada y autenticada; es preferible autenticarse con par de claves que con contraseña.
- **VPN:** crea un túnel cifrado a través de Internet, clave para el teletrabajo: el empleado accede a la red interna como si estuviera físicamente en la oficina, pero su tráfico va protegido.

> **Recuerda:** En reposo y en tránsito son dos problemas distintos: cifrar el disco no protege el envío, y cifrar el canal no protege lo que queda guardado. Un sistema bien protegido aplica los dos.

> **Autoevaluación:** (1) ¿Por qué el cifrado asimétrico resuelve el problema del intercambio de clave del simétrico? (2) Si Ana quiere mandarle a Beto un mensaje secreto, ¿con qué clave lo cifra? ¿Y si quiere firmarlo para demostrar que es suyo? (3) ¿Qué objetivo CIDAN te da un hash y cuál te da la firma digital? (4) Clasifica en reposo/tránsito: BitLocker, TLS, LUKS, VPN, GnuPG sobre un fichero.

---

## 11. Vulnerabilidades: clasificación y gestión

Recuerda la cadena del tema 4: una amenaza aprovecha una vulnerabilidad para provocar un incidente. Como la vulnerabilidad es lo único que controlamos de esa cadena, saber clasificarla es el paso previo a priorizarla y corregirla.

### 11.1. Clasificación por tipología (naturaleza de la debilidad)

- **Técnica:** un fallo en el hardware o el software. Ejemplos: inyección SQL, desbordamiento de búfer, un servicio sin parchear, permisos excesivos.
- **Humana:** un fallo de las personas o la organización. Ejemplos: reutilizar contraseñas, caer en un phishing, no dar de baja cuentas de exempleados, no tener política de copias.
- **Física / ambiental:** una debilidad del entorno. Ejemplos: un CPD sin extinción de incendios, una sala de servidores sin control de acceso, la ausencia de SAI.

### 11.2. Clasificación por origen (en qué momento nace la vulnerabilidad técnica)

- **Diseño:** el fallo está en la arquitectura o el protocolo, antes incluso de escribir código. Ejemplo: usar Telnet o HTTP, que por diseño no cifran. Se corrige rediseñando o sustituyendo por una alternativa segura (SSH, HTTPS).
- **Implementación:** un *bug* introducido al programar. Ejemplo: una inyección SQL, un XSS, un desbordamiento de búfer. Se corrige con el parche del fabricante.
- **Configuración:** el software es correcto, pero está mal configurado o desactualizado. Ejemplo: credenciales por defecto sin cambiar, permisos `777`, un puerto de administración abierto a Internet, falta de parches. Se corrige con *hardening* (endurecimiento) y gestión de parches. Es, con diferencia, el origen más frecuente en el día a día de un administrador.

### 11.3. Marcos profesionales: CVE, CWE y CVSS

En el mundo real, las vulnerabilidades no se describen "a mano": existen tres estándares que las ordenan y que no hay que confundir:

| Estándar | Qué identifica | Ejemplo | Quién lo mantiene |
| :--- | :--- | :--- | :--- |
| **CVE** | Una vulnerabilidad concreta en un producto concreto | `CVE-2021-44228` (Log4Shell) | MITRE (`cve.org`); la NVD le añade datos |
| **CWE** | El tipo de debilidad subyacente (la clase) | `CWE-89` (inyección SQL) | MITRE (`cwe.mitre.org`) |
| **CVSS** | La severidad (nota de 0 a 10) | Vector + nota, p. ej. `9,8` Crítica | FIRST (`first.org/cvss`) |

La relación entre ellos: una **CVE** (el caso concreto) es una instancia de una **CWE** (el tipo de fallo), y se le asigna una gravedad con **CVSS** (la nota). La versión vigente de CVSS es la **v4.0**, con estas bandas de severidad:

| Nota CVSS | Severidad |
| :---: | :---: |
| `0.0` | Ninguna |
| `0.1 – 3.9` | Baja |
| `4.0 – 6.9` | Media |
| `7.0 – 8.9` | Alta |
| `9.0 – 10.0` | Crítica |

Una advertencia conceptual importante: **CVSS mide la severidad técnica, no el riesgo**. Una vulnerabilidad crítica (9,8) en un servidor interno apagado tiene menos riesgo real que una media (5,0) en el servidor web público del centro. El riesgo depende, además de la severidad, del contexto (exposición, criticidad del activo).

### 11.4. Ciclo de gestión de vulnerabilidades

No es una tarea puntual, sino un ciclo continuo:

```text
  DETECTAR ──► PRIORIZAR ──► REMEDIAR ──► VERIFICAR ──┐
     ▲                                                │
     └────────────────────────────────────────────────┘
```

- **Detectar:** con escáneres como OpenVAS/Greenbone o Nessus, y auditorías de configuración con Lynis.
- **Priorizar:** ordenar lo encontrado por CVSS y por exposición real.
- **Remediar:** aplicar el parche o corregir la configuración.
- **Verificar:** volver a escanear para confirmar que la vulnerabilidad ya no está.

> **Autoevaluación:** (1) Clasifica por tipología y origen: "el router tiene admin/admin", "la web es vulnerable a inyección SQL", "el CPD no tiene extinción", "se usa Telnet para administrar". (2) ¿Por qué una CVSS 9,8 no siempre implica el mayor riesgo? (3) Pon en orden las cuatro fases del ciclo de gestión.

---

## 12. Integridad del sistema: rootkits y verificación

Este tema aterriza la integridad (la "I" de CIDAN) en una amenaza concreta y muy ilustrativa: los rootkits, y las herramientas con las que se combaten.

### 12.1. Qué es un rootkit y cómo funciona

Un **rootkit** es un conjunto de herramientas maliciosas cuyo objetivo es obtener y mantener acceso privilegiado (de "root"/administrador) a un sistema ocultando su propia presencia y la de otros componentes (procesos, ficheros, conexiones, cuentas). Su rasgo definitorio no es infectar, sino el **sigilo**: se interpone entre quien pregunta ("¿qué procesos hay?", "¿qué archivos hay en esta carpeta?") y la respuesta del sistema, falseando lo que el usuario y las herramientas "ven". Según el nivel donde se instala:

- **Userland (espacio de usuario):** sustituye o parchea binarios y bibliotecas del sistema (`ls`, `ps`, `netstat`…) para que filtren de su salida lo que el atacante quiere ocultar. Es el más fácil de detectar.
- **Kernel (núcleo):** se carga como módulo o driver y modifica las estructuras internas del núcleo. Al operar con el mismo privilegio que el SO, la ocultación es casi total y detectarlo "desde dentro" es poco fiable.
- **Bootkit / firmware:** se aloja antes del SO (en el gestor de arranque, la UEFI o el firmware de un dispositivo) y persiste incluso tras reinstalar el sistema operativo.

La consecuencia conceptual es demoledora: con un rootkit de kernel instalado, no puedes confiar en nada de lo que el propio sistema te informa. De ahí dos principios prácticos:
1. **La detección fiable se hace desde fuera:** arrancando el equipo con un medio limpio (un Live USB/CD) o analizando el disco desde otro ordenador, y comparando hashes de los ficheros críticos contra una base creada cuando el sistema estaba limpio.
2. Ante una infección confirmada de kernel o firmware, lo razonable es **reinstalar desde cero** (y, si es firmware, reflashear o retirar el hardware).

### 12.2. Verificación de integridad en Windows: SFC y DISM

- **SFC (*System File Checker*, "comprobador de archivos de sistema"):** examina la integridad de los archivos de sistema protegidos y repara los dañados con copias buenas del almacén de componentes. Uso habitual, como administrador: `sfc /scannow`. Deja su registro en `%WinDir%\Logs\CBS\CBS.log` (las líneas de SFC van marcadas con `[SR]`).
- **DISM (*Deployment Image Servicing and Management*):** repara el almacén de componentes del que SFC saca las copias buenas. Uso: `DISM /Online /Cleanup-Image /RestoreHealth`. Microsoft recomienda ejecutar DISM antes que SFC: si el almacén está dañado, SFC no tendría de dónde sacar archivos sanos.

### 12.3. Verificación de integridad en Linux: `rkhunter`

`rkhunter` (*Rootkit Hunter*) detecta rootkits comparando huellas de comandos y archivos críticos con valores de referencia, y buscando ficheros ocultos, permisos incorrectos y aplicaciones a la escucha sospechosas. Uso básico: `rkhunter --propupd` para crear la base de huellas con el sistema limpio, y después `rkhunter --check` para analizar. Su log está en `/var/log/rkhunter.log`. Se complementa muy bien con `chkrootkit` (lo que a uno se le escapa, lo pilla el otro).

> **Recuerda:** La detección más fiable de un rootkit avanzado se hace desde fuera del sistema comprometido, precisamente porque un rootkit de kernel puede engañar a cualquier herramienta que se ejecute dentro de él.

> **Autoevaluación:** (1) ¿Qué diferencia a un rootkit de un virus "normal"? (2) ¿Por qué un rootkit de kernel se detecta mejor arrancando con un Live USB? (3) ¿En qué orden se ejecutan DISM y SFC y por qué?

---

## 13. Protección perimetral

El **perímetro** es la frontera entre la red de la organización y el exterior (Internet). Tradicionalmente la seguridad se concentraba ahí, como las murallas de un castillo. Hoy, con el teletrabajo y la nube, ese perímetro se ha difuminado: hay servicios fuera y usuarios conectándose desde cualquier sitio, así que ya no basta una muralla; se necesita un plan integral con varias capas. Los elementos de ese plan:

- **Cortafuegos (firewall):** filtra el tráfico entre redes según reglas, permitiendo o bloqueando conexiones. Es la primera línea de la frontera.
- **IDS/IPS:** sistemas de detección (`IDS`, avisa) y prevención (`IPS`, además bloquea) de intrusiones. Reconocen patrones de ataque en el tráfico.
- **DMZ (zona desmilitarizada):** una subred aislada donde se colocan los servicios que tienen que ser accesibles desde Internet (web, correo). La clave: si comprometen el servidor web, no obtienen acceso directo a la red interna, porque está en una zona separada.
- **Segmentación y VLAN:** dividir la red interna en segmentos lógicos (usuarios, servidores, invitados, gestión) para contener el movimiento lateral de un atacante: si entra en un segmento, no llega automáticamente a los demás.
- **NAC (control de admisión a la red):** decide qué dispositivos pueden conectarse, evitando que cualquier visitante enchufe su portátil a una toma de red o al wifi y ya esté dentro.
- **VPN:** da acceso remoto seguro (teletrabajo) mediante un túnel cifrado y autenticado, sin tener que exponer los servicios internos a Internet.

Un esquema típico de perímetro:

```text
   INTERNET
      │
   [ Router + Cortafuegos frontera ]
      │
      ├──────────────► [ DMZ ] → servidor web / correo (accesible desde fuera)
      │
   [ IDS/IPS ]
      │
   [ Red interna segmentada en VLAN ]
      ├── VLAN usuarios
      ├── VLAN servidores
      ├── VLAN invitados (wifi aislado)
      └── VLAN gestión
      ▲
   [ VPN ] ← teletrabajadores entran por un túnel cifrado
```

> **Idea central: defensa en profundidad.** No se confía en una sola barrera, sino en varias capas: si una falla, las siguientes contienen el ataque. Por eso el servidor web va en la DMZ y no en la red interna: al ser el más expuesto, se aísla para que su caída no arrastre al resto.

> **Autoevaluación:** (1) ¿Qué diferencia un IDS de un IPS? (2) Explica con tus palabras por qué un servicio público va en la DMZ y no en la LAN. (3) ¿Qué problema concreto resuelve la segmentación en VLAN?

---

## 14. Análisis forense

Cuando, a pesar de todo, ocurre un incidente, entra en juego el **análisis forense digital**: la disciplina que identifica, preserva, analiza y presenta datos almacenados electrónicamente tras un incidente. Responde a cuatro preguntas —cómo ocurrió el ataque, quién lo hizo, qué datos se vieron afectados y cómo evitarlo en el futuro— y lo hace garantizando que la evidencia pueda usarse como prueba con validez legal.

### 14.1. Finalidad

En la práctica, el análisis forense sirve para descubrir las vulnerabilidades que facilitaron el ataque, recuperar datos perdidos o dañados, restaurar la tecnología comprometida, mejorar la respuesta ante futuros incidentes, prevenir ataques similares y aportar pruebas a un proceso legal. Esos usos se agrupan en cuatro fines:
- **Preventivo:** aprender del incidente para prevenir los siguientes.
- **Correctivo:** corregir los fallos que lo hicieron posible.
- **Probatorio:** aportar pruebas con validez legal ante un tribunal.
- **Auditor:** auditar el estado de sistemas y redes.

### 14.2. Tipos

Según el objeto de estudio: de dispositivos informáticos (ordenadores, servidores), de dispositivos móviles, de memoria (la volátil, la RAM, y la no volátil, los discos), de redes (tráfico y comunicaciones) y de software y malware.

### 14.3. Fases

El proceso sigue una secuencia ordenada; alterarla puede invalidar la investigación:
1. **Estudio inicial:** identificar y asegurar la escena, documentando el estado inicial para que nada se altere.
2. **Identificación de evidencias:** inventariar todos los dispositivos que pueden contener pruebas.
3. **Adquisición de datos:** extraer la información haciendo copias bit a bit (clones exactos), nunca trabajando sobre el original.
4. **Preservación de evidencias:** mantener la integridad mediante la cadena de custodia (ver abajo).
5. **Análisis de la evidencia:** construir una línea temporal, determinar cómo se actuó, identificar autores y medir el impacto.
6. **Recuperación de datos:** restaurar información borrada o dañada.
7. **Análisis de malware:** si se sospecha su presencia, estudiar su funcionamiento.
8. **Documentación y reporte:** redactar un informe claro, preparado para usarse como prueba.
9. **Cumplimiento legal y ético:** asegurar que todo el proceso respeta la legislación, para que la prueba sea admisible.

### 14.4. Cadena de custodia

Es el procedimiento controlado que documenta quién, cuándo y cómo maneja cada evidencia, desde que se encuentra en la escena hasta su análisis en el laboratorio. Es el concepto más importante del tema: una mala manipulación o una laguna en ese registro rompe la trazabilidad y puede invalidar toda la investigación ante un tribunal, por muy sólidas que sean las conclusiones técnicas. Por eso se trabaja siempre sobre copias (nunca sobre el original) y se registra cada paso.

> **Analogía:** Es como la cadena de pruebas en una investigación policial: si no puedes demostrar que la prueba no se manipuló entre la escena del crimen y el juzgado, el juez la descarta. Da igual lo convincente que sea: sin cadena de custodia, no vale.

> **Autoevaluación:** (1) Ordena las fases: análisis, estudio inicial, adquisición, documentación. (2) ¿Por qué se trabaja sobre copias bit a bit y no sobre el disco original? (3) ¿Qué es la cadena de custodia y por qué puede tumbar una investigación entera?

---

## Glosario

- **Activo:** recurso a proteger (hardware, software, datos, personas, reputación).
- **Amenaza:** posible causa de un incidente; externa y no controlable.
- **Vulnerabilidad:** debilidad explotable de un activo; interna y corregible.
- **Incidente:** materialización de una amenaza.
- **Impacto:** valoración del daño que causa un incidente.
- **Riesgo:** `probabilidad × impacto`; mide lo probable que es sufrir un incidente.
- **Salvaguarda:** medida que reduce un riesgo.
- **CIDAN:** Confidencialidad, Integridad, Disponibilidad, Autenticación, No repudio.
- **MFA/2FA:** autenticación multifactor; combina factores de distintas categorías.
- **FAR/FRR:** tasa de falsa aceptación / falso rechazo en biometría.
- **Hash:** función resumen que da una huella fija; detecta cambios (integridad).
- **PKI:** infraestructura de clave pública; CA, certificados y confianza.
- **Cifrado en reposo / en tránsito:** protege datos guardados / datos que viajan.
- **CVE / CWE / CVSS:** vulnerabilidad concreta / tipo de debilidad / severidad.
- **Rootkit:** malware que oculta su presencia manipulando lo que el sistema muestra.
- **DMZ:** zona desmilitarizada; subred aislada para servicios expuestos a Internet.
- **IDS / IPS:** detección / prevención de intrusiones.
- **Cadena de custodia:** procedimiento que preserva la validez legal de la evidencia.
- **Defensa en profundidad:** estrategia de varias capas; si una falla, otra contiene.
