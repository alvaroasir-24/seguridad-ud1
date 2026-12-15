# Práctica: Directivas de Seguridad Local en Windows Server 2025 (Server Core)

Esta guía detalla el procedimiento paso a paso para configurar las directivas de seguridad local, directivas de contraseñas, políticas de bloqueo y auditoría de accesos exclusivamente desde **PowerShell**, adaptado al entorno en **Español** sin entorno gráfico (Server Core).

---

## 1. Configuración de Directivas de Contraseñas y Bloqueo

### 1.1 Directivas de Cuenta y Bloqueo (`net accounts`)

Ejecuta los siguientes comandos en PowerShell con permisos de Administrador:

```powershell
# Longitud mínima de la contraseña (8 caracteres)
net accounts /minpwlen:8

# Vigencia máxima de la contraseña (30 días)
net accounts /maxpwage:30

# Umbral de bloqueo de la cuenta (3 intentos)
net accounts /lockoutthreshold:3

# Duración del bloqueo de cuenta (15 minutos)
net accounts /lockoutduration:15

# Restablecer el contador de bloqueos tras (15 minutos)
net accounts /lockoutwindow:15
```

---

### 1.2 Habilitar Complejidad de Contraseñas (`secedit`)

Windows exige que la contraseña tenga caracteres de al menos 3 de los siguientes 5 grupos: mayúsculas, minúsculas, dígitos, símbolos y otros caracteres Unicode, además de no incluir 3 o más caracteres consecutivos del nombre de cuenta.

Para activarlo en Server Core:

```powershell
# 1. Exportar la directiva de seguridad actual a un fichero temporal
secedit /export /cfg C:\secpol.cfg

# 2. Modificar el parámetro de complejidad (PasswordComplexity = 1)
(Get-Content C:\secpol.cfg) -replace 'PasswordComplexity = \d', 'PasswordComplexity = 1' | Set-Content C:\secpol.cfg

# 3. Aplicar los cambios a la base de datos de seguridad local
secedit /configure /db C:\Windows\security\local.sdb /cfg C:\secpol.cfg /areas SECURITYPOLICY

# 4. Eliminar el archivo de configuración temporal
Remove-Item C:\secpol.cfg -Force
```

---

## 2. Configuración de la Auditoría de Accesos

En sistemas Windows Server en español, la subcategoría se denomina **«Inicio de sesión»**.

```powershell
# Habilitar la auditoría de sucesos de inicio de sesión (Correcto y Erróneo)
auditpol /set /subcategory:"Inicio de sesión" /success:enable /failure:enable

# Verificar que la directiva quedó aplicada correctamente
auditpol /get /subcategory:"Inicio de sesión"
```

---

## 3. Guía de Recolección de Evidencias

Antes de iniciar las pruebas, crea una cuenta de usuario local temporal:

```powershell
net user TestAudit Password123! /add
```

---

### Evidencia (a): Cada directiva configurada

Muestra la configuración consolidada de contraseñas y bloqueos en pantalla:

```powershell
net accounts
```

Comprueba también el estado de la directiva de auditoría:

```powershell
auditpol /get /subcategory:"Inicio de sesión"
```

> **Qué capturar:** La salida de ambos comandos mostrando los parámetros:

> - Longitud mínima: `8`  
> - Vigencia máxima: `30`  
> - Umbral de bloqueo: `3`  
> - Duración del bloqueo: `15`  
> - Ventana de observación: `15`  
> - Inicio de sesión: `Correcto y erróneo`

![Directivas de contraseñas, bloqueo y auditoría configuradas](./capturas/01_directivas_configuradas.png)

---

### Evidencia (b): Rechazo por incumplimiento de complejidad/longitud

Intenta asignar una contraseña no válida (por ejemplo, longitud menor a 8 o sin complejidad requerida):

```powershell
net user TestAudit abc
```

![Error 2245 al intentar asignar contraseña que no cumple complejidad](./capturas/02_rechazo_complejidad.png)

> **Qué capturar:** El mensaje de error devuelto por la consola:

```
La contraseña no cumple con los requisitos de la directiva de contraseñas.
Compruebe los requisitos de longitud mínima, complejidad e historial de la contraseña.
Se ha producido el error del sistema 2245.
```

---

### Evidencia (c): Cuenta bloqueada tras 3 fallos consecutivos

Provoca 3 inicios de sesión fallidos contra la cuenta de prueba:

```powershell
1..3 | ForEach-Object {
    Write-Host "Provocando intento fallido $_..."
    runas /user:TestAudit cmd.exe
}
```

*(Introduce cualquier contraseña errónea cada vez que se solicite).*

Para mostrar la evidencia del estado bloqueado:

```powershell
net user TestAudit
```

> **Qué capturar:**

> 1. La salida de `net user TestAudit`, verificando el campo:  
>    `Cuenta activa                        Bloqueada`  
> 2. Opcionalmente, ejecuta un intento adicional:  
>    `runas /user:TestAudit cmd.exe`  
>    y captura el error: *«La cuenta a la que se hace referencia está bloqueada y no se puede iniciar sesión en ella.»*

![Estado de cuenta bloqueada tras 3 intentos fallidos](./capturas/03_cuenta_bloqueada.png)

---

### Evidencia (d): Eventos 4624 y 4625 en el Visor de Eventos

#### 1. Evento de inicio de sesión fallido (ID 4625)

Consulta el último evento fallido generado por las pruebas anteriores:

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} -MaxEvents 1 | Format-List TimeCreated, Id, Message
```

![Evento 4625 de inicio de sesión fallido en PowerShell](./capturas/04_evento_4625_fallido.png)

#### 2. Evento de inicio de sesión correcto (ID 4624)

Para generar un evento correcto, primero desbloquea al usuario de pruebas y realiza un inicio de sesión válido:

```powershell
# Desbloquear usuario
net user TestAudit /active:yes

# Iniciar sesión correctamente (introduce: Password123!)
runas /user:TestAudit "cmd.exe /c exit"

# Consultar el último evento correcto registrado
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624} -MaxEvents 1 | Format-List TimeCreated, Id, Message
```

![Evento 4624 de inicio de sesión correcto en PowerShell](./capturas/05_evento_4624_correcto.png)

> **Qué capturar:** La salida de ambos comandos `Get-WinEvent`, verificando en el bloque de texto el `Id` (4624 y 4625), la marca de tiempo y el nombre de la cuenta (`TestAudit`).

---

## 4. Limpieza de Entorno (Post-práctica)

Una vez obtenidas todas las evidencias, elimina la cuenta de pruebas:

```powershell
net user TestAudit /delete
```
