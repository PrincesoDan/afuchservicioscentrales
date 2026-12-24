# Runbook de operación — AFUCH Servicios Centrales

Operación del sitio en un VPS con Docker. Encargado: Agencia La Palanca.
Archivos: `infra/docker-compose.yml`, `infra/Dockerfile`, `infra/Caddyfile`, `infra/respaldo/`.

En los comandos, `dc` significa:

```bash
alias dc='docker compose -f /opt/afuch/infra/docker-compose.yml --env-file /opt/afuch/infra/.env'
```

---

## 1. Requisitos del VPS

- Ubuntu Server LTS, 2 vCPU, 2–4 GB RAM, 40 GB de disco (referencial; ~900 socios).
- Docker Engine con el plugin `docker compose` (script oficial; no usar el «Administrador de
  Docker» del panel del proveedor, para no tener dos formas de operar los mismos contenedores):
  ```bash
  curl -fsSL https://get.docker.com | sh
  docker run --rm hello-world && docker compose version
  ```
- `openssl` y `rclone` (copia de respaldos fuera del VPS).
- Contratado a nombre de AFUCH (propuesta §6). El ensayo de octubre de 2026 corre en un
  Hostinger KVM 2; la titularidad a nombre de AFUCH sigue pendiente de confirmar (plan, P11).

## 2. Endurecimiento inicial

1. Crear un usuario sin privilegios de root para operar; deshabilitar el ingreso SSH de `root` y por contraseña (`PermitRootLogin no`, `PasswordAuthentication no`). Solo llaves SSH.
   ```bash
   printf 'PermitRootLogin no\nPasswordAuthentication no\n' > /etc/ssh/sshd_config.d/00-afuch.conf
   sshd -t && systemctl restart ssh
   sshd -T | grep -E '^(permitrootlogin|passwordauthentication)'
   ```
   El archivo se llama `00-…` porque SSH aplica el primer valor que lee y así gana sobre la
   configuración que deja el proveedor. Probar el ingreso en otra terminal antes de cerrar la
   sesión abierta. Si se opera como `root`, usar al menos `PermitRootLogin prohibit-password`.
2. Firewall: permitir solo 22, 80 y 443.
   ```bash
   ufw default deny incoming && ufw allow 22/tcp && ufw allow 80/tcp && ufw allow 443 && ufw enable
   ```
3. Actualizaciones de seguridad automáticas: `apt install unattended-upgrades`.
4. Cifrado de disco si el proveedor lo ofrece.
5. Postgres **no** publica puertos: solo lo alcanza la red interna de compose.

## 3. DNS y correo

- Registro `A` (y `AAAA` si aplica) de `afuchscen.cl` y `www.afuchscen.cl` hacia la IP del VPS. Caddy obtiene el certificado HTTPS solo cuando el DNS apunta al VPS.
- Los DNS del dominio se administran en Vercel (nameservers `vercel-dns.com`), donde también
  vive el sitio anterior. Para el cambio: quitar `afuchscen.cl` y `www` del proyecto de Vercel
  y recién entonces crear los registros `A`. No tocar el `MX` ni los registros de Resend.
- Resend: agregar el dominio y crear los registros SPF/DKIM que indique el panel. Sin eso, los correos de verificación caen en spam.

## 4. Primer despliegue

```bash
sudo mkdir -p /opt/afuch && sudo chown "$USER" /opt/afuch
git clone https://github.com/PrincesoDan/afuchservicioscentrales.git /opt/afuch && cd /opt/afuch
cp infra/.env.example infra/.env && chmod 600 infra/.env
# Completar infra/.env: generar cada clave con openssl (ver comentarios del archivo).
# POSTGRES_PASSWORD en hexadecimal (openssl rand -hex 24): va dentro de DATABASE_URL.
```

**Guardar `CLAVE_CIFRADO`, `CLAVE_HMAC` y la clave de respaldos también fuera del VPS**
(gestor de contraseñas de La Palanca y copia sellada para AFUCH). Sin ellas, los datos
cifrados y los respaldos son irrecuperables.

