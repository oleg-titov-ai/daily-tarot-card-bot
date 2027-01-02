# Descripción del proyecto — Daily Tarot Card Bot

## Resumen

**Daily Tarot Card Bot** es un proyecto de referencia para enviar cada mañana una carta de tarot aleatoria por Telegram, con una imagen, un significado breve y una pregunta de reflexión.

El proyecto está diseñado para entretenimiento y autoobservación. No ofrece asesoramiento profesional.

El repositorio contiene tablas de demostración y un [flujo de n8n](../n8n/workflow-placeholder.json) inactivo y sin conexiones entre nodos. La entrega programada requiere configuración y pruebas locales. El nodo `Generate Card Meaning` incluye una instrucción para generar texto, pero no tiene un modelo de lenguaje conectado en el flujo de ejemplo. Hasta configurar y validar esa integración, presenta los textos de ejemplo como contenido ilustrativo.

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

El [dataset JSON](../bot/tarot-cards-demo.json) contiene 78 cartas, pero la [carga SQL de demostración](../sql/002_demo_data.sql) incluye solo 26. El nodo de selección del flujo actual elige entre cuatro nombres fijos y el nodo de imagen devuelve un ejemplo fijo del Sol; aún no existe una correspondencia operativa entre selección e imagen. Consulta las [notas de activos](../assets/README.md) y las [notas del flujo](../n8n/workflow-notes.md) antes de mostrar una entrega como verificada.

## Posibles mejoras

- horario individual por usuario;
- significados en varios idiomas;
- protección contra cartas repetidas;
- pausa y reactivación de la suscripción;
- estadísticas de entrega;
- verificación de reintentos para evitar envíos duplicados (la clave única de historial no impide por sí sola el reenvío de mensajes).

El historial de demostración utiliza la fecha de entrega; `CURRENT_DATE` depende de la zona horaria de la sesión de PostgreSQL. Antes de validar el envío diario, comprueba que coincida con la zona horaria prevista del flujo. La carga de datos de ejemplo vuelve a activar al suscriptor sintético y las cartas incluidas, pero no elimina el historial de entregas. Para comprobar una baja, revisa el estado del suscriptor sin repetir la carga; para comparar ejecuciones desde cero, usa una base de demostración aislada y nueva. Consulta las [consultas SQL de ejemplo](../sql/003_queries.md).

## Aviso

Este bot es solo para entretenimiento y reflexión personal. No proporciona asesoramiento médico, legal, financiero, psicológico ni profesional.
