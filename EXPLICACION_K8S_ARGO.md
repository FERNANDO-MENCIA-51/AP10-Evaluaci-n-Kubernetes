# Explicación Detallada de la Arquitectura Kubernetes y Argo CD

Este documento profundiza en la estructura de los archivos YAML, las decisiones de diseño (como el uso de LoadBalancer) y el flujo completo de implementación con Argo CD.

## 1. Estructura de los Archivos YAML

### A. Deployment (`*-deployment.yml`)
El Deployment es el objeto de Kubernetes que declara el "estado deseado" de tu aplicación. Tú le dices "quiero esto", y Kubernetes trabaja constantemente para mantenerlo así.

*   **`apiVersion: apps/v1` & `kind: Deployment`**: Define qué tipo de recurso estamos creando.
*   **`metadata`**: Etiquetas para identificar el recurso (nombre, dueño).
*   **`spec.replicas: 2`**:
    *   **¿Por qué?** Para **Alta Disponibilidad**. Si un Pod falla o el nodo donde corre se cae, el otro sigue respondiendo. Además, permite balancear la carga entre dos instancias.
*   **`spec.selector`**:
    *   Es crítico. Define qué Pods pertenecen a este Deployment. Debe coincidir exactamente con las etiquetas (`labels`) definidas en `template.metadata.labels`.
*   **`spec.template` (La receta del Pod)**:
    *   **`containers`**:
        *   **`imagePullPolicy: Always`**: Fuerza a Kubernetes a buscar siempre la versión más reciente de la imagen en Docker Hub, útil si actualizas la imagen `v1.0` sin cambiar el tag (aunque en producción se recomienda usar tags únicos).
        *   **`env`**: Inyectamos configuración (como `TZ` para la zona horaria) sin cambiar el código de la imagen.
        *   **`resources` (requests/limits)**:
            *   *Requests:* "Resérvame esto como mínimo" (Garantía).
            *   *Limits:* "No dejes que use más de esto" (Seguridad para no tumbar el nodo).
    *   **`livenessProbe` (El "Doctor")**:
        *   Pregunta periódicamente: "¿Estás vivo?".
        *   Si la app se bloquea (deadlock) y deja de responder, Kubernetes mata el contenedor y crea uno nuevo.
    *   **`readinessProbe` (El "Semáforo")**:
        *   Pregunta: "¿Estás listo para trabajar?".
        *   Al iniciar, una app Java puede tardar segundos en arrancar. Esta sonda evita que le lleguen usuarios (errores 500) hasta que Spring Boot haya cargado completamente.

### B. Service (`*-service.yml`)
Los Pods son efímeros; nacen y mueren, y sus IPs cambian. El Service es la abstracción que nos da una dirección estable.

*   **`type: LoadBalancer`**:
    *   **¿Por qué cambiamos a LoadBalancer?**
        *   Originalmente, un servicio suele ser `ClusterIP` (solo accesible desde DENTRO del cluster).
        *   Para poder ver la página web desde tu navegador (fuera del cluster), necesitamos "exponerlo".
        *   `LoadBalancer` solicita a la infraestructura (en la nube sería AWS/Azure, en local es Docker Desktop) que asigne una IP externa accesible.
        *   Esto permite que entres a `http://localhost:80` y el tráfico viaje mágicamente hasta dentro del Pod.
*   **`ports`**:
    *   Mapea el puerto externo al interno. Ejemplo: El mundo ve el puerto 80, pero internamente se redirige al puerto 80 del contenedor.

## 2. Implementación de Argo CD (GitOps)

### Filosofía GitOps
La idea central es: **"Git es la única fuente de verdad"**.
No hacemos `kubectl apply` manuales. Subimos el cambio a Git, y un agente (Argo CD) se encarga de aplicarlo. Esto da trazabilidad, auditoría y facilidad para revertir cambios.

### Flujo de Implementación Detallado
1.  **El Cerebro (Argo CD Server):**
    *   Instalamos Argo en el namespace `argocd`. Es una aplicación más corriendo en tu cluster, pero con poderes especiales para administrar otros recursos.

2.  **La Conexión Segura:**
    *   Como tu repositorio es privado, Argo no podía leerlo.
    *   Creamos un "puente" usando un Token de GitHub. Esto autentica a Argo frente a GitHub como si fueras tú, permitiéndole leer los YAMLs.

3.  **La Sincronización (El momento "Sync"):**
    *   Cuando definiste la App `sipreb-app` y le diste a **SYNC**:
        1.  **Fetch:** Argo clonó tu repo `HL-Per` internamente.
        2.  **Diff:** Comparó los YAMLs del repo con lo que había en el namespace `henry-lunazco` (que estaba vacío).
        3.  **Apply:** Argo calculó el orden correcto (primero ConfigMaps/Secrets, luego Services, luego Deployments) y ordenó a Kubernetes crearlos.
    *   El estado pasó de `Missing` (No existe) a `Progressing` (Creando) a `Synced/Healthy` (Todo perfecto).

### Beneficio para tu Proyecto
Ahora, si quieres cambiar la imagen de la versión `v1.0` a `v2.0`:
1.  Solo editas el archivo YAML en tu PC.
2.  Haces `git push`.
3.  Argo CD detecta el cambio y actualiza tus Pods automáticamente (o con un clic). ¡Sin comandos manuales complejos!
