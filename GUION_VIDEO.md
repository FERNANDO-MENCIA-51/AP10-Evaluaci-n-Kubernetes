# 🎬 Guion para Video de Sustentación - Kubernetes

**Duración estimada:** 5-7 minutos
**Autor:** Henry Lunazco

---

## 📋 REQUISITOS OBLIGATORIOS

### ✅ Mostrar en el Video:
1. **Gmail** con cuenta de Vallegrande
2. **Dos imágenes Docker**: una de back y una de front
3. **Demostrar** que el front se conecta al back
4. **Archivos YML** con nomenclatura: `nombre-apellido-recurso.yml`
5. **Aplicar** los yml con `kubectl apply -f`
6. **Validar** pods, deployments y services
7. **Abrir navegador** mostrando back y front funcionando

### 🏆 RETO (Puntos Extra):
1. Levantar **Argo CD** en el mismo cluster y poder ingresar
2. Crear **ConfigMap y Secrets** y asignarlos al deployment
3. Implementar **liveness y readiness** usando el puerto de la aplicación

### ⚠️ CONDICIONES:
- ❌ Si dos compañeros usan la misma cuenta/imagen Docker: **NO CUENTA**
- ❌ Si dos compañeros usan el mismo nombre de usuario en terminal: **NO CUENTA**
- ⚠️ Si no se demuestra la conexión frontend-backend: **-30% de la nota**

---

## 1. 🟢 Introducción y Credenciales (30 seg)

**Acción:**
*   Ten abierto tu navegador en Gmail
*   Ten abierta otra pestaña en Docker Hub con tu perfil

**Guion:**
> "Buenas tardes/días. Mi nombre es Henry Lunazco y voy a presentar la actividad de despliegue en Kubernetes."
>
> "Primero, confirmo mi identidad mostrando mi cuenta de correo institucional de Vallegrande."
> *(Muestra brevemente la esquina superior derecha de Gmail con tu correo @vallegrande.edu.pe)*
>
> "Ahora, muestro mi repositorio en Docker Hub, donde tengo mis dos imágenes: backend y frontend."
> *(Muestra las imágenes en Docker Hub con tu nombre de usuario único)*

---

## 2. 📄 Revisión de Archivos YAML (1 min)

**Acción:**
*   Ve a VS Code o tu editor
*   Muestra la lista de archivos yml
*   Abre rápidamente algunos archivos

**Guion:**
> "Aquí están mis archivos de configuración. Como pueden ver, todos siguen la nomenclatura `henry-lunazco-recurso`:"
>
> *(Muestra la lista de archivos)*
> - `henry-lunazco-auth-deployment.yml`
> - `henry-lunazco-auth-service.yml`
> - `henry-lunazco-maintenance-deployment.yml`
> - `henry-lunazco-maintenance-service.yml`
> - `henry-lunazco-web-deployment.yml`
> - `henry-lunazco-web-service.yml`
> - `henry-lunazco-configmap.yml`
> - `henry-lunazco-secrets.yml`
>
> *(Abre uno de los deployments)*
> "Dentro del contenido también uso la misma nomenclatura en los nombres de los recursos, labels y selectores."
>
> *(Muestra brevemente el deployment con liveness y readiness)*
> "Como parte del reto, he implementado liveness y readiness probes usando el puerto de la aplicación."

---

## 3. 🚀 Aplicar Archivos en Kubernetes (1.5 min)

**Acción:**
*   Abre la terminal
*   Asegúrate de estar en la carpeta correcta
*   Ejecuta los comandos uno por uno

**Guion:**
> "Ahora voy a aplicar todos los archivos yml en Kubernetes."
>
> "Primero, aplico los ConfigMaps y Secrets:"
> ```bash
> kubectl apply -f henry-lunazco-configmap.yml
> kubectl apply -f henry-lunazco-secrets.yml
> ```
>
> "Ahora aplico los deployments del backend:"
> ```bash
> kubectl apply -f henry-lunazco-auth-deployment.yml
> kubectl apply -f henry-lunazco-auth-service.yml
> kubectl apply -f henry-lunazco-maintenance-deployment.yml
> kubectl apply -f henry-lunazco-maintenance-service.yml
> ```
>
> "Y finalmente el frontend:"
> ```bash
> kubectl apply -f henry-lunazco-web-deployment.yml
> kubectl apply -f henry-lunazco-web-service.yml
> ```
>
> *(Espera a que cada comando se ejecute y muestre el mensaje de confirmación)*

