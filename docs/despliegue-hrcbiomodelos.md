# Registro del despliegue: HRCBIOMODELOS (Hospital Ramón y Cajal)

Estado real del servidor de producción de TechConnect y de todo lo que se ha cambiado en él. El procedimiento general está en [despliegue-produccion-hospital.md](despliegue-produccion-hospital.md); este documento recoge **qué se hizo aquí y con qué valores**.

> Aquí no hay contraseñas ni secretos. Las credenciales de la aplicación están en `/opt/techconnect/.env.docker` (permisos `600`, solo `marcos`) y deben guardarse en el gestor de contraseñas.

Última actualización: 2026-12-01 (v1.1.0; acceso HTTPS por la VPN abierto).

---

## 1. Datos del servidor y del despliegue

| Dato | Valor |
| --- | --- |
| Servidor | `HRCBIOMODELOS`, RHEL 9.7 (Plow), 2 vCPU, 3,6 GB RAM, 4 GB swap |
| IP | `10.196.58.23` (interfaz `ens192`, red `10.196.58.0/25`) |
| Acceso | SSH desde las IP del hospital o por la VPN del hospital |
| Usuario de trabajo | `marcos` (grupos `wheel` y `docker`), acceso por clave SSH |
| Discos | `/dev/sda` 50 GB (sistema) · `/dev/sdb` 100 GB (datos, montado en `/data`) |
| Proxy de salida | `proxyserviciosjc.madrid.org` (`172.22.201.195`), puerto 80, sin autenticación |
| Docker | Engine 29.10.0 · Compose 5.7.2 · containerd 2.4.2 (almacén de imágenes de containerd) |
| Versión desplegada | `v1.1.0` (`/opt/techconnect/VERSION`) |
| Fecha del despliegue | 2026-11-19 |
| URL de la aplicación | `https://techconnect.ryc/` (certificado de CA-RYC, de confianza en los puestos corporativos del hospital). Accesible desde las redes de usuarios del hospital y desde la VPN dinámica (TCP 22, 80 y 443). Fuera de los puestos corporativos hay que importar el certificado de CA-RYC como raíz de confianza y que el navegador use el DNS de la VPN (sin DNS seguro/DoH para `.ryc`) |
| Nombres DNS (servidores `.ryc` de Sistemas) | `hrcbiomodelos.ryc` (registro A → `10.196.58.23`), `in2aihrc01.ryc` (alias para Sistemas), `techconnect.ryc` (alias funcional de la aplicación, CNAME). Búsqueda DNS del servidor: `salud.madrid.org`; servidores `10.128.66.28`, `10.128.4.45` |
| Ubicación de los backups | `/data/backups/techconnect` (en el propio servidor; copia externa pendiente) |
| Contacto de Sistemas | Informática GAE Ramón y Cajal Área 4 |
| Contacto técnico de in2ai | Marcos Javier Magni Mattoni |

### Dominios autorizados en el proxy

Pedidos a Sistemas y comprobados desde el servidor:

`registry-1.docker.io`, `auth.docker.io`, `production.cloudflare.docker.com`, `production.cloudfront.docker.com`, `registry.npmjs.org`, `pypi.org`, `files.pythonhosted.org`.

Bloqueados (no hacen falta): `github.com`, `ghcr.io`, `pkg-containers.githubusercontent.com`, `fonts.googleapis.com`, `fonts.gstatic.com`. `download.docker.com` sí responde.

---

## 2. Cambios hechos en el sistema

Copias de los ficheros originales antes de tocarlos: `/root/pre-techconnect-backup/` (`fstab.*`, `daemon.json.*` y la lista de imágenes previa).

