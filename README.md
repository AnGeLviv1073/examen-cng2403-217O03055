# Portal de análisis comercial

## Descripción

Proyecto desarrollado para el tercer examen práctico
de Herramientas de Software en la Nube.

El sistema integra contenedores Docker, control de
versiones, análisis de datos y Machine Learning.

## Autor

Angel Javier Tiburcio Viveros

Matrícula: 217O03055

## Construcción de la imagen

```bash
docker build -t portal-comercial:217O03055 .
```

## Ejecutar los contenedores

```bash
docker run -d --name portal1 -p 8081:80 portal-comercial:217O03055

docker run -d --name portal2 -p 8082:80 portal-comercial:217O03055
```

## Acceso al portal

- http://localhost:8081
- http://localhost:8082

## Verificación

```bash
docker ps -a
```

## Detención y recuperación

```bash
docker stop portal2
docker start portal2
```

## Arquitectura

Consultar el archivo arquitectura.md para conocer
la propuesta de despliegue en Kubernetes.
