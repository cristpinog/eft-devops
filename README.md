# Examen Final Transversal - Ingenieria DevOps

**Institucion:** Duoc UC
**Estudiante:** Cristobal Andres Pino Gonzalez
**Modalidad:** Individual

## 1. Objetivo

Integrar los aprendizajes del semestre mediante un ciclo DevOps que comprende control de versiones, automatizacion CI/CD, contenedores, seguridad, orquestacion y observabilidad.

## 2. Evaluaciones anteriores

| Evaluacion | Repositorio |
|---|---|
| EP1 - Git y GitFlow | https://github.com/cristpinog/ep1-catalogo |
| EP2 - CI/CD y contenedores | https://github.com/cristpinog/ep2-devops |
| EP3 - Kubernetes e Istio | https://github.com/cristpinog/ep3-devops |

El EFT conserva el historial Git de la EP2 e incorpora los antecedentes y evidencias de las evaluaciones anteriores.

Las evidencias historicas estan separadas de las nuevas validaciones realizadas durante el examen.

## 3. Arquitectura

    GitHub
      |
      v
    GitHub Actions
      |
      +-- Pruebas unitarias y cobertura
      +-- Gitleaks
      +-- Dependency Review
      +-- Snyk
      +-- SonarQube
      |
      v
    Docker Build
      |
      v
    Docker Compose y pruebas de integracion
      |
      v
    Kubernetes e Istio
      |
      v
    Docker Hub

Arquitectura de microservicios implementada:

    Usuario
      |
    Istio Ingress Gateway
      |
    Kubernetes Service Catalogo
      |
      +-- Catalogo replica 1 + Envoy
      +-- Catalogo replica 2 + Envoy
                 |
                 v
          Service Inventario
                 |
          Inventario + Envoy

    Envoy --> Prometheus --> Kiali

Catalogo consulta la disponibilidad de productos en inventario.
Istio proporciona enrutamiento, comunicaciones mTLS y telemetria.
Prometheus recopila metricas y Kiali visualiza la malla.

## 4. Estrategia de ramificacion

