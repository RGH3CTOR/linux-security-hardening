# Configuración del Firewall UFW

## Descripción general

Este documento describe la configuración del firewall implementada en mi sistema CachyOS Linux mediante UFW (Uncomplicated Firewall).

## Objetivo

Controlar el tráfico de red entrante y saliente para reducir conexiones no autorizadas y mejorar la seguridad del sistema.

## Configuración del firewall

Se utilizan las siguientes políticas predeterminadas:

| Dirección del tráfico | Política |
|---|---|
| Entrante (Incoming) | Denegar |
| Saliente (Outgoing) | Permitir |
| Enrutado (Routed) | Deshabilitado |

## Registro de actividad

El registro de actividad del firewall está habilitado con un nivel de detalle bajo.

## Verificación

Para consultar el estado y las políticas configuradas se utiliza el siguiente comando:

```bash
sudo ufw status verbose
```

## Consideraciones de seguridad

- Las conexiones entrantes se deniegan por defecto.
- Las conexiones salientes se permiten por defecto.
- Solo deben habilitarse las reglas necesarias.
- Las reglas del firewall deben revisarse periódicamente.

## Entorno

- Sistema operativo: CachyOS Linux.
- Firewall: UFW.

## Aprendizajes

Con esta configuración aprendí cómo las políticas de un firewall permiten controlar el tráfico de red y reducir la exposición de un sistema Linux ante conexiones entrantes no deseadas.

---

**Documentado por:** rgh3ctor  
**Proyecto:** Linux Security Hardening

## Evidencia de configuración

Estado obtenido mediante `sudo ufw status verbose`:

- Estado: Activo.
- Registro: Habilitado (bajo).
- Tráfico entrante: Denegado por defecto.
- Tráfico saliente: Permitido.
- Tráfico enrutado: Deshabilitado.

La configuración fue comprobada directamente en el sistema.