```bash
dc --profile herramientas build   # sin --profile, compose omite la imagen de la CLI
dc run --rm herramientas pnpm --filter @afuch/db migrate:deploy
dc up -d
dc run --rm herramientas pnpm cli admin:crear persona@lapalanca.cl
```

`admin:crear` imprime una contraseña y un secreto TOTP una sola vez: cargarlo en una app
autenticadora (Google Authenticator, 1Password, etc.) y guardar la contraseña en el gestor.

Verificar: `https://www.afuchscen.cl` responde, `/admin/ingreso` permite entrar.

### 4.1 Ensayo en un subdominio de prueba

Para revisar todo sin tocar el sitio en línea, el primer despliegue se hace con
`DOMINIO=prueba.afuchscen.cl` y `NEXTAUTH_URL=https://www.prueba.afuchscen.cl`, y dos registros
`A` hacia el VPS: `prueba` y `www.prueba` (el `Caddyfile` sirve `www.<DOMINIO>` y redirige el
dominio desnudo). Comprobar con `dig +short www.prueba.afuchscen.cl` antes de `dc up -d`.

Socios ficticios con correos reales de quienes revisan (README §4, «Datos de prueba»):

```bash
# En el VPS:
mkdir -p /opt/afuch/infra/entrada
# En el equipo local: sube el padrón de prueba (Nombre, apellidos y Mail; hasta 9 personas).
scp info/test-1.xlsx root@<ip>:/opt/afuch/infra/entrada/
# En el VPS:
dc run --rm herramientas pnpm cli prueba:cargar /entrada/test-1.xlsx              # vista previa
dc run --rm herramientas pnpm cli prueba:cargar /entrada/test-1.xlsx --confirmar
shred -u /opt/afuch/infra/entrada/test-1.xlsx
```

Cada persona queda con un RUT ficticio (`11.111.111-1`, `22.222.222-2`, …) y dos meses de
descuentos inventados; se registra en `/socios/registro` con su correo. Los correos se envían
de verdad por Resend.

**Antes de pasar a producción**, quitar lo ficticio y cambiar el dominio:

1. `dc run --rm herramientas pnpm cli socio:eliminar <rut-ficticio> --confirmar` por cada
   socio de prueba (o partir de una base vacía, con consentimiento explícito para borrar el
   volumen).
2. En `infra/.env`: `DOMINIO=afuchscen.cl` y `NEXTAUTH_URL=https://www.afuchscen.cl`; `dc up -d`.
3. DNS del dominio real (sección 3) y borrar los registros `prueba` y `www.prueba`.

## 5. Carga mensual

**Planilla de descuentos** (canal de entrega con AFUCH: plan P7).

- Desde `/admin/planilla`: subir el `.xlsx`, revisar vista previa y advertencias, «Importar».
- Desde el VPS:
  ```bash
  mkdir -p /opt/afuch/infra/entrada && cp planilla.xlsx /opt/afuch/infra/entrada/
  dc run --rm herramientas pnpm cli planilla:importar /entrada/planilla.xlsx             # vista previa
  dc run --rm herramientas pnpm cli planilla:importar /entrada/planilla.xlsx --confirmar
  shred -u /opt/afuch/infra/entrada/planilla.xlsx
  ```

Las filas con RUT de DV inválido se excluyen y se informan como advertencia: enviar la lista
de filas a AFUCH para que corrija la planilla.

**Bajas de socios.** Importar nunca deshabilita. Cuando AFUCH lo indique:
`/admin/socios` → filtro «Ausentes del último mes» → «Deshabilitar ausentes», o por RUT
(`pnpm cli socio:desactivar <rut>`).

**Correos de socios.** El socio se registra e ingresa con el correo que AFUCH tiene
registrado; sin correo cargado no puede crear su cuenta.

