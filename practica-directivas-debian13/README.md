# Guía Práctica: Directivas de Seguridad Local en Debian 13 (CLI y Desktop)

Esta guía documenta la configuración de políticas de contraseñas, directivas de bloqueo y auditoría de accesos en **Debian 13**, la aplicación retroactiva a usuarios existentes y el comportamiento en gestores de pantalla gráficos (Display Managers).

---

## 1. Requisitos Previos e Instalación

Instala los módulos PAM de calidad de contraseñas y el servicio de auditoría del kernel:

```sh
sudo apt update
sudo apt install -y libpam-pwquality auditd
```

---

## 2. Configuración de Directivas

### 2.1 Directiva de Contraseñas (Longitud, Complejidad y Caducidad)

1. **Longitud mínima (8) y Complejidad (3 de 5 clases + no contener el nombre de usuario):**  
   Edita `/etc/security/pwquality.conf`:

```sh
sudo sed -i 's/^# *minlen *=.*/minlen = 8/' /etc/security/pwquality.conf || echo "minlen = 8" | sudo tee -a /etc/security/pwquality.conf
sudo sed -i 's/^# *minclass *=.*/minclass = 3/' /etc/security/pwquality.conf || echo "minclass = 3" | sudo tee -a /etc/security/pwquality.conf
sudo sed -i 's/^# *usercheck *=.*/usercheck = 1/' /etc/security/pwquality.conf || echo "usercheck = 1" | sudo tee -a /etc/security/pwquality.conf
```

2. **Vigencia máxima (30 días para futuras cuentas):**  
   Modifica `/etc/login.defs`:

```sh
sudo sed -i 's/^PASS_MAX_DAYS.*/PASS_MAX_DAYS   30/' /etc/login.defs
```

### 2.2 Directiva de Bloqueo de Cuenta (`pam_faillock`)

Configura el umbral de 3 intentos fallidos y ventana/duración de 15 minutos (900 s) en `/etc/security/faillock.conf`:

```sh
sudo bash -c 'cat <<EOF > /etc/security/faillock.conf
dir = /var/run/faillock
deny = 3
fail_interval = 900
unlock_time = 900
EOF'
```

Asegúrate de que el módulo `faillock` esté activo en la pila de PAM:

```sh
sudo pam-auth-update --enable faillock
```

### 2.3 Auditoría de Accesos (`auditd`)

Habilita e inicia el demonio de auditoría y registra los accesos a los ficheros de sesión:

```sh
sudo systemctl enable --now auditd
sudo auditctl -w /var/log/btmp -p wa -k auth_failures
sudo auditctl -w /var/log/wtmp -p wa -k auth_logins
```

---

## 3. ¿Qué pasa con los usuarios existentes y cómo forzar la política?

### Comportamiento por defecto

* **Contraseñas actuales:** Linux solo almacena el hash en `/etc/shadow`. No puede descifrar la clave previa para saber si cumple las nuevas reglas. El usuario podrá iniciar sesión con su clave antigua (incluso si era insegura).  
* **Bloqueo (`faillock`):** Aplica de inmediato a todos los usuarios; si fallan 3 intentos, la cuenta se bloquea.  
* **Caducidad (`/etc/login.defs`):** Solo afecta a cuentas creadas **después** del cambio.

### Forzar la adopción de la política a usuarios existentes

Para exigir que los usuarios existentes cambien su contraseña y cumplan los nuevos requisitos de complejidad y vigencia en su próximo acceso:

#### A un único usuario:

```sh
# Fijar vigencia máxima a 30 días
sudo chage -M 30 nombre_usuario

# Expirar la contraseña para obligar a cambiarla en el próximo inicio de sesión
sudo chage -d 0 nombre_usuario
```

#### A todos los usuarios regulares del sistema (UID $\geq$ 1000):

```sh
# Itera sobre cuentas humanas (excluyendo 'nobody')
awk -F: '$3 >= 1000 && $3 != 65534 {print $1}' /etc/passwd | while read -r user; do
    echo "Actualizando directivas para: $user"
    sudo chage -M 30 "$user"
    sudo chage -d 0 "$user"
done
```

---

## 4. ¿Qué pasa en Entorno Gráfico (GUI)?

Cuando el sistema cuenta con un entorno de escritorio (GNOME, KDE Plasma, XFCE) y un gestor de pantalla (*Display Manager* como **GDM3**, **SDDM** o **LightDM**):

