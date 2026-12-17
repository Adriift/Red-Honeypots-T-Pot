# Red de Honeypots Distribuida con T-Pot (Hive + Sensor)

Proyecto de fin de ciclo de **CFGS ASIR** (promoción 2025–2026) — **IES Gaspar Melchor de Jovellanos** (Fuenlabrada).

- **Autores:** Adrián Pérez Peláez, Víctor Manuel Humanes Ruiz, Izan Lozano Hernández
- **Tutor:** Javier Ortiz Laguna
- **Fecha:** Mayo 2026

## Descripción

Despliegue distribuido de honeypots basado en **T-Pot CE** sobre dos equipos físicos conectados a internet desde ubicaciones domésticas reales (**Toledo** y **Madrid**):

- **Nodo 1 (Hive — Toledo):** centraliza la ingesta, el análisis con ELK Stack y Suricata, y la gestión del entorno.
- **Nodo 2 (Sensor — Madrid):** expone servicios/honeypots a internet y reenvía los eventos hacia el Hive.
- **Transporte y acceso:** red mallada cifrada mediante **Tailscale**, complementada con alertas periódicas a Telegram a partir de los registros de UFW.

A diferencia de un laboratorio virtualizado en aula, el despliegue en red doméstica obligó a resolver problemas reales de encaminamiento, resolución DNS, servicios por defecto en Debian y validación TLS entre nodos.

## Estructura del repositorio

| Ruta | Contenido |
| :--- | :--- |
| `docs/` | Memoria del proyecto (`Memoria_Final_VIA.pdf` / `.docx`) y presentación de defensa (`Presentacion_TPot.pdf`). |
| `src/telegram-bot/` | Script en Python del bot de alertas (`honeypot_alertas.py`) y unidad `systemd` (`honeypot-alertas.service`). |
| `config/` | Configuraciones aplicadas en cada nodo: reglas de UFW, Fail2ban y ajuste de Logstash. |
| `infra/` | Diagrama de arquitectura (`diagrama-arquitectura.png`), inventario hardware/software y fotografías de los equipos. |
| `screenshots/` | Capturas de Kibana, alertas de Telegram, estado de Tailscale y contenedores Docker. |
| `videos/` | Grabaciones de demostración (acceso al sistema y simulación de ataque). |

## Guía de revisión

1. **`docs/Memoria_Final_VIA.pdf`:** planificación, cronograma, incidencias técnicas, resolución y resultados.
2. **`docs/Presentacion_TPot.pdf`:** síntesis visual utilizada en la defensa.
3. **`src/telegram-bot/`:** código del bot con parámetros configurables al inicio y definición del servicio `systemd`.
4. **`infra/diagrama-arquitectura.png` y `screenshots/`:** topología de red y evidencias de funcionamiento.

## Arquitectura

```text
[Adrián] ─────┐
[Víctor] ─────┼──► Tailscale (VPN mesh cifrada)
[Izan] ───────┘         │
                        ├────────────────────────┐
                        ▼                        ▼
                 [Router ADAMO]           [Router Zyxel Digi]
                        │                        │
                        ▼                        ▼
                 Nodo 1: Hive             Nodo 2: Sensor
                 (Toledo)                 (Madrid)
                 - Debian 11 + Docker     - Debian 11 + Docker
                 - T-Pot CE (~40 HP)      - Honeypots + Logstash
                 - ELK + Suricata         - Envío de logs al Hive
                 - Bot de Telegram        - Rutas/DNS configurados
