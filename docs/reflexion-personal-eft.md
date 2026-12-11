\# Reflexión personal



Durante el desarrollo de este examen y las evaluaciones anteriores aprendí a integrar microservicios propios, como catálogo e inventario, sobre Kubernetes manteniendo la trazabilidad en un único repositorio con su historial de Git, además de aplicar prácticas de automatización, seguridad, observabilidad y escalabilidad controlada.



La integración de los microservicios con las herramientas de automatización, seguridad y observabilidad me permitió comprender cómo validar y proteger el software de punta a punta, combinando CI/CD con SonarQube, Gitleaks y publicación condicionada en Docker Hub, junto con mTLS, logs estructurados, Istio, Kiali y Prometheus, para verificar el comportamiento real del sistema y detectar fallos antes de dar algo por válido.



Las principales dificultades que enfrenté durante el desarrollo fueron el vencimiento del laboratorio de AWS Academy, las evidencias bloqueadas por .gitignore, errores en Dependency Review y Snyk (error 403), fallos iniciales del pipeline, la omisión del despliegue automático en Kubernetes y el riesgo de inconsistencias al escalar inventario por guardar datos en memoria; las cuales abordé mediante el uso de Kubernetes local con Kind y Docker, el ajuste de reglas de .gitignore, la activación de Dependency Graph, Dependabot y Snyk Code, el análisis de logs para corregir condiciones y dependencias sin bajar controles de seguridad, y el mantenimiento de una sola réplica para inventario mientras catálogo usaba dos réplicas.



Considero que los resultados obtenidos demuestran el correcto funcionamiento de la solución en las pruebas realizadas: logramos 100/100 solicitudes HTTP exitosas con 0% de errores, 4/4 pruebas de aceptación HTTP superadas, 3/3 pods operativos, 204 comunicaciones registradas con mTLS y 0 paquetes vulnerables en Dependency Review.



Finalmente, en una futura implementación mejoraría la automatización de la configuración inicial, incorporaría una base de datos compartida para poder escalar también el microservicio de inventario, utilizaría EKS y CloudWatch si contamos con acceso a AWS, actualizaría herramientas y acciones con advertencias y reforzaría la planificación para anticipar bloqueos de infraestructura.