- Lista completa (Excel validado por AFUCH con columnas `RUT` y `Mail`/`Correo`; si el DV viene
  en su propia columna `DV`, se junta con el RUT): `/admin/correos`, o
  `dc run --rm herramientas pnpm cli correos:importar /entrada/correos.xlsx` (vista previa) y
  luego con `--confirmar`. Borrar el archivo después (`shred -u`). Los RUT que no son socios
  se omiten: importar primero la planilla del mes.
- Un socio cambió de correo o no le llega el mensaje: verificar su identidad con AFUCH y
  corregirlo en `/admin/correos` (`pnpm cli socio:correo <rut> <correo>`). Conserva su cuenta
  y contraseña; se avisa al correo anterior.
- Enviar un comunicado a los socios (impakt-mail): exportar nombre y correo de los habilitados
  con correo. `/entrada` es de solo lectura, así que se monta una carpeta de salida:
  `mkdir -p -m 700 /root/salida && dc run --rm -v /root/salida:/salida herramientas pnpm cli correos:exportar /salida/socios.xlsx`.
  Queda en auditoría (`socios.correos_exportados`, solo la cantidad). Copiar el archivo a
  `impakt-mail/data/` (fuera de git) y borrarlo del VPS con `shred -u` apenas se copie.

**Acceso indebido a una cuenta.** Verificar la identidad del socio con AFUCH, corregir el
correo si corresponde y usar «Anular cuenta» (`pnpm cli socio:anular-cuenta <rut>`). El socio
vuelve a registrarse; las sesiones de la cuenta anulada dejan de valer.

**Rendición de cuentas.** `/admin/rendicion` o
`dc run --rm herramientas pnpm cli rendicion:publicar /entrada/doc.pdf --titulo "…" --categoria "…" --fecha AAAA-MM-DD`.

## 6. Actualizar la aplicación

Un push a `main` no se publica solo: hay que desplegar en el VPS.

```bash
/opt/afuch/infra/deploy.sh              # última versión de origin/main
/opt/afuch/infra/deploy.sh <tag|sha>    # una versión puntual
```

El script hace, en orden: respaldo (sección 7), `git fetch` + avance de `main`,
`dc --profile herramientas build` (sin `--profile`, compose omite la imagen de la CLI),
migraciones, `dc up -d`, verificación de que `https://www.<DOMINIO>` responde y limpieza de
imágenes viejas. Se detiene ante el primer error y se niega a correr si hay cambios sin commit
en `/opt/afuch`. Al terminar imprime el commit anterior.

**Rollback.** `/opt/afuch/infra/deploy.sh <commit-anterior>`. Las migraciones solo
avanzan: si la versión nueva cambió el schema de forma incompatible, restaurar el respaldo
tomado antes de actualizar (sección 8).

## 7. Respaldos

1. Clave de respaldo:
   ```bash
   sudo mkdir -p /etc/afuch && openssl rand -base64 48 | sudo tee /etc/afuch/clave-respaldo >/dev/null
   sudo chmod 600 /etc/afuch/clave-respaldo
   ```
2. Destino fuera del VPS: configurar un remoto con `rclone config` (almacenamiento de objetos a nombre de AFUCH) y definir `RCLONE_DESTINO`.
3. Cron diario del usuario root:
   ```
   RCLONE_DESTINO=respaldo:afuch-respaldos
   15 3 * * * /opt/afuch/infra/respaldo/respaldar.sh >> /var/log/afuch-respaldo.log 2>&1
   ```
4. Retención por defecto: 30 días (`RETENCION_DIAS`). Pendiente de confirmar con AFUCH (plan P8).

Cada respaldo contiene la base (`pg_dump`) y los PDF de rendición, cifrados con AES-256.
Los datos personales ya van cifrados por la aplicación dentro del dump.

## 8. Restaurar

