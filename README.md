# Infraestructura-AD-DS-IIS-RDS-NPS-RADIUS-con-Cisco-AAA

# Laboratorio de Seguridad de Redes

**Estudiante:** Juan Francisco Burgos Hiciano | **Matrícula:** 2023-1981 | **Materia:** Seguridad de Redes

## Video demostrativo
🎥 Enlace: https://www.youtube.com/watch?v=NEU-uVHyS20&t=12s

El video (máximo 8 minutos) incluye: presentación de la topología del laboratorio con nombre y matrícula del estudiante visibles en pantalla, hora y fecha visibles durante la grabación, cámara y voz del estudiante durante toda la demostración, y la demostración en vivo del correcto funcionamiento de la asignación de niveles de privilegio vía RADIUS/NPS sobre el router Cisco.

## Objetivo de la red
Implementar una infraestructura de laboratorio con Active Directory, Servicios de Escritorio Remoto (RDS) publicados vía web mediante RD Gateway y RD Web Client, y autenticación centralizada de un router Cisco mediante RADIUS (Network Policy Server), de forma que el nivel de privilegio asignado al usuario en el router (nivel 1 o nivel 15) dependa automáticamente del grupo de Active Directory al que pertenezca, sin necesidad de crear cuentas locales individuales en el equipo de red.

## Topología
![Topología VPN Site-To-Site](https://github.com/jburgoshiciano-source/Infraestructura-AD-DS-IIS-RDS-NPS-RADIUS-con-Cisco-AAA/blob/0bc18577b11bdd2e00402094c136656cf7aeade4/Screenshot%202026-07-16%20223649.png)

**Direccionamiento IP:**
| Dispositivo | Interfaz | IP | Máscara |
|---|---|---|---|
| Servidor (WIN-8SKNPS8RJ9L.lab.local) | NIC | 192.168.79.130 | /24 |
| Router Cisco | BVI1 | 192.168.79.1 | /24 |
| Cliente (Windows10x64(4)-1) | NIC | 192.168.79.128 | /24 |

**VLANs:** Laboratorio en modo bridge sobre una única red plana 192.168.79.0/24 (sin segmentación VLAN).

**Servicios por dispositivo:**
- Servidor: AD DS, DNS, IIS, RDS (RD Gateway, RD Web Client, RemoteApp), NPS (RADIUS).
- Router: AAA local + RADIUS, SSH, autorización de privilegios vía Cisco-AV-Pair.
- Cliente: unido al dominio lab.local, acceso vía RD Web Client y SSH.

**Dominio:** lab.local
**Grupos de autorización:** RADIUS_Nivel15 (privilegio 15) y RADIUS_Nivel1 (privilegio 1), OU RDS-Lab.

## Capturas de pantalla y configuración

### 1. Servicios de Escritorio Remoto (RDS)
- RemoteApp `msedge` publicada y accesible desde RD Web Client (`https://192.168.79.130/RDWeb/webclient/index.html`).
- RD Gateway configurado con CAP `CAP-Lab` (grupo Domain Users) y RAP `RAP-Lab` (puerto 3389).
- Certificado SSL autofirmado instalado como raíz de confianza en el cliente, resolviendo el error `ERR_CERT_AUTHORITY_INVALID` que causaba la pérdida de conexión en el RD Web Client.

### 2. Configuración de NPS (RADIUS)
- Cliente RADIUS `Router-Lab` registrado con IP `192.168.79.1` y secreto compartido.
- Políticas de red `RADIUS-Nivel15` y `RADIUS-Nivel1`, cada una condicionada al grupo de AD correspondiente, con atributo `Cisco-AV-Pair` (`shell:priv-lvl=15` / `shell:priv-lvl=1`) y `Service-Type = Login`.

### 3. Configuración del Router (Cisco IOS)
- AAA habilitado (`aaa new-model`), con autenticación y autorización contra RADIUS y respaldo local.
- Servidor RADIUS configurado (`radius-server host 192.168.79.130 ...`).
- SSH habilitado (versión 2, llave RSA 2048 bits).

### 4. Validación funcional
- Conexión SSH del usuario `usuario15` (grupo `RADIUS_Nivel15`) autenticado vía RADIUS, confirmando `show privilege` = 15.
- Conexión SSH del usuario `usario1` (grupo `RADIUS_Nivel1`), confirmando `show privilege` = 1.