| Qué | Dónde | Detalle |
| --- | --- | --- |
| Usuario | `marcos` | `useradd -m -G wheel,docker`; `~/.ssh/authorized_keys` copiado de `root` |
| Disco de datos | `/dev/sdb` → `/data` (XFS, etiqueta `techdata`) | En `/etc/fstab`: `UUID=a6f767b8-6363-4267-bd63-fec176bed549 /data xfs defaults 0 0` |
| Datos de Docker en el disco de datos | `/etc/fstab` | Bind mounts `/data/docker → /var/lib/docker` y `/data/containerd → /var/lib/containerd` |
| Arranque ordenado | `/etc/systemd/system/{docker,containerd}.service.d/data-mounts.conf` | `RequiresMountsFor=/var/lib/docker /var/lib/containerd` |
| Proxy de los demonios | `/etc/systemd/system/{docker,containerd}.service.d/http-proxy.conf` | `HTTP_PROXY`/`HTTPS_PROXY=http://172.22.201.195:80`, `NO_PROXY=localhost,127.0.0.1,::1,10.196.58.0/25` |
| Proxy del cliente `docker` | `/etc/profile.d/docker-proxy.sh` | Mismas variables; solo se carga en sesiones interactivas |
| Proxy dentro de los contenedores de build | `~/.docker/config.json` de `root` y de `marcos` | `noProxy: localhost,127.0.0.1,db,api,web` |
| `daemon.json` | `/etc/docker/daemon.json` | Ya tenía `proxies` (configurado antes de este despliegue); se añadió rotación de logs `json-file`, `20m` × 5 |
| Firewall | firewalld, zona `public` | Añadidos `http` y `https` (había `ssh`, `cockpit`, `dhcpv6-client`) |
| Certificado TLS | `/etc/techconnect/tls/` (`techconnect.crt` `644`, `techconnect.key` `600`, `root`) | Emitido por **CA-RYC** (`HRyC Servicio de Informatica CA`, la CA interna de Sistemas) el 2026-11-25, número de serie `40`. Subject `C=ES, ST=Madrid, L=Madrid, O=IN2AI, OU=ryc, CN=techconnect.ryc`; SAN `DNS:techconnect.ryc`, `IP:10.196.58.23`. Válido hasta 2036-11-22, pero **la CA caduca el 2032-06-26**: renovar antes de esa fecha. Sin intermedias (CA-RYC firma directamente) |
| Copias del certificado | `/etc/techconnect/tls/` | `techconnect-ryc.{crt,key,csr}` (originales de la petición), `ca-ryc.crt` (certificado público de CA-RYC, SHA-256 `DD:C7:85:CA:…:7E:FA`, para verificar con `openssl verify -CAfile ca-ryc.crt techconnect.crt`) y `techconnect.{crt,key}.autofirmado` (el temporal anterior) |

Estado de partida que **no** se ha cambiado: SELinux desactivado; `/etc/dnf/dnf.conf` usa otro proxy (`172.22.201.205:8080`) que no responde, `subscription-manager` no llega a Red Hat (403 del proxy) y por tanto `dnf` no funciona (ver pendientes); `chronyd` parado y apuntando a `2.rhel.pool.ntp.org`, que no es accesible.