```bash
/opt/afuch/infra/respaldo/restaurar.sh /var/backups/afuch/afuch-db-AAAAMMDD-HHMMSS.dump.enc \
  /var/backups/afuch/afuch-documentos-AAAAMMDD-HHMMSS.tar.gz.enc
```

**Prueba de restauración mensual** (obligatoria): restaurar el último respaldo en un
VPS o máquina de pruebas con las mismas claves y comprobar que un socio de prueba ve
sus descuentos. Registrar fecha y resultado.

## 9. Monitoreo

- Disponibilidad: un servicio externo de monitoreo que consulte `https://www.afuchscen.cl/` cada 5 minutos y avise por correo.
- Respaldos: revisar `/var/log/afuch-respaldo.log`; configurar `MAILTO` en el cron para recibir los errores.
- Logs de la app: `dc logs --since 24h web`.
- Auditoría funcional: `/admin/auditoria`.

## 10. Rotación de claves

| Clave | Procedimiento | Efecto |
|---|---|---|
| `NEXTAUTH_SECRET` | Cambiar en `infra/.env` y `dc up -d` | Cierra todas las sesiones. |
| `POSTGRES_PASSWORD` | `ALTER USER` en Postgres, cambiar en `.env`, `dc up -d` | — |
| `RESEND_API_KEY` | Crear nueva en Resend, cambiar en `.env`, `dc up -d`, revocar la anterior | — |
| Contraseña/TOTP de un admin | `pnpm cli admin:crear <email>` (reinicia ambos) | — |
| Baja de un admin | `pnpm cli admin:desactivar <email>` | Pierde acceso de inmediato. |
| `CLAVE_CIFRADO` / `CLAVE_HMAC` | `pnpm cli claves:rotar` (sección 10.1) | Recifra RUT, nombres, correos y secretos TOTP; recalcula los índices de RUT y de correo. Sesiones, contraseñas y códigos TOTP siguen funcionando. |

### 10.1 Rotar `CLAVE_CIFRADO` y/o `CLAVE_HMAC`

Cuándo: ante sospecha de filtración de `infra/.env` o de una clave, al dar de baja a alguien
que tuvo acceso a las claves, o como higiene periódica. Se puede rotar una sola o ambas.

1. **Respaldo manual** antes de empezar: `/opt/afuch/infra/respaldo/respaldar.sh`.
2. **Detener la app** (mientras corre la rotación y hasta cambiar el `.env`, la app con las
   claves viejas no puede leer la base):
   ```bash
   dc stop web
   ```
3. **Generar las claves nuevas** y guardarlas en el gestor de contraseñas:
   ```bash
   openssl rand -base64 32   # CLAVE_CIFRADO_NUEVA
   openssl rand -base64 32   # CLAVE_HMAC_NUEVA (distinta)
   ```
4. **Vista previa** (solo comprueba que todo se descifra con las claves actuales):
   ```bash
   dc run --rm -e CLAVE_CIFRADO_NUEVA='…' -e CLAVE_HMAC_NUEVA='…' herramientas pnpm cli claves:rotar
   ```
   Para rotar solo una, pasa solo esa variable.
5. **Aplicar**: mismo comando con `--confirmar`. Todo ocurre en una transacción que, antes de
   confirmar, relee cada registro con las claves nuevas; si algo no calza, se revierte entero.
6. **Actualizar `infra/.env`**: `CLAVE_CIFRADO` y/o `CLAVE_HMAC` pasan a ser los valores nuevos.
7. **Levantar**: `dc up -d web`. Verificar ingresando como socio de prueba y en `/admin`.
8. **Conservar las claves anteriores** (con fecha) hasta que venza el último respaldo cifrado
   con ellas (30 días por defecto): para restaurar un respaldo viejo se usa el `.env` de su época.

Si el paso 4 o 5 informa valores que no se pueden descifrar, las claves de `infra/.env` no son
las que cifraron la base: no continúes y revisa el historial de claves en el gestor.

## 11. Incidentes

Ver `docs/cumplimiento/procedimientos.md` §3.
