# 🚀 Despliegue de SIPREB en Kubernetes

**Autor:** Luis Mencia  
**Proyecto:** Sistema Integrado de Patrimonio y Bienes (SIPREB)

---

## 📋 Descripción del Proyecto

Este proyecto despliega una aplicación completa en Kubernetes con:

- **3 Servicios**: Authentication, Maintenance y Web Frontend
- **Alta Disponibilidad**: 2 réplicas por servicio
- **Configuración Segura**: ConfigMap y Secrets
- **Health Checks**: Liveness y Readiness Probes
- **Acceso Externo**: LoadBalancer para todos los servicios

---

## 🐳 Imágenes Docker

Las siguientes imágenes están publicadas en Docker Hub:

- `luismencia/authentication-service:latest` - Servicio de Autenticación (Puerto 5002)
- `luismencia/ms-maintenance-service:latest` - Servicio de Mantenimiento (Puerto 5007)
- `luismencia/vg-web-sipreb:latest` - Frontend Web (Puerto 5173)

---

## 📁 Archivos del Proyecto

### 🔹 Deployments (3 archivos)

- `luis-mencia-auth-deployment.yml` - Deployment del servicio de autenticación
- `luis-mencia-maintenance-deployment.yml` - Deployment del servicio de mantenimiento
- `luis-mencia-web-deployment.yml` - Deployment del frontend web

### 🔹 Services (3 archivos)

- `luis-mencia-auth-service.yml` - Service para autenticación (Puerto 5002)
- `luis-mencia-maintenance-service.yml` - Service para mantenimiento (Puerto 5007)
- `luis-mencia-web-service.yml` - Service para frontend (Puerto 5173)

### 🔹 Configuración (2 archivos)

- `luis-mencia-configmap.yml` - Variables de entorno y configuración
- `luis-mencia-secrets.yml` - Credenciales y datos sensibles (base64)

---

## 🚀 Pasos para Ejecutar

### 1️⃣ Verificar que Kubernetes esté corriendo

```bash
kubectl cluster-info
```

**Nota:** Si no está corriendo, inicia Docker Desktop y asegúrate de que Kubernetes esté habilitado.

### 2️⃣ Aplicar los archivos en orden

**Paso 1: ConfigMap y Secrets**

```bash
kubectl apply -f luis-mencia-configmap.yml
kubectl apply -f luis-mencia-secrets.yml
```

**Paso 2: Deployments**

```bash
kubectl apply -f luis-mencia-auth-deployment.yml
kubectl apply -f luis-mencia-maintenance-deployment.yml
kubectl apply -f luis-mencia-web-deployment.yml
```

**Paso 3: Services**

```bash
kubectl apply -f luis-mencia-auth-service.yml
kubectl apply -f luis-mencia-maintenance-service.yml
kubectl apply -f luis-mencia-web-service.yml
```

### 3️⃣ Validar que todo esté corriendo (EVIDENCIA)

**Ver los pods (deben estar en Running):**

```bash
kubectl get pods
```

**Ver los deployments (deben estar Ready 2/2):**

```bash
kubectl get deployment
```

**Ver los services con sus puertos:**

```bash
kubectl get service
```

**Ver todo junto:**

```bash
kubectl get all
```

---

## 🌐 Acceder a la Aplicación

Una vez desplegado, puedes acceder a:

- **Frontend:** [http://localhost:5173](http://localhost:5173)
- **Backend Auth:** [http://localhost:5002/actuator/health](http://localhost:5002/actuator/health)
- **Backend Maintenance:** [http://localhost:5007/actuator/health](http://localhost:5007/actuator/health)

---

## ✨ Características Implementadas

### ✅ Requisitos Básicos

- Nomenclatura correcta: `luis-mencia-recurso.yml`
- Deployments con réplicas configuradas
- Services con LoadBalancer
- Imágenes Docker propias en Docker Hub

### ✅ Reto Adicional

- **ConfigMap**: Configuración de variables de entorno
- **Secrets**: Credenciales de base de datos y JWT (base64)
- **Liveness Probes**: Verifican que los contenedores estén vivos
- **Readiness Probes**: Verifican que estén listos para recibir tráfico
- **Resources**: Límites de CPU y memoria configurados
- **2 Réplicas**: Por cada servicio para alta disponibilidad

---

## 🧹 Limpieza

Para eliminar todo el despliegue:

```bash
kubectl delete all,configmap,secret -l owner=luis-mencia
```

O eliminar archivo por archivo:

```bash
kubectl delete -f luis-mencia-auth-deployment.yml
kubectl delete -f luis-mencia-auth-service.yml
kubectl delete -f luis-mencia-maintenance-deployment.yml
kubectl delete -f luis-mencia-maintenance-service.yml
kubectl delete -f luis-mencia-web-deployment.yml
kubectl delete -f luis-mencia-web-service.yml
kubectl delete -f luis-mencia-configmap.yml
kubectl delete -f luis-mencia-secrets.yml
```

---

## 📝 Notas Importantes

1. **Orden de aplicación**: Siempre aplica primero ConfigMap y Secrets, luego Deployments y finalmente Services
2. **Tiempo de inicio**: Los servicios de Spring Boot pueden tardar 30-60 segundos en estar completamente listos
3. **Health checks**: Los probes verifican automáticamente el estado de salud de las aplicaciones
4. **Réplicas**: Cada servicio tiene 2 réplicas para garantizar disponibilidad

---