| Situación | En Terminal / SSH | En Entorno Gráfico (GDM / SDDM / LightDM) |
| :---- | :---- | :---- |
| **Cuenta bloqueada tras 3 fallos** | Muestra mensaje de fallo de autenticación o bloqueo explícito. | La pantalla de bienvenida sacude el cuadro de texto o muestra «Autenticación fallida». No suele decir cuántos intentos quedan para evitar revelar información a terceros. |
| **Contraseña expirada (`chage -d 0`)** | Solicita la clave actual y luego la nueva dos veces en la misma consola interactiva. | Varía según el gestor:<br>• **GDM3 (GNOME):** Detecta la expiración y despliega campos interactivos en la misma pantalla para introducir clave actual y nueva clave.<br>• **LightDM / SDDM:** En versiones o temas básicos pueden fallar silenciosamente, rechazar el login sin dar explicación o requerir cambiarla vía consola TTY (`Ctrl+Alt+F3`). |
| **Violación de complejidad** | Devuelve el error exacto en texto (`BAD PASSWORD: ...`). | **GDM3** muestra una notificación flotante con el motivo del rechazo del módulo `pam_pwquality`. En entornos minimalistas solo devuelve un genérico «Fallo al cambiar contraseña». |

---

## 5. Procedimiento de Pruebas y Recolección de Evidencias

Crea un usuario de prueba:

```sh
sudo adduser --gecos "" TestAudit
# Asigna una clave inicial válida: Password123!
```

### Evidencia (a): Cada directiva configurada

Ejecuta y captura:

```sh
# Ver longitud y complejidad
grep -E '^(minlen|minclass|usercheck)' /etc/security/pwquality.conf

# Ver parámetros de bloqueo
grep -E '^(deny|unlock_time|fail_interval)' /etc/security/faillock.conf

# Ver vigencia de la cuenta
sudo chage -l TestAudit
```

![Directivas de contraseñas, bloqueo y vigencia configuradas en Debian 13](./capturas/01_directivas_configuradas.png)

### Evidencia (b): Rechazo por incumplimiento de requisitos

Obliga a cambiar la clave y prueba introducir una débil:

```sh
sudo chage -d 0 TestAudit
su - TestAudit
```

*Introduce la clave actual (`Password123!`). Cuando solicite la nueva, escribe `abc` o `TestAudit1`.*

> **Captura:** El mensaje devuelto por `pam_pwquality`:

```
BAD PASSWORD: The password is shorter than 8 characters
```

![Rechazo de contraseña por incumplimiento de requisitos con pam_pwquality](./capturas/02_rechazo_complejidad.png)

### Evidencia (c): Cuenta bloqueada tras 3 fallos consecutivos

Provoca 3 intentos erróneos contra la cuenta:

```sh
for i in {1..3}; do
    echo "Intento fallido $i:"
    su - TestAudit -c "exit"
done
```

*(Introduce contraseñas incorrectas en cada petición).*

Captura el estado de bloqueo:

```sh
sudo faillock --user TestAudit
```

> **Captura:** La tabla generada por `faillock` con 3 registros y la columna de validación activa.

Para continuar con las pruebas, desbloquea la cuenta:

```sh
sudo faillock --user TestAudit --reset
```

![Cuenta bloqueada en faillock tras 3 intentos fallidos](./capturas/03_cuenta_bloqueada_faillock.png)

### Evidencia (d): Auditoría de accesos (Equivalente a 4624 y 4625)

#### Fallo de inicio de sesión (Equivalente a ID 4625)

Consulta el registro de auditoría del último intento fallido:

```sh
sudo ausearch -m USER_LOGIN -sv no --raw | tail -n 1
# O mediante journalctl:
sudo journalctl -t su -t login --grep="FAILED|authentication failure" -n 2
```

#### Éxito de inicio de sesión (Equivalente a ID 4624)

Inicia sesión correctamente con la clave válida:

```sh
su - TestAudit -c "exit"
```

Consulta el registro del inicio correcto:

```sh
sudo ausearch -m USER_LOGIN -sv yes --raw | tail -n 1
# O mediante journalctl:
sudo journalctl -t su -t login --grep="session opened" -n 2
```

![Registros de auditoría de accesos fallidos y exitosos](./capturas/04_auditoria_accesos.png)

---

## 6. Limpieza

Una vez obtenidas las capturas:

```sh
sudo deluser --remove-home TestAudit
```
