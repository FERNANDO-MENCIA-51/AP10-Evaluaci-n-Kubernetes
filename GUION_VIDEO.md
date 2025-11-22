# 🎬 Guion para Video de Sustentación - Kubernetes

**Duración estimada:** 3-5 minutos
**Autor:** Henry Lunazco

---

## 1. 🟢 Introducción y Credenciales (30 seg)

**Acción:**
*   Ten abierto tu navegador en Gmail.
*   Ten abierta otra pestaña en Docker Hub con tu perfil.

**Guion:**
> "Buenas tardes/días. Mi nombre es Henry Lunazco y voy a presentar la actividad de despliegue en Kubernetes para el sistema SIPREB."
>
> "Primero, confirmo mi identidad mostrando mi cuenta de correo institucional de Vallegrande."
> *(Muestra brevemente la esquina superior derecha de Gmail)*
>
> "Ahora, muestro mi repositorio en Docker Hub, donde he subido las imágenes de mis microservicios y frontend usando la nomenclatura requerida: `henry-lunazco-auth-service`, `henry-lunazco-maintenance-service` y `henry-lunazco-web-sipreb`."
> *(Muestra las 3 imágenes en Docker Hub)*

---

## 2. 📄 Revisión de Archivos YAML (45 seg)

**Acción:**
*   Ve a VS Code.
*   Abre la carpeta `kubernetes-deployment`.
*   Abre rápidamente los archivos mencionados.

**Guion:**
> "Aquí presento mis archivos de despliegue. Como pueden ver, he respetado la nomenclatura `nombre-apellido-recurso` tanto en los nombres de archivo como en su contenido."
>
> *(Abre `henry-lunazco-auth-deployment.yml`)*
> "Este es el deployment del servicio de autenticación."
>
> *(Abre `henry-lunazco-maintenance-service.yml`)*
> "Aquí está el servicio de mantenimiento. He configurado los servicios como `LoadBalancer` para exponer los puertos 5002 y 5007 directamente, tal como requiere mi aplicación frontend."
>
> *(Abre `henry-lunazco-web-deployment.yml`)*
> "Y este es el despliegue del frontend."

---

## 3. 🚀 Ejecución y Despliegue (1 min)

**Acción:**
*   Abre la terminal en la carpeta `kubernetes-deployment`.
*   Ten los comandos listos o escríbelos.

**Guion:**
> "Procedo a aplicar las configuraciones en el clúster de Kubernetes."
>
> "Primero, aplico los ConfigMaps y Secrets que forman parte del reto."
> `kubectl apply -f henry-lunazco-configmap.yml`
> `kubectl apply -f henry-lunazco-secrets.yml`
>
> "Ahora despliego los servicios de backend y frontend."
> `kubectl apply -f henry-lunazco-auth-deployment.yml`
> `kubectl apply -f henry-lunazco-auth-service.yml`
> `kubectl apply -f henry-lunazco-maintenance-deployment.yml`
> `kubectl apply -f henry-lunazco-maintenance-service.yml`
> `kubectl apply -f henry-lunazco-web-deployment.yml`
> `kubectl apply -f henry-lunazco-web-service.yml`

---

## 4. ✅ Validación de Recursos (1 min)

**Acción:**
*   Ejecuta los comandos de validación en la terminal.

**Guion:**
> "Ahora validaré que todos los recursos se hayan creado correctamente."
>
> "Verifico los **Pods**:"
> `kubectl get pods -l owner=henry-lunazco`
> "Como vemos, todos están en estado `Running` y listos."
>
> "Verifico los **Deployments**:"
> `kubectl get deployment -l owner=henry-lunazco`
> "Vemos que tienen las réplicas solicitadas y están disponibles."
>
> "Verifico los **Services**:"
> `kubectl get service -l owner=henry-lunazco`
> "Aquí podemos confirmar los puertos expuestos: 5002 para Auth, 5007 para Mantenimiento y 5173 para el Frontend."

---

## 5. 🌐 Demostración Funcional (1 min)

**Acción:**
*   Abre el navegador.
*   Abre las 3 pestañas (Auth, Maintenance, Frontend).

**Guion:**
> "Para demostrar la funcionalidad, primero verifico los health checks de los backends."
>
> *(Abre `http://localhost:5002/actuator/health`)*
> "El servicio de Autenticación está activo."
>
> *(Abre `http://localhost:5007/actuator/health`)*
> "El servicio de Mantenimiento está activo."
>
> "Finalmente, ingreso al Frontend en el puerto 5173."
> *(Abre `http://localhost:5173`)*
>
> "Como pueden observar, la aplicación carga correctamente y muestra los datos de mantenimientos, lo que demuestra que el frontend se está conectando exitosamente con el backend a través de Kubernetes."

---

## 6. 🏆 Cierre y Reto (30 seg)

**Acción:**
*   Vuelve brevemente a VS Code o muestra la terminal.

**Guion:**
> "Para finalizar, menciono que he cumplido con el reto propuesto implementando:"
> 1. "ConfigMaps y Secrets para manejar la configuración sensible."
> 2. "Liveness y Readiness probes en los deployments para asegurar la salud de los contenedores."
>
> "Eso sería todo. Muchas gracias."
