# Práctica 01 — Hardening de SSH, Restricción por IP y Revisión de Logs

## 1. Objetivo y Alcance
Asegurar el acceso administrativo por **SSH** a un **Ubuntu Server** en un entorno de laboratorio de VirtualBox, combinando restricción de IP de origen en el firewall, autenticación mediante llaves SSH y validación de eventos en los logs del sistema.

## 2. Topología de Laboratorio
* **Cliente autorizado (VM origen permitida):** `IP pendiente de anotar`
* **Servidor objetivo (Ubuntu Server):** `IP pendiente de anotar`
* **Origen no autorizado / prueba de bloqueo:** `IP pendiente de anotar`

## 3. Controles Aplicados
* **Restricción por IP en firewall:** Solo permitir `22/tcp` desde la IP autorizada y bloquear el resto.
* **Autenticación por llave SSH:** Generación de llave (`ssh-keygen`) y copia de llave pública al servidor.
* **Endurecimiento del servicio SSH:** Revisión de `sshd_config` para limitar acceso por contraseña/root según la prueba.

## 4. Evidencia y Logs
*(Aquí pegarás las líneas relevantes de logs y explicarás qué significan: IP origen, puerto, método de autenticación o bloqueo de firewall).*

## 5. Conclusión y Mitigación
*(Aquí resumirás por qué esta combinación reduce intentos automatizados y cómo ayuda a detectar accesos anómalos).*
