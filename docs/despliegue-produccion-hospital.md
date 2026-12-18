# TechConnect en el Hospital Ramón y Cajal (servidor HRCBIOMODELOS)

Todo lo necesario para usar, mantener y, si hiciera falta, volver a montar TechConnect en el servidor del hospital: cómo está instalado, cómo se entra, cómo se gestionan usuarios y copias de seguridad, cómo se actualiza y qué queda pendiente.

> Aquí no hay contraseñas. Las de la aplicación están en `/opt/techconnect/.env.docker` en el servidor (solo puede leerlo `marcos`) y deben guardarse en el gestor de contraseñas. La aplicación guarda **datos de salud de pacientes**: no compartas contraseñas por correo ni chat.

Última actualización: 2026-12-18 (v1.1.0).

---

## 1. Resumen

| Dato | Valor |
| --- | --- |
| Dirección de la aplicación | **https://techconnect.ryc/** |
| Servidor | `HRCBIOMODELOS`, IP `10.196.58.23` (RHEL 9.7, 2 vCPU, 3,6 GB RAM) |
| Versión instalada | `v1.1.0` (fichero `/opt/techconnect/VERSION`) |
| Carpeta de la aplicación | `/opt/techconnect` |
| Usuario para administrar el servidor | `marcos` (por SSH, con clave) |
| Copias de seguridad | Cada noche a las 02:30 en `/data/backups/techconnect`, se guardan 30 días |
| Certificado HTTPS | Emitido por la CA del hospital (CA-RYC). **Renovar antes del 2032-06-26** |
| Contacto de Sistemas | Informática GAE Ramón y Cajal Área 4 |
| Contacto técnico de in2ai | Marcos Javier Magni Mattoni |

La aplicación funciona con Docker, dividida en cuatro contenedores que arrancan solos (también después de reiniciar el servidor):

```text
 Navegador ──HTTPS──▶ tls ──▶ web ──▶ api ──▶ db
                     (puerta    (pantallas) (lógica)  (base de datos,
                      con candado)                     volumen postgres-data)
```

| Contenedor | Qué hace |
| --- | --- |
| `tls` | Recibe las visitas por los puertos 80 y 443 y las cifra con el certificado del hospital. El 80 solo redirige a HTTPS |
| `web` | Las pantallas de la aplicación (español e inglés) |
| `api` | La lógica: lee y escribe en la base de datos |
| `db` | PostgreSQL. Todos los datos están en el volumen `techconnect_postgres-data`, en el disco de datos |

Desde fuera solo se puede llegar a `tls` (80/443) y a SSH (22). La base de datos y la API no son accesibles desde la red.

---

## 2. Entrar en la aplicación

**Desde un ordenador del hospital:** abrir **https://techconnect.ryc/**. No hay que instalar nada: el certificado de la CA del hospital ya está en todos los puestos corporativos.

**Desde fuera del hospital** (por ejemplo, el portátil de in2ai):

1. Conectar la **VPN del hospital**. La VPN de in2ai tiene permitidos los puertos 22, 80 y 443 hacia `10.196.58.23`.
2. Importar una sola vez el certificado de la CA del hospital (`ca_ryc-public_cert-2.pem`, también en el servidor como `/etc/techconnect/tls/ca-ryc.crt`) como entidad raíz de confianza:

   ```powershell
   Import-Certificate -FilePath "$env:USERPROFILE\Downloads\ca_ryc-public_cert-2.pem" -CertStoreLocation Cert:\CurrentUser\Root
   ```

   Windows pide confirmación: comprobar que la huella es `51029834CFE205F75CB31806BF9673AB049E855A` y aceptar.
3. Si el navegador dice que **no encuentra `techconnect.ryc`** (`ERR_NAME_NOT_RESOLVED`), algo está impidiendo usar el DNS de la VPN:
   - **Tailscale** con su DNS activado: `tailscale set --accept-dns=false` mientras se trabaja con el hospital.
   - **DNS seguro del navegador**: desactivarlo en Chrome/Edge (*Configuración → Privacidad y seguridad → Seguridad*), o en Firefox añadir `ryc` a `network.trr.excluded-domains`.
   - Como último recurso, añadir `10.196.58.23 techconnect.ryc` al fichero `hosts` (como administrador).

   Para comprobarlo: `Resolve-DnsName techconnect.ryc` debe devolver `10.196.58.23`.

**Si solo hay acceso SSH** (por ejemplo, una VPN que solo permite el puerto 22), se puede entrar por un túnel:

```powershell
ssh -N -L 8443:127.0.0.1:443 marcos@10.196.58.23
```

Con esa ventana abierta, entrar en `https://localhost:8443/` y aceptar el aviso del navegador (el certificado es para `techconnect.ryc`, no para `localhost`).

---

## 3. Conectarse al servidor

1. Conectar la VPN del hospital.
2. Desde PowerShell:

   ```powershell
   ssh marcos@10.196.58.23
   ```

3. Ir a la carpeta de la aplicación. **Casi todo se hace desde aquí:**

   ```bash
   cd /opt/techconnect
   ```

Ten en cuenta:

