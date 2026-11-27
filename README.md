# Portafolio de Ciberseguridad — Detección, Hardening y Análisis de Incidentes

Portafolio técnico orientado a **operaciones defensivas (SOC / Blue Team), control de acceso, firewalling, análisis de logs y respuesta inicial a incidentes**. Todas las prácticas se realizan en entornos de laboratorio virtualizados y controlados.

## Perfil Técnico
* **Enfoque:** Triaje de alertas, lectura y correlación de logs, reglas de firewall, hardening de acceso y reducción de superficie de ataque.
* **Sistemas y Virtualización:** Ubuntu Server, VirtualBox, pfSense.
* **Redes y Seguridad:** SSH, SCP, filtrado de puertos (SMB/Samba), reglas de firewall, análisis de peticiones/tráfico web (Burp Suite) y OSINT defensivo.
* **Idiomas:** Español (Nativo) | Inglés (Intermedio / Técnico).

## Laboratorios y Proyectos

| # | Proyecto | Enfoque / Herramientas | Estado |
| :--- | :--- | :--- | :--- |
| 01 | [Hardening de SSH y Restricción por IP](./01-ssh-hardening-firewall/) | Ubuntu Server, Firewall, Llaves SSH, `auth.log` | En progreso |
| 02 | [Segmentación Perimetral y Bloqueo de SMB](./02-pfsense-smb-firewall-logs/) | VirtualBox, pfSense, Samba/SMB, Logs de firewall | Pendiente |
| 03 | [Detección Centralizada y Triaje de Alertas](./03-siem-wazuh-detection/) | SIEM (Wazuh), Syslog, Análisis de eventos | Pendiente |
| 04 | [Análisis de Tráfico y Peticiones Web](./04-web-traffic-burp-analysis/) | Burp Suite, Logs HTTP, Mitigación | Pendiente |
| 05 | [Triaje de Phishing y Playbook de Respuesta](./05-phishing-osint-playbook/) | OSINT, Cabeceras de correo, Respuesta inicial | Pendiente |

> **Nota ética y de alcance:** Todos los ejercicios se ejecutan en laboratorios locales aislados o muestras públicas de práctica. No se incluye información sensible, credenciales reales ni objetivos no autorizados.
