# Validacion tecnica EFT - Ingenieria DevOps

## Entorno implementado

- Kubernetes 1.37.0 mediante Kind y Docker Desktop.
- Istio 1.32.1 con inyeccion automatica de proxies Envoy.
- Dos replicas de catalogo y una replica de inventario.
- Kubernetes Services para descubrimiento y balanceo.
- Istio Gateway y VirtualService para enrutamiento.
- Kiali y Prometheus para observabilidad.
- Logs estructurados en JSON.
- Contenedores no privilegiados.
- Limites de CPU y memoria.
- Readiness y liveness probes.

## Resultados de disponibilidad

Los tres pods de aplicacion quedaron en estado 2/2 Running,
sin reinicios al momento de la validacion.

Se ejecutaron 100 solicitudes de prueba, obteniendo
100 respuestas HTTP 200.

Kiali registro un 100% de exito, 0% de errores y
0.39 solicitudes entrantes por segundo en la ventana observada.

## Metricas de Prometheus

| Servicio | Solicitudes HTTP 200 | Latencia promedio |
|---|---:|---:|
| Catalogo | 102 | 2.8909 ms |
| Inventario | 102 | 0.0103 ms |

Los contadores incluyen las comunicaciones internas.

## Seguridad de las comunicaciones

Prometheus registro connection_security_policy=mutual_tls
en las siguientes comunicaciones:

- Istio Ingress Gateway hacia catalogo: 102 solicitudes.
- Catalogo hacia inventario: 102 solicitudes.

Esto demuestra el uso efectivo de mTLS en el trafico observado,
sin afirmar que se haya configurado una politica STRICT global.

## Pruebas de aceptacion

| Endpoint | Esperado | Obtenido |
|---|---:|---:|
| /health | 200 | 200 |
| /products/1/availability | 200 | 200 |
| /products/2/availability | 200 | 200 |
| /products/999 | 404 | 404 |

Resultado: 4 de 4 verificaciones HTTP aprobadas.

Producto 1: stock 12, disponible.
Producto 2: stock 0, no disponible.

## Escalabilidad

Catalogo utiliza dos replicas para distribuir las solicitudes.
Inventario mantiene una replica porque almacena su estado
en memoria. Una futura ampliacion requeriria persistencia
compartida para evitar inconsistencias.

## Evidencias

- [Pods Kubernetes](../evidence/eft/04-microservicios-pods.png)
- [Integracion de microservicios](../evidence/eft/09-integracion-microservicios.png)
- [Grafo Kiali](../evidence/eft/15-kiali-grafo-trafico.png)
- [Metricas Prometheus](../evidence/eft/16-prometheus-solicitudes.png)
- [Latencias JSON](../evidence/eft/19-prometheus-latencias.json)
- [Comunicaciones mTLS](../evidence/eft/20-prometheus-mtls.json)
- [Pruebas de aceptacion](../evidence/eft/21-pruebas-aceptacion.json)
- [Producto sin stock](../evidence/eft/22-producto-sin-stock.json)

## Alcance

Las validaciones descritas corresponden a un entorno
Kubernetes local. No constituyen evidencia de un
despliegue productivo en AWS EKS o CloudWatch.

Las evidencias de las evaluaciones anteriores se conservan
separadas de las obtenidas durante el examen final.