No se ha instalado ningún paquete del sistema: HTTPS lo hace un contenedor Nginx ([guía, opción 6A](despliegue-produccion-hospital.md#6a-nginx-dentro-de-docker-recomendada)).

---

## 3. Aplicación

| Qué | Valor |
| --- | --- |
| Código | `/opt/techconnect` (copiado con `git -c core.autocrlf=false archive` del tag `v1.1.0`; en el servidor no hay `git`) |
| Versión anterior (rollback) | `/opt/techconnect-v1.0.0` (incluye una copia de `.env.docker`; borrar cuando ya no haga falta volver atrás) |
| Configuración | `/opt/techconnect/.env.docker` (`600`, `marcos`), con `COMPOSE_FILE=compose.yaml:compose.tls.yaml` y `TECHCONNECT_TLS_DIR=/etc/techconnect/tls` |
| Proyecto de Compose | `techconnect` → contenedores `techconnect-{db,api,web,tls}-1`, volumen `techconnect_postgres-data` |
| Puertos publicados | `tls`: `0.0.0.0:80` (redirige a HTTPS) y `0.0.0.0:443`. `web`: solo `127.0.0.1:8080`. 8000 y 5432 no están expuestos |
| Administrador inicial | `admin@techconnect.local` (contraseña en `AUTH_BOOTSTRAP_PASSWORD` de `.env.docker`) |
| `AUTH_COOKIE_SECURE` | `true` (HTTPS activo) |
| `AUTH_SESSION_TTL_MINUTES` | `480` (8 h) |

Comprobado: los cuatro contenedores sanos; `http://` redirige a `https://`; `/` redirige a `/es/` o `/en/`; `/api/health` responde por HTTPS; login del administrador correcto con cookie `Secure`; la web sigue llegando a la API después de recrear el contenedor `api`.

### Cómo entrar

`https://techconnect.ryc/` desde la red del hospital o con la VPN conectada.

En un equipo que no sea corporativo del hospital:

- Importar `ca_ryc-public_cert-2.pem` (certificado de CA-RYC; huella SHA-1 `51029834CFE205F75CB31806BF9673AB049E855A`) en *Entidades de certificación raíz de confianza* del usuario.
- Si el navegador da `ERR_NAME_NOT_RESOLVED` aunque `nslookup techconnect.ryc` funcione, es el DNS seguro (DoH) del navegador: desactivarlo en Chrome/Edge, o en Firefox añadir `ryc` a `network.trr.excluded-domains`.
- `curl` en Windows (Schannel) falla con `CERT_TRUST_REVOCATION_STATUS_UNKNOWN` porque el certificado no publica CRL: usar `--ssl-no-revoke`. Los navegadores no se ven afectados.

Alternativa sin VPN ampliada: `ssh -N -L 8443:127.0.0.1:443 marcos@10.196.58.23` y `https://localhost:8443/` (con aviso de nombre).

---

## 4. Backups

| Qué | Valor |
| --- | --- |
| Script | `/opt/techconnect/backup.sh` (`700`, `marcos`), igual al de la [sección 8 de la guía](despliegue-produccion-hospital.md#8-copias-de-seguridad) |
| Destino | `/data/backups/techconnect` (`700`); volcados `techconnect_AAAA-MM-DD_HHMM.dump` con permisos `600` |
| Retención | 30 días |
| Programación | crontab de `marcos`: `30 2 * * *` |
| Log | `/var/log/techconnect-backup.log` (`600`, `marcos`); una línea `OK` por volcado |
| Copia fuera del servidor | **Pendiente**: falta el destino de Sistemas |
| Prueba de restauración | 2026-11-19: volcado restaurado en una base temporal, mismas 21 tablas y mismos usuarios que producción |

---

## 5. Historial

| Fecha | Versión | Qué se hizo |
| --- | --- | --- |
| 2026-11-19 | `v1.0.0` | Preparación del servidor (usuario, disco de datos, proxy, logs, firewall), primer despliegue, backups programados y restauración probada |
| 2026-11-19 | `v1.0.0` + HTTPS | Prueba del contenedor `tls` (Nginx con HTTPS) con certificado temporal autofirmado copiando los ficheros a mano; `AUTH_COOKIE_SECURE=true` |
| 2026-11-19 | `v1.1.0` | Actualización con el procedimiento de la guía (sección 9, sin git): backup previo, código nuevo con finales LF, `.env.docker` y `backup.sh` conservados, `up -d --build` y `tls` recreado. Verificado: HTTPS, login, datos intactos, backup |
| 2026-11-20 | `v1.1.0` | Sistemas confirma DNS (`techconnect.ryc`) y acceso abierto desde las redes de usuarios. Generadas en el servidor la clave y la CSR para CA-RYC |
| 2026-11-25 | `v1.1.0` | Instalado el certificado firmado por CA-RYC (verificado contra la CA y contra la clave) y reiniciado `tls`. Comprobado desde el servidor: `https://techconnect.ryc/` y `/api/health` con verificación TLS correcta, `http://` redirige a `https://` |
| 2026-12-01 | `v1.1.0` | Sistemas amplía la VPN dinámica a TCP 80 y 443. Comprobado desde la VPN: `http://` redirige a `https://`, `/es/` y `/api/health` responden 200 con el certificado de CA-RYC |

Añade una fila en cada actualización, cambio de configuración o restauración.

---

## 6. Pendiente

Bloqueado por Sistemas:

- [x] **Nombre DNS interno**: `techconnect.ryc` (2026-11-20).
- [x] **Acceso desde las redes de usuarios del hospital**: ya permitido por defecto en los firewalls perimetrales.
- [x] **Certificado TLS de CA-RYC**: instalado el 2026-11-25.
- [x] **Acceso por la VPN a 443 y 80**: ampliado el Grupo de Acceso Remoto (GAR) tras el formulario (Anexos I y IV); comprobado el 2026-12-01.
- [ ] **Servidor NTP** para `chronyd` (ahora parado y el reloj sin sincronizar).
- [ ] **Destino para la copia externa de backups** y activar el `rsync` de `backup.sh`.
- [ ] **Arreglar `dnf`** (no bloquea la aplicación, pero sin él no hay parches de seguridad del sistema): proxy `172.22.201.205:8080` sin respuesta y `subscription.rhsm.redhat.com` bloqueado.

Certificado (hecho el 2026-11-25):

- [x] Certificado de CA-RYC comprobado e instalado ([guía, opción 6A](despliegue-produccion-hospital.md#6a-nginx-dentro-de-docker-recomendada)).
- [x] Caducidad anotada en la [tabla de cambios](#2-cambios-hechos-en-el-sistema).
- [ ] Poner un recordatorio para renovar el certificado antes del **2032-06-26** (caducidad de CA-RYC): nueva CSR con el mismo Subject y enviarla a Sistemas.
- [x] Completar la URL en la [tabla de datos](#1-datos-del-servidor-y-del-despliegue).

Limpieza:

- [ ] Borrar `/etc/techconnect/tls/techconnect.{crt,key}.autofirmado` cuando el certificado nuevo lleve unos días funcionando.
- [ ] Borrar `/opt/techconnect-v1.0.0` cuando la `v1.1.0` lleve unos días funcionando sin problemas (`sudo rm -rf /opt/techconnect-v1.0.0`).

Seguridad (hacer ya):

- [ ] Cambiar la contraseña de `root`, que se compartió por correo.
- [ ] Tras el primer login, guardar la contraseña del administrador en el gestor de contraseñas, borrar `AUTH_BOOTSTRAP_PASSWORD` de `.env.docker` y recrear la API ([guía, sección 7](despliegue-produccion-hospital.md#después-del-primer-login)).
- [ ] Confirmar con el DPD del hospital que el despliegue está autorizado (datos de salud).
