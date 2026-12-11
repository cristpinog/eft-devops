# Evaluacion Parcial 3 - Ingenieria DevOps

## Observabilidad de microservicios con Istio, Kiali y Prometheus

Asignatura: DOY0101 - Ingenieria DevOps
Institucion: Duoc UC
Aplicacion: Bookinfo

## 1. Alcance y limitaciones

El laboratorio AWS Academy Learner Lab [165707] se encontraba expirado al intentar acceder el 3 de diciembre de 2026.

Vocareum informo que el curso habia finalizado y que ya no era posible acceder al laboratorio.

Como alternativa se implemento un entorno Kubernetes local mediante Kind y Docker Desktop.

No se desplegaron recursos EKS ni CloudWatch en AWS. Las configuraciones AWS incluidas son referenciales y no fueron ejecutadas.

![Laboratorio expirado](evidence/01-aws-lab-expirado.png)

## 2. Herramientas utilizadas

| Herramienta | Version |
|---|---|
| Docker | 29.9.1 |
| Kind | 0.33.0 |
| Kubernetes | 1.37.0 |
| kubectl | 1.36.1 |
| Istio | 1.32.1 |
| AWS CLI | 2.43.2 |
| eksctl | 0.232.0 |

## 3. Arquitectura implementada

```mermaid
flowchart TD
    U[Usuario] --> G[Istio Ingress Gateway]
    subgraph K[Kubernetes local - Kind]
        G --> P[Productpage + Envoy]
        P --> D[Details + Envoy]
        P --> R[Reviews v1/v2/v3 + Envoy]
        R --> T[Ratings + Envoy]
        P -. Metricas .-> PR[Prometheus]
        D -. Metricas .-> PR
        R -. Metricas .-> PR
        T -. Metricas .-> PR
        PR --> KI[Kiali]
    end
```

Istio administra la malla de servicios mediante proxies Envoy.
Prometheus recopila las metricas.
Kiali permite visualizar las relaciones, solicitudes, errores y latencias.

CloudWatch Container Insights corresponde al monitoreo de infraestructura, CPU, memoria y logs en AWS. Su implementacion quedo pendiente por falta de acceso al laboratorio.

## 4. Despliegue reproducible

Desde la raiz del repositorio:

```powershell
powershell -ExecutionPolicy Bypass -File scripts/deploy.ps1
```

Ejecutar los siguientes comandos en terminales independientes:

```powershell
kubectl -n istio-system port-forward svc/istio-ingressgateway 8080:80
kubectl -n istio-system port-forward svc/kiali 20001:20001
kubectl -n istio-system port-forward svc/prometheus 9090:9090
```

Accesos locales:

- Bookinfo: http://localhost:8080/productpage
- Kiali: http://localhost:20001/kiali/
- Prometheus: http://localhost:9090/query

## 5. Resultados experimentales

Se observaron seis pods Bookinfo en estado 2/2 Running, sin reinicios al momento de la captura.

Kiali y Prometheus fueron desplegados correctamente.

### Kiali

| Indicador | Valor observado |
|---|---:|
| Solicitudes entrantes por segundo | 0.35 |
| Tasa de exito | 100% |
| Tasa de errores | 0% |
| Servicios | 4 |
| Conexiones | 11 |

Ventana de observacion: 5 minutos.

![Grafo Kiali](evidence/07-kiali-grafo-trafico.png)

### Prometheus

| Servicio | Solicitudes HTTP 200 |
|---|---:|
| productpage | 103 |
| reviews | 101 |
| details | 101 |
| ratings | 67 |
| Total | 372 |

Los contadores incluyen llamadas internas entre microservicios.

![Metricas Prometheus](evidence/09-prometheus-metricas.png)

## 6. Evidencias

Los resultados originales, capturas, logs y metricas se encuentran en el directorio [evidence](evidence/).

## 7. Configuraciones AWS referenciales

- eks/cluster.example.yaml: plantilla EKS con roles IAM existentes pendientes de identificar.
- observability/kiali-loadbalancer.example.yaml: servicio LoadBalancer propuesto para AWS.

Estas plantillas no fueron ejecutadas ni validadas en AWS.

El acceso efectivo a Kiali se realizo mediante port-forward local.

## 8. Trazabilidad de la rubrica

| Indicador | Implementacion | Estado |
|---|---|---|
| IE1 | Kubernetes mediante Kind | Alternativa local |
| IE2 | Istio y Bookinfo con sidecars | Ejecutado localmente |
| IE3 | Kiali, Prometheus y trafico real | Ejecutado localmente con port-forward |
| IE4 | CloudWatch Container Insights | No ejecutado |
| IE5 | Documentacion de arquitectura | Documentado |
| IE6 | Limpieza del entorno local | Ver evidencia de limpieza |

## 9. Limpieza

El procedimiento de eliminacion del cluster se encuentra en scripts/cleanup.ps1.

## 10. Referencias

- Material academico Duoc UC 3.1.1 y 3.2.2.
- https://istio.io/latest/docs/examples/bookinfo/
- https://istio.io/latest/docs/reference/config/metrics/
- https://kind.sigs.k8s.io/
- https://kiali.io/
- https://prometheus.io/
- https://docs.aws.amazon.com/eks/latest/eksctl/iam-policies.html

Los manifiestos de Bookinfo, Kiali y Prometheus proceden de los ejemplos oficiales de Istio.

## 11. Declaracion de uso de IA

Se utilizo ChatGPT como apoyo para organizar el trabajo, consultar comandos, resolver problemas, estructurar la documentacion y preparar configuraciones.

Las evidencias corresponden a ejecuciones reales del entorno local.

## 12. Conclusion y reflexion personal

Consultar docs/reflexion-personal.md.

## 13. Resultados adicionales de validacion

| Microservicio | Latencia promedio |
|---|---:|
| productpage | 48.37 ms |
| reviews | 35.06 ms |
| details | 1.49 ms |
| ratings | 0.96 ms |

La prueba de trafico registro 100 solicitudes HTTP, todas con respuesta 200.

La eliminacion del cluster Kind fue ejecutada y verificada mediante Kind y Docker.

No quedaron contenedores asociados al cluster ep3-devops.

Evidencias: archivos 14 al 20 del directorio evidence.

