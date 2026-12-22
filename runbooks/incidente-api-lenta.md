# Runbook: API con latencia alta

**Severidad típica:** SEV2 · **Responsable:** equipo de guardia

## Síntomas
- Alerta de latencia p95 sobre el SLO durante más de 5 minutos.
- Aumento de errores 5xx o de tiempos de espera en clientes.

## Primeros 10 minutos
1. Confirma el alcance: ¿todos los endpoints o uno? ¿todos los ambientes?
2. Revisa si hubo un **despliegue reciente**. Si coincide, revierte primero y diagnostica después:
   `kubectl -n <ns> rollout undo deployment/<nombre>`
3. Revisa el panel del servicio: tráfico, CPU, memoria, reinicios.

## Diagnóstico
| Señal | Posible causa | Acción |
|---|---|---|
| CPU o memoria al límite | Falta de recursos | Escalar réplicas o subir límites |
| Muchos reinicios | Falla por memoria o salud | Revisar logs del pod anterior |
| Latencia solo hacia la base de datos | Consulta lenta o conexiones agotadas | Revisar consultas y el pool |
| Latencia solo hacia un servicio externo | Dependencia degradada | Activar timeout y reintentos acotados |

## Comunicación
- Abre el canal del incidente y asigna un comandante.
- Publica estado cada 15 minutos hasta resolver.

## Cierre
- Confirma que las métricas volvieron al SLO.
- Programa el post-mortem (sin culpables) dentro de 3 días hábiles.