- Se entra sin contraseña porque el PC tiene una **clave SSH** autorizada. Para dar acceso a otra persona, añade su clave pública (una línea `ssh-ed25519 …`) al final de `/home/marcos/.ssh/authorized_keys`.
- Los comandos con `sudo` (cambios del sistema) piden la **contraseña de `marcos`**.
- Todos los comandos de Docker llevan `--env-file .env.docker`. **Ponlo siempre**: sin él, Compose no ve la configuración (ni el contenedor `tls`).
- Para salir: `exit`.

---

## 4. Tareas habituales

Todas desde `/opt/techconnect`:

| Quiero… | Comando |
| --- | --- |
| Ver si todo funciona | `docker compose --env-file .env.docker ps` (los 4 contenedores `Up`; `db`, `api` y `tls` además `healthy`) |
| Comprobar que la aplicación responde | `curl -sk https://127.0.0.1/api/health` → `{"status":"healthy"}` |
| Ver errores de la aplicación | `docker compose --env-file .env.docker logs --tail 100 api` |
| Ver los mensajes en directo | `docker compose --env-file .env.docker logs -f` (salir con `Ctrl+C`) |
| Reiniciar la aplicación | `docker compose --env-file .env.docker restart` |
| Aplicar un cambio en `.env.docker` | `docker compose --env-file .env.docker up -d` (`restart` **no** vuelve a leer el fichero) |
| Parar todo (sin perder datos) | `docker compose --env-file .env.docker down` |
| Arrancar todo | `docker compose --env-file .env.docker up -d` |
| Hacer una copia de seguridad ahora | `/opt/techconnect/backup.sh` |
| Ver las copias guardadas | `ls -lh /data/backups/techconnect` |
| Descargar una copia al PC | [Sección 6](#6-copias-de-seguridad) |
| Ver si las copias nocturnas fueron bien | `tail /var/log/techconnect-backup.log` (una línea `OK` por noche) |
| Ver el espacio en disco | `df -h / /data` y `docker system df` |

### Lo que NUNCA hay que hacer

- `docker compose down -v`: la `-v` **borra la base de datos entera**.
- `seed-db` o `packages/api/create_viewer.py`: cargan datos de prueba y crean usuarios con contraseñas conocidas (`admin@techconnect.local` / `techconnect-dev-password`, `viewer@techconnect.local` / `viewerpassword`). Si alguien los ejecuta por error, desactiva esos usuarios enseguida ([sección 5](#5-usuarios-de-la-aplicación)).
- Usar el fichero `techconnect.db` del repositorio: es una base de datos de desarrollo.
- Editar `.env.docker` sin guardar antes una copia (`cp -p .env.docker .env.docker.bak`), o cambiar en él `POSTGRES_PASSWORD` (Postgres solo la lee al crear la base de datos; la API dejaría de conectar).

---

## 5. Usuarios de la aplicación

Hay dos tipos de usuario:

| Tipo | Puede |
| --- | --- |
| **Consulta** | Ver todos los datos. No puede cambiar nada |
| **Administrador** | Además, crear, editar y borrar registros, e importar y exportar Excel/ZIP (*Admin → Transferencia de datos*) |

La aplicación no tiene pantalla para gestionar usuarios ni opción de "he olvidado mi contraseña": todo se hace con los comandos de esta sección, desde `/opt/techconnect`. Cada comando va preguntando los datos uno a uno.

Buenas prácticas:

- Una cuenta por persona; nunca cuentas compartidas.
- La aplicación no exige contraseñas mínimas: usa contraseñas generadas de **12 caracteres o más**.
- Envía la contraseña por un canal distinto al del usuario (por ejemplo, el usuario por correo y la contraseña por teléfono).
- **Desactiva, no borres**: no hay comando para borrar, y una cuenta desactivada se puede recuperar.
- La aplicación guarda la fecha del **último acceso** de cada usuario, pero no quién creó o modificó cada registro.

**Crear un usuario** (pide email, nombre, si es administrador y la contraseña, que no se ve al escribirla):

```bash
docker compose --env-file .env.docker exec -it api python -c '
import getpass
from sqlmodel import Session, select
from app.core.database import get_engine
from app.core.security import hash_password, normalize_email
from models import AuthUser
email = normalize_email(input("Email: "))
nombre = input("Nombre completo: ")
admin = input("¿Administrador? (s/N): ").strip().lower() == "s"
pwd = getpass.getpass("Contraseña: ")
with Session(get_engine()) as s:
    if s.exec(select(AuthUser).where(AuthUser.email == email)).first():
        raise SystemExit(f"Ya existe un usuario con email {email}")
    s.add(AuthUser(email=email, password_hash=hash_password(pwd), full_name=nombre, is_active=True, is_admin=admin))
    s.commit()
print("Usuario creado:", email)
'
```

**Cambiar la contraseña de un usuario** (por ejemplo, si la ha olvidado):

```bash
docker compose --env-file .env.docker exec -it api python -c '
import getpass
from sqlmodel import Session, select
from app.core.database import get_engine
from app.core.security import hash_password, normalize_email
from models import AuthUser
email = normalize_email(input("Email: "))
with Session(get_engine()) as s:
    user = s.exec(select(AuthUser).where(AuthUser.email == email)).first()
    if user is None:
        raise SystemExit(f"No existe {email}")
    user.password_hash = hash_password(getpass.getpass("Nueva contraseña: "))
    s.add(user)
    s.commit()
print("Contraseña actualizada:", email)
'
```

**Ver todos los usuarios** (tipo, si está activo y último acceso; no cambia nada):

```bash
docker compose --env-file .env.docker exec -T api python -c '
from sqlmodel import Session, select
from app.core.database import get_engine
from models import AuthUser
with Session(get_engine()) as s:
    users = s.exec(select(AuthUser).order_by(AuthUser.email)).all()
    print("%-35s %-28s %-14s %-9s %s" % ("EMAIL", "NOMBRE", "TIPO", "ESTADO", "ULTIMO ACCESO (UTC)"))
    for u in users:
        print("%-35s %-28s %-14s %-9s %s" % (
            u.email, (u.full_name or "")[:28],
            "administrador" if u.is_admin else "consulta",
            "activo" if u.is_active else "INACTIVO",
            u.last_login_at.strftime("%Y-%m-%d %H:%M") if u.last_login_at else "nunca"))
    print("Total:", len(users))
'
```

**Dar de baja, reactivar o cambiar el tipo de un usuario** (pide el email y luego, para cada dato, `s`, `n` o Enter para dejarlo como está):

```bash
docker compose --env-file .env.docker exec -it api python -c '
from sqlmodel import Session, delete, select
from app.core.database import get_engine
from app.core.security import normalize_email
from models import AuthSession, AuthUser
email = normalize_email(input("Email: "))
with Session(get_engine()) as s:
    user = s.exec(select(AuthUser).where(AuthUser.email == email)).first()
    if user is None:
        raise SystemExit(f"No existe {email}")
    print("Ahora:", "activo" if user.is_active else "INACTIVO", "/", "administrador" if user.is_admin else "consulta")
    activo = input("¿Activo? (s/n, Enter = no cambiar): ").strip().lower()
    admin = input("¿Administrador? (s/n, Enter = no cambiar): ").strip().lower()
    if activo in ("s", "n"):
        user.is_active = activo == "s"
    if admin in ("s", "n"):
        user.is_admin = admin == "s"
    if not user.is_active:
        s.exec(delete(AuthSession).where(AuthSession.user_id == user.id))
    s.add(user)
    s.commit()
    print("Guardado:", email, "->", "activo" if user.is_active else "INACTIVO", "/", "administrador" if user.is_admin else "consulta")
'
```

- Al desactivar a alguien **se cierran también sus sesiones abiertas**: deja de poder usar la aplicación en ese momento.
- El cambio de tipo se aplica en la siguiente acción del usuario, sin que tenga que volver a entrar.

### La cuenta de administrador inicial

`admin@techconnect.local` se creó en la instalación a partir de `AUTH_BOOTSTRAP_EMAIL` y `AUTH_BOOTSTRAP_PASSWORD` de `.env.docker`. Mientras esas dos variables sigan en el fichero, en cada arranque de la API esa cuenta se vuelve a activar y a hacer administradora (la contraseña no se toca).

Cuando haya cuentas individuales de administrador:

1. Guarda la contraseña de `admin@techconnect.local` en el gestor de contraseñas.
2. Borra la línea `AUTH_BOOTSTRAP_PASSWORD=…` de `.env.docker`.
3. Aplica el cambio: `docker compose --env-file .env.docker up -d api`.

A partir de ahí la cuenta se gestiona como cualquier otra (se puede desactivar).

---

## 6. Copias de seguridad

Cada noche a las **02:30** el script `/opt/techconnect/backup.sh` (programado en el `crontab` de `marcos`) guarda una copia completa de la base de datos en `/data/backups/techconnect`, con el nombre `techconnect_AAAA-MM-DD_HHMM.dump`. Se conservan **30 días** y cada copia deja una línea `OK` en `/var/log/techconnect-backup.log`. Las copias contienen datos de pacientes: solo `marcos` puede leerlas.

Ahora mismo las copias solo están en el propio servidor (en el disco de datos). La copia fuera del servidor está [pendiente](#11-pendiente).

**Comprobar que se están haciendo:**

```bash
tail -5 /var/log/techconnect-backup.log
ls -lh /data/backups/techconnect | tail -5
```

**Descargar una copia a tu ordenador.** Con la VPN conectada, desde PowerShell en tu PC (no dentro del servidor). Para ver las copias disponibles (las más recientes, al final):

```powershell
ssh marcos@10.196.58.23 "ls -lh /data/backups/techconnect | tail -5"
```

Para descargar una concreta a la carpeta de Descargas (cambia el nombre por el del fichero):

```powershell
scp marcos@10.196.58.23:/data/backups/techconnect/techconnect_AAAA-MM-DD_HHMM.dump "$env:USERPROFILE\Downloads\"
```

O directamente la más reciente:

```powershell
$f = ssh marcos@10.196.58.23 "ls -t /data/backups/techconnect/techconnect_*.dump | head -1"; scp "marcos@10.196.58.23:$f" "$env:USERPROFILE\Downloads\"
```

- El fichero es una copia de PostgreSQL (`.dump`): no se abre con un editor ni con Excel, se restaura con `pg_restore`. Para ver los datos en Excel es más fácil descargarlos desde *Admin → Transferencia de datos*.
- **Contiene datos de pacientes**: guárdalo solo en un disco cifrado (por ejemplo, con BitLocker), no lo subas a la nube ni lo envíes por correo, y bórralo cuando ya no haga falta. No sustituye a la copia fuera del servidor que está [pendiente](#11-pendiente).

**Probar que una copia se puede recuperar**, sin tocar producción: se restaura en una base temporal, se compara con la real y se borra. Conviene hacerlo de vez en cuando (la última prueba fue el 2026-11-19).

```bash
cd /opt/techconnect
LAST=$(ls -t /data/backups/techconnect/techconnect_*.dump | head -1)
DB="docker compose --env-file .env.docker exec -T db"

$DB sh -c 'createdb -U "$POSTGRES_USER" restore_test' </dev/null
$DB sh -c 'pg_restore -U "$POSTGRES_USER" -d restore_test --no-owner' < "$LAST"

# Cada par de líneas debe coincidir (temporal / producción)
for d in restore_test techconnect; do
  $DB sh -c "psql -U \"\$POSTGRES_USER\" -d $d -tAc \"select count(*) from information_schema.tables where table_schema = 'public'\"" </dev/null
done
for d in restore_test techconnect; do
  $DB sh -c "psql -U \"\$POSTGRES_USER\" -d $d -tAc 'select count(*) from patient'" </dev/null
done

$DB sh -c 'dropdb -U "$POSTGRES_USER" restore_test' </dev/null
```

**Recuperar una copia sobre producción.** Solo si se han perdido o estropeado datos: **sustituye todo** lo que hay en la base de datos por el contenido de la copia, así que se pierde lo hecho después de esa copia. Haz antes una copia del estado actual (`/opt/techconnect/backup.sh`).

```bash
cd /opt/techconnect
docker compose --env-file .env.docker stop web api
docker compose --env-file .env.docker exec -T db \
  sh -c 'pg_restore -U "$POSTGRES_USER" -d "$POSTGRES_DB" --clean --if-exists --no-owner' \
  < /data/backups/techconnect/techconnect_AAAA-MM-DD_HHMM.dump
docker compose --env-file .env.docker start api web
```

Como complemento, un administrador puede descargar todos los datos en Excel o CSV desde *Admin → Transferencia de datos*.

> `docker compose exec -T` lee la entrada del teclado. Dentro de scripts, añade `</dev/null` a cada `exec` que no reciba un fichero; si no, se come el resto del script.

---

## 7. Actualizar a una versión nueva

En el servidor no hay `git` ni acceso a GitHub: el código se empaqueta en el PC y se copia por SSH. Cada versión es un **tag de git** (`v1.1.0`, `v1.2.0`…).

**Antes de empezar:**

- Avisa a los usuarios: habrá unos minutos sin servicio. Mejor fuera del horario de trabajo.
- Mira si la versión nueva cambia la base de datos ([abajo](#cambios-en-la-base-de-datos)).

**1. En el PC**, desde el repositorio (cambia `v1.2.0` por la versión nueva):

```powershell
git -c core.autocrlf=false archive --format=tar.gz --prefix=techconnect/ -o techconnect-v1.2.0.tar.gz v1.2.0
scp techconnect-v1.2.0.tar.gz marcos@10.196.58.23:/tmp/
```

`core.autocrlf=false` es necesario en Windows: sin él, los ficheros llegan con finales de línea de Windows y fallan en el servidor.

**2. En el servidor** (cambia `v1.1.0` por la versión que hay ahora, `cat /opt/techconnect/VERSION`):

```bash
/opt/techconnect/backup.sh                              # copia de seguridad justo antes

cd /opt
sudo mv techconnect techconnect-v1.1.0                  # se guarda la versión actual para poder volver
sudo tar xzf /tmp/techconnect-v1.2.0.tar.gz -C /opt
sudo cp -p techconnect-v1.1.0/.env.docker techconnect/  # configuración y contraseñas
sudo cp -p techconnect-v1.1.0/backup.sh techconnect/    # script de copias
echo v1.2.0 | sudo tee techconnect/VERSION
sudo chown -R marcos:marcos /opt/techconnect

cd /opt/techconnect
docker compose --env-file .env.docker up -d --build --force-recreate
docker compose --env-file .env.docker ps
```

- La carpeta nueva se tiene que llamar `techconnect`: así Docker usa la misma base de datos.
- `--force-recreate` es necesario para que todos los contenedores (también `tls`) usen la carpeta nueva.
- La construcción tarda varios minutos (sobre todo la parte web).

**3. Comprobar**, desde un ordenador del hospital: la web carga, se puede entrar, se ven los datos y funciona *Admin → Transferencia de datos*.

**4. Limpiar** cuando todo lleve unos días bien: `sudo rm -rf /opt/techconnect-v1.1.0` y `docker image prune`.

Anota la actualización en el [historial](#12-historial).

### Cambios en la base de datos

La aplicación crea las tablas nuevas al arrancar, pero **no modifica las que ya existen**. Si una versión cambia columnas de una tabla existente, hay que aplicar el cambio a mano o la aplicación dará errores. Para saberlo, en el PC:

```powershell
git diff v1.1.0 v1.2.0 -- packages/schemas/models/
```

Si hay cambios, se prepara un fichero SQL y se aplica después de la copia de seguridad y antes del `up -d`:

```bash
docker compose --env-file .env.docker exec -T db \
  sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -v ON_ERROR_STOP=1' < cambios.sql
```

### Volver a la versión anterior

```bash
cd /opt
sudo mv techconnect techconnect-v1.2.0-fallida
sudo mv techconnect-v1.1.0 techconnect
cd /opt/techconnect
docker compose --env-file .env.docker up -d --build --force-recreate
```

Si la versión nueva había cambiado la base de datos, recupera además la copia hecha justo antes de actualizar ([sección 6](#6-copias-de-seguridad)).

---

## 8. Certificado HTTPS

| Dato | Valor |
| --- | --- |
| Ficheros en uso | `/etc/techconnect/tls/techconnect.crt` y `techconnect.key` (solo `root`) |
| Emitido por | CA-RYC (`HRyC Servicio de Informatica CA`), la CA interna de Sistemas del hospital |
| Para | `techconnect.ryc` y la IP `10.196.58.23` |
| Caduca | 2036-11-22, pero **la CA caduca el 2032-06-26**: hay que renovarlo antes de esa fecha |
| Otros ficheros en la carpeta | `techconnect-ryc.{crt,key,csr}` (originales de la petición), `ca-ryc.crt` (certificado de la CA) y `techconnect.{crt,key}.autofirmado` (el certificado provisional anterior) |

**Renovarlo** (o sustituirlo):

1. Generar en el servidor una clave y una petición nuevas (la clave no sale del servidor). Sistemas pide exactamente este *Subject* y clave de 2048 bits o más:

   ```bash
   cd /etc/techconnect/tls
   sudo openssl req -new -newkey rsa:2048 -nodes -sha256 \
     -keyout techconnect-nuevo.key -out techconnect-nuevo.csr \
     -subj "/C=ES/ST=Madrid/L=Madrid/O=IN2AI/OU=ryc/CN=techconnect.ryc" \
     -addext "subjectAltName=DNS:techconnect.ryc"
   sudo chmod 600 techconnect-nuevo.key
   sudo cat techconnect-nuevo.csr
   ```

2. Enviar el `.csr` a Sistemas. Devuelven el certificado firmado.
3. Copiarlo al servidor como `/etc/techconnect/tls/techconnect-nuevo.crt` y comprobar que lo firma la CA y que corresponde a la clave:

   ```bash
   cd /etc/techconnect/tls
   sudo openssl verify -CAfile ca-ryc.crt techconnect-nuevo.crt
   [ "$(sudo openssl x509 -in techconnect-nuevo.crt -noout -pubkey)" = "$(sudo openssl pkey -in techconnect-nuevo.key -pubout)" ] && echo COINCIDEN
   ```

4. Guardar el actual e instalar el nuevo:

   ```bash
   sudo cp -p techconnect.crt techconnect.crt.anterior && sudo cp -p techconnect.key techconnect.key.anterior
   sudo install -m 644 techconnect-nuevo.crt techconnect.crt
   sudo install -m 600 techconnect-nuevo.key techconnect.key
   cd /opt/techconnect && docker compose --env-file .env.docker restart tls
   ```

5. Comprobar la fecha de caducidad nueva y entrar desde un ordenador del hospital:

   ```bash
   openssl s_client -connect 127.0.0.1:443 -servername techconnect.ryc </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -enddate
   ```

Si algo falla, volver a poner los ficheros `.anterior` y repetir el `restart tls`.

`curl` en Windows da el error `CERT_TRUST_REVOCATION_STATUS_UNKNOWN` con este certificado porque no publica lista de revocación: usa `curl --ssl-no-revoke`. A los navegadores no les afecta.

---

## 9. Problemas comunes

| Qué pasa | Causa probable | Qué hacer |
| --- | --- | --- |
| La web no carga desde el PC, pero en el servidor `curl -sk https://127.0.0.1/api/health` responde | VPN, DNS o firewall de red | Ver la [sección 2](#2-entrar-en-la-aplicación) (Tailscale, DNS seguro); si es desde un PC del hospital, avisar a Sistemas |
| `502 Bad Gateway` | `api` o `web` no están en marcha | `docker compose --env-file .env.docker ps` y `logs --tail 100 api` |
| Se entra, pero vuelve a pedir el login | Se está entrando por `http://` en lugar de `https://` | Entrar siempre por `https://techconnect.ryc/` |
| `api` se reinicia una y otra vez con `password authentication failed` | Se cambió `POSTGRES_PASSWORD` en `.env.docker` | Volver a la contraseña original (hay copia en la carpeta de la versión anterior) |
| `tls` no arranca o se reinicia | Falta el certificado o tiene otro nombre | `docker compose --env-file .env.docker logs tls`; deben existir `techconnect.crt` y `techconnect.key` en `/etc/techconnect/tls` |
| Parece que "han desaparecido" los datos tras actualizar | La carpeta nueva no se llama `techconnect` o se ejecutó `down -v` | `docker volume ls` debe mostrar `techconnect_postgres-data`; si no, recuperar la última copia |
| Falla la construcción con `403` y `X-Squid-Error: ERR_ACCESS_DENIED` | El proxy del hospital no permite ese dominio | Pedir a Sistemas que lo autorice ([anexo B](#anexo-b-montar-el-servidor-desde-cero)) |
| Falla la construcción con `failed to fetch anonymous token … auth.docker.io` | La sesión no tiene el proxy configurado | Cerrar la sesión SSH y volver a entrar (`/etc/profile.d/docker-proxy.sh` solo se carga al iniciar sesión) |
| La construcción de `web` se corta sin un error claro | Falta de memoria | Volver a intentarlo con el resto de contenedores parados, o pedir más RAM |
| Una importación de Excel/ZIP da error `413` | El fichero pasa de 50 MB | Dividir el fichero |

---

## 10. Seguridad

- Solo están abiertos los puertos 22 (SSH), 80 (redirige a HTTPS) y 443 (la web). La base de datos y la API no son accesibles desde la red.
- HTTPS con el certificado del hospital; las cookies de sesión solo viajan cifradas (`AUTH_COOKIE_SECURE=true`). La sesión caduca a las 8 horas.
- `.env.docker` solo lo puede leer `marcos` (permisos `600`) y nunca se sube a git.
- Las copias de seguridad solo las puede leer `marcos`.
- Nada de datos de prueba ni usuarios de prueba en producción.
- Cada versión instalada corresponde a un tag de git, con copia de seguridad antes de actualizar.

---

## 11. Pendiente

Depende de Sistemas:

- [ ] **Servidor de hora (NTP)** para `chronyd`, que está parado. Cuando lo den: en `/etc/chrony.conf` sustituir la línea `pool 2.rhel.pool.ntp.org iburst` por `server <ip-ntp> iburst`, y `sudo systemctl enable --now chronyd`; comprobar con `chronyc sources`.
- [ ] **Destino para una copia de seguridad fuera del servidor** (servidor SSH, NAS…). Cuando lo den, añadir al final de `backup.sh` la copia hacia ese destino.
- [ ] **Arreglar `dnf`** para que el servidor reciba parches de seguridad: usa un proxy (`172.22.201.205:8080`) que no responde y no llega a Red Hat (`subscription.rhsm.redhat.com` bloqueado). No afecta a la aplicación.

Seguridad (hacer cuanto antes):

- [ ] Cambiar la contraseña de `root`, que se compartió por correo.
- [ ] Crear cuentas individuales y retirar `AUTH_BOOTSTRAP_PASSWORD` de `.env.docker` ([sección 5](#la-cuenta-de-administrador-inicial)).
- [ ] Confirmar con el Delegado de Protección de Datos del hospital que el despliegue está autorizado (datos de salud).

Limpieza (cuando todo lleve unos días funcionando bien):

- [ ] Borrar la versión anterior: `sudo rm -rf /opt/techconnect-v1.0.0`.
- [ ] Borrar el certificado provisional: `sudo rm /etc/techconnect/tls/techconnect.{crt,key}.autofirmado`.

Recordatorios:

- [ ] Renovar el certificado HTTPS antes del **2032-06-26** ([sección 8](#8-certificado-https)).

---

## 12. Historial

| Fecha | Versión | Qué se hizo |
| --- | --- | --- |
| 2026-11-19 | `v1.0.0` | Preparación del servidor (usuario, disco de datos, proxy, logs, firewall), primera instalación, copias de seguridad programadas y recuperación probada |
| 2026-11-19 | `v1.0.0` | HTTPS con el contenedor `tls` y un certificado provisional autofirmado |
| 2026-11-19 | `v1.1.0` | Actualización con el procedimiento de la [sección 7](#7-actualizar-a-una-versión-nueva). Comprobado: HTTPS, login, datos intactos, copia de seguridad |
| 2026-11-20 | `v1.1.0` | Sistemas crea `techconnect.ryc` y confirma el acceso desde las redes del hospital. Petición de certificado (CSR) enviada |
| 2026-11-25 | `v1.1.0` | Instalado el certificado de CA-RYC |
| 2026-12-01 | `v1.1.0` | Sistemas abre los puertos 80 y 443 por la VPN de in2ai |
| 2026-12-18 | `v1.1.0` | Comandos para ver, desactivar y cambiar el tipo de usuarios, probados en el servidor |

Añade una fila en cada actualización, cambio de configuración o recuperación de una copia.

---

## Anexo A. Cómo está montado el servidor

Copias de los ficheros originales antes de tocarlos: `/root/pre-techconnect-backup/`.

| Qué | Dónde | Detalle |
| --- | --- | --- |
| Usuario de trabajo | `marcos` | Grupos `wheel` (sudo) y `docker`; entra con clave SSH |
| Disco de datos | `/dev/sdb` (100 GB, XFS, etiqueta `techdata`) montado en `/data` | Línea en `/etc/fstab`: `UUID=a6f767b8-6363-4267-bd63-fec176bed549 /data xfs defaults 0 0` |
| Datos de Docker en el disco de datos | `/etc/fstab` | `/data/docker` montado en `/var/lib/docker` (volúmenes, base de datos) y `/data/containerd` en `/var/lib/containerd` (imágenes) |
| Arranque ordenado | `/etc/systemd/system/{docker,containerd}.service.d/data-mounts.conf` | Docker no arranca hasta que el disco de datos está montado |
| Proxy de Docker | `/etc/systemd/system/{docker,containerd}.service.d/http-proxy.conf` | `HTTP_PROXY`/`HTTPS_PROXY=http://172.22.201.195:80`, `NO_PROXY=localhost,127.0.0.1,::1,10.196.58.0/25` |
| Proxy del comando `docker` | `/etc/profile.d/docker-proxy.sh` | Las mismas variables, para las sesiones de usuario |
| Proxy dentro de los contenedores al construir | `~/.docker/config.json` de `root` y de `marcos` | Mismo proxy, con `noProxy: localhost,127.0.0.1,db,api,web` (obligatorio, para que los contenedores se hablen entre sí sin proxy) |
| Logs de Docker limitados | `/etc/docker/daemon.json` | `json-file`, 20 MB × 5 ficheros por contenedor |
| Firewall | firewalld, zona `public` | Añadidos `http` y `https` |
| Certificado | `/etc/techconnect/tls/` | [Sección 8](#8-certificado-https) |
| Aplicación | `/opt/techconnect` | Código del tag instalado, `.env.docker`, `backup.sh`, `VERSION` |
| Copias de seguridad | `/data/backups/techconnect`, `crontab` de `marcos` (`30 2 * * *`), log en `/var/log/techconnect-backup.log` | [Sección 6](#6-copias-de-seguridad) |

Sin cambiar desde la entrega del servidor: SELinux desactivado, `dnf` sin funcionar y `chronyd` parado ([pendientes](#11-pendiente)). No se ha instalado ningún paquete del sistema.

Red: el servidor solo sale a Internet por el proxy de servicios `proxyserviciosjc.madrid.org` (`172.22.201.195`, puerto 80, sin usuario) y solo a estos dominios, autorizados por Sistemas: `registry-1.docker.io`, `auth.docker.io`, `production.cloudflare.docker.com`, `production.cloudfront.docker.com` (imágenes de Docker), `registry.npmjs.org` (parte web) y `pypi.org`, `files.pythonhosted.org` (API). GitHub y Google Fonts están bloqueados y no hacen falta. DNS: `techconnect.ryc` (alias de la aplicación), `hrcbiomodelos.ryc` e `in2aihrc01.ryc`, todos a `10.196.58.23`.

### Configuración (`/opt/techconnect/.env.docker`)

| Variable | Para qué |
| --- | --- |
| `COMPOSE_FILE=compose.yaml:compose.tls.yaml` | Activa el contenedor `tls` |
| `TECHCONNECT_TLS_DIR=/etc/techconnect/tls` | Carpeta del certificado |
| `TECHCONNECT_HTTP_PORT=8080` | Puerto interno del contenedor `web`, solo accesible desde el propio servidor |
| `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` | Base de datos. La contraseña solo se aplica al crearla: **no cambiarla** |
| `DATABASE_URL` | Conexión de la API a la base de datos, con la misma contraseña. Si faltara, la API usaría una base de datos temporal y **se perderían los datos** |
| `AUTH_BOOTSTRAP_EMAIL`, `AUTH_BOOTSTRAP_PASSWORD`, `AUTH_BOOTSTRAP_FULL_NAME` | Administrador inicial ([sección 5](#la-cuenta-de-administrador-inicial)) |
| `AUTH_COOKIE_SECURE=true` | La sesión solo funciona por HTTPS |
| `AUTH_SESSION_TTL_MINUTES=480` | La sesión caduca a las 8 horas |

---

## Anexo B. Montar el servidor desde cero

Solo hace falta si se pierde el servidor o se monta otro igual. Son los pasos que se siguieron en noviembre de 2026; los detalles de cada pieza están en el [anexo A](#anexo-a-cómo-está-montado-el-servidor). Requisitos: Linux x86_64 con Docker 24 o posterior y Docker Compose v2, al menos 2 vCPU y 4 GB de RAM, disco de datos aparte y los dominios del proxy autorizados.

**1. Usuario de trabajo** (como `root`):

```bash
useradd -m -G wheel,docker -c "Nombre Apellido" marcos
passwd marcos
install -d -m 700 -o marcos -g marcos /home/marcos/.ssh
install -m 600 -o marcos -g marcos /root/.ssh/authorized_keys /home/marcos/.ssh/authorized_keys
```

El resto se hace como `marcos`.

**2. Disco de datos.** Comprueba antes con `lsblk -f` que `/dev/sdb` está vacío: `mkfs` borra su contenido.

```bash
sudo systemctl stop docker docker.socket containerd
sudo mkfs.xfs -L techdata /dev/sdb
sudo mkdir -p /data
echo "UUID=$(sudo blkid -s UUID -o value /dev/sdb) /data xfs defaults 0 0" | sudo tee -a /etc/fstab
sudo systemctl daemon-reload && sudo mount /data

sudo mkdir -p /data/docker /data/containerd
sudo cp -a /var/lib/docker/. /data/docker/
sudo cp -a /var/lib/containerd/. /data/containerd/
sudo rm -rf /var/lib/docker/* /var/lib/containerd/*
echo "/data/docker     /var/lib/docker     none bind 0 0" | sudo tee -a /etc/fstab
echo "/data/containerd /var/lib/containerd none bind 0 0" | sudo tee -a /etc/fstab
sudo systemctl daemon-reload && sudo mount -a
sudo findmnt --verify

for s in docker containerd; do
  sudo mkdir -p /etc/systemd/system/$s.service.d
  printf '[Unit]\nRequiresMountsFor=/var/lib/docker /var/lib/containerd\n' \
    | sudo tee /etc/systemd/system/$s.service.d/data-mounts.conf >/dev/null
done
sudo systemctl daemon-reload && sudo systemctl start containerd docker
```

**3. Logs de Docker limitados.** Añade a `/etc/docker/daemon.json` (sin borrar lo que ya tenga) `"log-driver": "json-file", "log-opts": { "max-size": "20m", "max-file": "5" }`, comprueba que sigue siendo válido con `python3 -m json.tool /etc/docker/daemon.json` y reinicia con `sudo systemctl restart docker`.

**4. Proxy.** Hacen falta las tres piezas: si falta una, la construcción falla.

```bash
P=http://172.22.201.195:80
N=localhost,127.0.0.1,::1,10.196.58.0/25
for s in docker containerd; do
  sudo mkdir -p /etc/systemd/system/$s.service.d
  printf '[Service]\nEnvironment="HTTP_PROXY=%s"\nEnvironment="HTTPS_PROXY=%s"\nEnvironment="NO_PROXY=%s"\n' $P $P $N \
    | sudo tee /etc/systemd/system/$s.service.d/http-proxy.conf >/dev/null
done
sudo systemctl daemon-reload && sudo systemctl restart containerd docker

printf 'export HTTP_PROXY=%s\nexport HTTPS_PROXY=%s\nexport NO_PROXY=%s\n' $P $P $N \
  | sudo tee /etc/profile.d/docker-proxy.sh >/dev/null

mkdir -p ~/.docker
cat > ~/.docker/config.json <<EOF
{ "proxies": { "default": { "httpProxy": "$P", "httpsProxy": "$P", "noProxy": "localhost,127.0.0.1,db,api,web" } } }
EOF
```

Cierra la sesión SSH y vuelve a entrar.

**5. Código** (en el PC y después en el servidor, como en la [sección 7](#7-actualizar-a-una-versión-nueva), pero sin versión anterior):

```bash
sudo tar xzf /tmp/techconnect-v1.1.0.tar.gz -C /opt
echo v1.1.0 | sudo tee /opt/techconnect/VERSION
sudo chown -R marcos:marcos /opt/techconnect
```

**6. Configuración.** Crea `.env.docker` a partir de la plantilla y rellénalo con las variables del [anexo A](#configuración-opttechconnectenvdocker):

```bash
cd /opt/techconnect
cp .env.docker.example .env.docker && chmod 600 .env.docker
openssl rand -hex 24      # contraseña de PostgreSQL (en hexadecimal: va dentro de DATABASE_URL)
openssl rand -base64 18   # contraseña inicial del administrador
```

**7. Certificado.** Coloca `techconnect.crt` (644) y `techconnect.key` (600) en `/etc/techconnect/tls/` ([sección 8](#8-certificado-https)). Mientras llega el del hospital, sirve uno provisional:

```bash
sudo install -d -m 755 /etc/techconnect/tls && cd /etc/techconnect/tls
sudo openssl req -x509 -newkey rsa:2048 -nodes -days 365 \
  -subj "/CN=HRCBIOMODELOS" -addext "subjectAltName=IP:10.196.58.23,DNS:HRCBIOMODELOS" \
  -keyout techconnect.key -out techconnect.crt
sudo chmod 600 techconnect.key && sudo chmod 644 techconnect.crt
```

**8. Construir y arrancar:**

```bash
cd /opt/techconnect
docker compose --env-file .env.docker up -d --build
docker compose --env-file .env.docker ps
curl -sk https://127.0.0.1/api/health
```

**9. Firewall:**

```bash
sudo firewall-cmd --permanent --add-service=https --add-service=http && sudo firewall-cmd --reload
```

**10. Copias de seguridad.** Crea `/opt/techconnect/backup.sh`:

```bash
#!/usr/bin/env bash
# Volcado diario de PostgreSQL de TechConnect
set -euo pipefail
umask 077   # los volcados contienen datos de pacientes: solo legibles por su propietario

cd /opt/techconnect
DEST=/data/backups/techconnect
RETENTION_DAYS=30
STAMP=$(date +%F_%H%M)

mkdir -p "$DEST"
docker compose --env-file .env.docker exec -T db \
  sh -c 'pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" -Fc' \
  > "$DEST/techconnect_$STAMP.dump"

# Un volcado vacío o muy pequeño indica un error
test "$(stat -c %s "$DEST/techconnect_$STAMP.dump")" -gt 1024

find "$DEST" -name 'techconnect_*.dump' -mtime +"$RETENTION_DAYS" -delete
echo "$(date -Is) OK $DEST/techconnect_$STAMP.dump"

# Copia fuera del servidor (adaptar al destino que indique Sistemas):
# rsync -a "$DEST/" backup@nas.hospital.local:/backups/techconnect/
```

Prepara la carpeta y el log (si el log no existe antes, el `cron` falla sin avisar), pruébalo y prográmalo:

```bash
chmod 700 /opt/techconnect/backup.sh
sudo install -d -m 700 -o marcos -g marcos /data/backups/techconnect
sudo install -m 600 -o marcos -g marcos /dev/null /var/log/techconnect-backup.log
/opt/techconnect/backup.sh | tee -a /var/log/techconnect-backup.log
crontab -e   # añadir: 30 2 * * * /opt/techconnect/backup.sh >> /var/log/techconnect-backup.log 2>&1
```

**11. Comprobar:**

- La web carga por `https://` y `http://` redirige a `https://`.
- Se puede entrar con el administrador inicial y, al recargar, la sesión se mantiene.
- Se pueden crear y ver registros, y funciona *Admin → Transferencia de datos*.
- Desde otro equipo, los puertos 8080, 8000 y 5432 **no** responden.
- Tras `sudo reboot`, todo vuelve a arrancar solo.
- Una copia de seguridad se puede recuperar ([sección 6](#6-copias-de-seguridad)).