---

## 4. ✅ Validación de Recursos (1.5 min)

**Acción:**
*   Ejecuta cada comando de validación
*   Muestra claramente los resultados

**Guion:**
> "Ahora voy a validar que todos los recursos se hayan creado correctamente."
>
> **Paso 1: Validar Pods**
> ```bash
> kubectl get pods
> ```
> "Como pueden ver, todos los pods están en estado **Running** y no tienen reinicios."
>
> **Paso 2: Validar Deployments**
> ```bash
> kubectl get deployment
> ```
> "Los deployments muestran **READY 2/2**, lo que significa que las réplicas están funcionando correctamente."
>
> **Paso 3: Validar Services**
> ```bash
> kubectl get service
> ```
> "Aquí vemos los puertos expuestos para cada servicio."
>
> **Paso 4: Verificar Pods nuevamente**
> ```bash
> kubectl get pods
> ```
> "Confirmo que no hay errores ni reinicios en los pods."

---

## 5. 🌐 Demostración en Navegador (1.5 min)

**Acción:**
*   Abre el navegador
*   Muestra el backend funcionando
*   Muestra el frontend funcionando
*   **IMPORTANTE:** Demuestra la conexión entre frontend y backend

**Guion:**
> "Ahora voy a demostrar que todo funciona correctamente en el navegador."
>
> **Paso 1: Verificar Backend**
> *(Abre el puerto del servicio backend, ejemplo: `http://localhost:5002` o el puerto que uses)*
> "Aquí está el backend funcionando. Pueden ver que responde correctamente."
>
> **Paso 2: Verificar Frontend**
> *(Abre el puerto del servicio frontend, ejemplo: `http://localhost:5173` o el puerto que uses)*
> "Y aquí está el frontend cargando."
>
> **Paso 3: DEMOSTRAR LA CONEXIÓN (MUY IMPORTANTE)**
> *(Realiza una acción en el frontend que llame al backend)*
> "Ahora voy a demostrar que el frontend se conecta al backend."
> *(Ejemplo: hacer login, cargar datos, hacer una petición, abrir la consola del navegador mostrando las llamadas API)*
>
> "Como pueden ver, el frontend está consumiendo datos del backend exitosamente. Esto demuestra que la conexión entre ambos servicios funciona correctamente en Kubernetes."

---

## 6. 🏆 Reto Adicional (Opcional - 1 min)

**Si completaste el reto, muestra:**

**Guion:**
> "Como parte del reto adicional, he implementado:"
>
> **1. ConfigMap y Secrets**
> *(Muestra brevemente en terminal o VS Code)*
> ```bash
> kubectl get configmap
> kubectl get secrets
> ```
> "Estos están asignados a los deployments para manejar configuración y datos sensibles."
>
> **2. Liveness y Readiness Probes**
> *(Muestra en el archivo deployment)*
> "He configurado health checks usando el puerto de la aplicación para asegurar que los pods estén saludables."
>
> **3. Argo CD (si lo implementaste)**
> *(Muestra Argo CD en el navegador)*
> "Y aquí está Argo CD funcionando en el mismo cluster."

---

## 7. 🎬 Cierre (15 seg)

**Guion:**
> "En resumen, he demostrado:"
> - ✅ Mis credenciales de Vallegrande
> - ✅ Mis imágenes Docker únicas
> - ✅ Archivos yml con nomenclatura correcta
> - ✅ Despliegue exitoso en Kubernetes
> - ✅ Validación de pods, deployments y services
> - ✅ **Conexión funcional entre frontend y backend**
>
> "Eso sería todo. Muchas gracias."

---

## 📝 CHECKLIST FINAL

Antes de grabar, verifica:
- [ ] Gmail abierto con cuenta @vallegrande.edu.pe
- [ ] Docker Hub con tus imágenes (nombre único)
- [ ] Todos los archivos yml creados con nomenclatura correcta
- [ ] Terminal mostrando tu nombre de usuario único
- [ ] Kubernetes cluster funcionando
- [ ] Navegador listo para mostrar back y front
- [ ] Plan claro para demostrar la conexión frontend-backend
- [ ] (Opcional) ConfigMap, Secrets, Liveness/Readiness implementados
- [ ] (Opcional) Argo CD funcionando