- main: version estable.
- develop: integracion de cambios.
- feature/*: desarrollo de funcionalidades.
- hotfix/*: correcciones urgentes.

Se utilizan pull requests, mensajes de commit descriptivos y verificaciones automaticas antes de integrar cambios.

La trazabilidad historica de feature y hotfix de EP1 se conserva en los antecedentes del proyecto.

## 5. Pipeline CI/CD

El workflow .github/workflows/ci-cd.yml incorpora:

- Pruebas unitarias y cobertura minima del 80%.
- Auditoria de dependencias.
- Dependency Review.
- Gitleaks para deteccion de secretos.
- Snyk para seguridad de codigo y contenedores.
- SonarQube Cloud para analisis estatico y Quality Gate.
- Construccion de imagenes Docker multi-stage.
- Verificacion SHA256 de artefactos.
- Despliegue simulado mediante Docker Compose.
- Despliegue automatizado en Kubernetes.
- Pruebas de aceptacion.
- Publicacion condicionada de imagenes en Docker Hub.

Las credenciales se administran mediante GitHub Secrets.

### Enlaces de seguimiento

- GitHub Actions: https://github.com/cristpinog/eft-devops/actions
- Pull Request inicial: https://github.com/cristpinog/eft-devops/pull/7
- Pipeline inicial recuperado: https://github.com/cristpinog/eft-devops/actions/runs/48838401065
- SonarQube: https://sonarcloud.io/project/overview?id=cristpinog_eft-devops
- Docker Hub catalogo: https://hub.docker.com/r/cristpinog/eft-catalog
- Docker Hub inventario: https://hub.docker.com/r/cristpinog/eft-inventory

La ejecucion inicial recuperada aprobo siete trabajos.

SonarQube, Kubernetes automatizado y publicacion Docker Hub quedaron omitidos en esa ejecucion.

Se ajustaron las condiciones del pipeline para permitir la validacion automatica de Kubernetes y exigir la aprobacion de SonarQube antes de publicar en Docker Hub.

Consultar las ejecuciones posteriores para verificar los resultados definitivos.

## 6. Seguridad

Se implementaron contenedores no privilegiados, filesystem de solo lectura, restricciones de capacidades, limites de recursos y controles de salud.

Gitleaks, Snyk y Dependency Review aprobaron la ejecucion recuperada del pull request inicial.

Dependency Review informo cero paquetes vulnerables y dos advertencias de licencias desconocidas.

Las aplicaciones no poseen dependencias npm externas.

Se verificaron comunicaciones internas mediante mTLS.

## 7. Despliegue local reproducible

Requisitos: Docker Desktop, Kind, kubectl e istioctl.

Ejecutar desde la raiz del repositorio:

    kind create cluster --name eft-devops --config k8s/kind-cluster.yaml
    kubectl config use-context kind-eft-devops
    istioctl install --set profile=demo -y

    docker build -t ep2-catalog:local services/catalog
    docker build -t ep2-inventory:local services/inventory

    kind load docker-image ep2-catalog:local ep2-inventory:local --name eft-devops

    kubectl apply -f k8s/namespace.yaml
    kubectl apply -f k8s/catalog.yaml
    kubectl apply -f k8s/inventory.yaml
    kubectl apply -f istio/gateway.yaml
    kubectl apply -f observability/prometheus.yaml
    kubectl apply -f observability/kiali.yaml

    kubectl get pods -n eft

Abrir terminales independientes:

    kubectl -n istio-system port-forward svc/istio-ingressgateway 8080:80
    kubectl -n istio-system port-forward svc/kiali 20001:20001
    kubectl -n istio-system port-forward svc/prometheus 9090:9090

Accesos locales:

- Aplicacion: http://localhost:8080/products/1/availability
- Kiali: http://localhost:20001/kiali/
- Prometheus: http://localhost:9090/query

## 8. Resultados experimentales

| Indicador | Resultado observado |
|---|---:|
| Pods operativos con sidecars | 3 de 3 |
| Replicas de catalogo | 2 |
| Replicas de inventario | 1 |
| Solicitudes HTTP exitosas | 100 de 100 |
| Tasa de exito en Kiali | 100% |
| Tasa de errores observada en Kiali | 0% |
| Solicitudes entrantes por segundo | 0.39 |
| Latencia promedio catalogo | 2.8909 ms |
| Latencia promedio inventario | 0.0103 ms |
| Solicitudes internas registradas con mTLS | 204 |
| Pruebas de aceptacion HTTP | 4 de 4 |

Los resultados corresponden a las ventanas de observacion de las pruebas locales.

### Kubernetes

![Pods](evidence/eft/04-microservicios-pods.png)

### Integracion de microservicios

![Integracion](evidence/eft/09-integracion-microservicios.png)

### Kiali

![Kiali](evidence/eft/15-kiali-grafo-trafico.png)

### Prometheus

![Prometheus](evidence/eft/16-prometheus-solicitudes.png)

### Seguridad y CI/CD

![Pipeline inicial aprobado](evidence/eft/24-pipeline-pr-aprobado.png)

![Dependency Review](evidence/eft/25-dependency-review.png)

## 9. Escalabilidad

Catalogo dispone de dos replicas para distribuir las solicitudes.

Inventario mantiene una replica porque almacena su estado en memoria. Para escalarlo horizontalmente de forma segura se propone incorporar persistencia compartida.

## 10. Limitaciones y mejoras

AWS Academy Learner Lab presento un bloqueo por vencimiento durante EP3.

La evidencia historica se conserva en:

[evidencia del laboratorio expirado](evidence/ep3/01-aws-lab-expirado.png)

Para el EFT se utilizo Kubernetes local mediante Kind.

No se implementaron ni validaron AWS EKS o CloudWatch debido a la falta de acceso al laboratorio.

La plantilla EKS es exclusivamente referencial.

Prometheus, Kiali y los logs locales permiten demostrar observabilidad, pero no constituyen una implementacion de CloudWatch.

Como mejoras futuras se considera incorporar persistencia, monitoreo cloud, actualizacion de acciones antiguas y revision de advertencias de licenciamiento.

## 11. Documentacion y evidencias

- [Validacion tecnica](docs/validacion-eft.md)
- [Antecedentes EP1](docs/antecedentes/EP1.md)
- [Antecedentes EP2](docs/antecedentes/EP2.md)
- [Antecedentes EP3](docs/antecedentes/EP3.md)
- [Evidencias nuevas del EFT](evidence/eft/)
- [Evidencias historicas EP3](evidence/ep3/)
- [Reflexion personal](docs/reflexion-personal-eft.md)

## 12. Limpieza

Para eliminar el entorno local:

    kind delete cluster --name eft-devops
    kind get clusters
    docker ps -a --filter "name=eft-devops"

## 13. Declaracion de uso de inteligencia artificial

Se utilizo ChatGPT como apoyo en la planificacion, consolidacion de repositorios, generacion y revision de comandos, configuracion de pipelines, manifiestos Kubernetes, resolucion de errores y elaboracion de documentacion tecnica.

Las pruebas, metricas, capturas y evidencias corresponden a ejecuciones reales efectuadas durante el desarrollo.

## 14. Referencias

- https://docs.github.com/en/actions
- https://docs.docker.com/
- https://kubernetes.io/docs/
- https://kind.sigs.k8s.io/
- https://istio.io/latest/docs/
- https://kiali.io/
- https://prometheus.io/
- https://docs.snyk.io/
- https://docs.sonarsource.com/sonarqube-cloud/


## 15. Resultados finales del EFT

Validacion realizada el 11 de diciembre de 2026.

| Indicador | Resultado |
|---|---|
| Pipeline principal | Aprobado |
| SonarQube Quality Gate | Passed |
| Cobertura de codigo | 92.3% |
| Duplicacion de codigo | 0.0% |
| Issues reportados por SonarQube | 1 |
| Seguridad Snyk | Aprobada |
| Gitleaks | Aprobado |
| Kubernetes automatizado | Aprobado |
| Publicacion Docker Hub | Completada |
| Limpieza Kubernetes local | Completada |

### Trazabilidad final

- PR feature hacia develop: https://github.com/cristpinog/eft-devops/pull/7
- PR develop hacia main: https://github.com/cristpinog/eft-devops/pull/8
- Pipeline de release: https://github.com/cristpinog/eft-devops/actions/runs/48849721637
- Pipeline main aprobado: https://github.com/cristpinog/eft-devops/actions/runs/48850948938
- SonarQube: https://sonarcloud.io/project/overview?id=cristpinog_eft-devops

### Imagenes publicadas

- https://hub.docker.com/r/cristpinog/eft-catalog/tags
- https://hub.docker.com/r/cristpinog/eft-inventory/tags

Ambas imagenes fueron publicadas con etiqueta latest y
una etiqueta asociada al SHA del commit validado.

Commit de la implementacion validada: 0d36228.

Comandos de descarga:

    docker pull cristpinog/eft-catalog:latest
    docker pull cristpinog/eft-inventory:latest

### Evidencias finales

![SonarQube](evidence/eft/37-sonarqube-quality-gate.png)

![Pipeline release](evidence/eft/38-pipeline-release-aprobado.png)

![Pipeline main](evidence/eft/41-pipeline-main-aprobado.png)

![Docker Hub catalogo](evidence/eft/42-dockerhub-catalog.png)

![Docker Hub inventario](evidence/eft/43-dockerhub-inventory.png)

### Observaciones de cierre

Las propuestas automaticas de Dependabot se mantienen
pendientes de revision y no fueron incorporadas a la
version estable validada.

Se verifico la eliminacion del cluster local y sus
contenedores asociados.

AWS EKS y CloudWatch no fueron implementados debido
a la limitacion de acceso al laboratorio AWS Academy.


## Proteccion de ramas

Se configuraron reglas activas para main y develop,
impidiendo la eliminacion de ramas y los force pushes,
exigiendo pull requests y verificaciones automaticas.

Por tratarse de una evaluacion individual, no se exige
la aprobacion humana de otro colaborador.

![Proteccion de ramas](evidence/eft/47-proteccion-ramas.png)

- [Reglas main](evidence/eft/48-proteccion-main.json)
- [Reglas develop](evidence/eft/49-proteccion-develop.json)

