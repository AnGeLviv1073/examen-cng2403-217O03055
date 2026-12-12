# Arquitectura del portal comercial

## Arquitectura propuesta en Kubernetes

El portal se desplegaría en un clúster de Kubernetes
compuesto por un plano de control y dos nodos de trabajo.

Un Deployment mantendría tres réplicas del portal.
Un Service distribuiría el tráfico entre los pods disponibles.

```mermaid
flowchart TD
    U[Usuarios] --> S[Service]
    C[Plano de control] --> D[Deployment: 3 replicas]
    D --> N1
    D --> N2

    subgraph N1[Nodo de trabajo 1]
        P1[Pod 1 - Portal]
        P2[Pod 2 - Portal]
    end

    subgraph N2[Nodo de trabajo 2]
        P3[Pod 3 - Portal]
    end

    S --> P1
    S --> P2
    S --> P3
```

## Recuperación ante fallas

Si el nodo 1 falla, Kubernetes detecta la pérdida
de disponibilidad y crea pods de reemplazo en el
nodo 2, siempre que tenga capacidad suficiente.

```mermaid
flowchart LR
    N1[Nodo 1 fuera de servicio] --> C[Plano de control]
    C --> N2

    subgraph N2[Nodo de trabajo 2]
        P3[Pod 3 existente]
        R1[Nuevo Pod 1]
        R2[Nuevo Pod 2]
    end

    S[Service] --> P3
    S --> R1
    S --> R2
```

## Conclusión

Kubernetes permite mantener el estado deseado
de la aplicación y recuperar réplicas ante fallas.
El Service distribuye las solicitudes entre los
pods disponibles.
