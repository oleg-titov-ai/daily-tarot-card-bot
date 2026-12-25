# Descripción del proyecto — Daily Tarot Card Bot

## Resumen

**Daily Tarot Card Bot** es un proyecto de referencia para enviar cada mañana una carta de tarot aleatoria por Telegram, con una imagen, un significado breve y una pregunta de reflexión.

El proyecto está diseñado para entretenimiento y autoobservación. No ofrece asesoramiento profesional.

El repositorio contiene tablas de demostración y un [flujo de n8n](../n8n/workflow-placeholder.json) inactivo y sin conexiones entre nodos. La entrega programada requiere configuración y pruebas locales.

## Funciones previstas

- envío diario programado;
- selección aleatoria de cartas;
- imagen y descripción;
- historial de entregas en PostgreSQL;
- automatización con n8n;
- configuración de demostración sin secretos reales.

## Flujo

```text
Usuario suscrito
      ↓
Workflow programado
      ↓
Selección aleatoria
      ↓
Preparación de imagen y texto
      ↓
Envío por Telegram
      ↓
Registro de entrega
```

## Tecnologías

- Telegram Bot API
- n8n
- PostgreSQL
- workflows programados
- dataset JSON de cartas

## Posibles mejoras

- horario individual por usuario;
- significados en varios idiomas;
- protección contra cartas repetidas;
- pausa y reactivación de la suscripción;
- estadísticas de entrega;
- verificación de reintentos para evitar envíos duplicados (la clave única de historial no impide por sí sola el reenvío de mensajes).

## Aviso

Este bot es solo para entretenimiento y reflexión personal. No proporciona asesoramiento médico, legal, financiero, psicológico ni profesional.
