# Argo CD Pods

La práctica despliega MongoDB y Mongo Express. El Deployment web comienza con dos réplicas, el Service NodePort permite el acceso y el HPA escala de dos a cinco réplicas con un objetivo de CPU del 50 %.

Argo CD sincroniza los manifiestos de `deploy/`. En `gitops/application.yaml`, reemplaza `USUARIO` por el propietario del repositorio público y confirma que `targetRevision` coincida con la rama publicada. El clúster necesita Metrics Server para el HPA.

Es una configuración de laboratorio sin autenticación ni almacenamiento persistente.

k3d-config.yaml define el clúster local y conecta el NodePort 30081 a 127.0.0.1:30081. El puerto se configura al crear el clúster.
