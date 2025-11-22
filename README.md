# 🚀 Despliegue de SIPREB en Kubernetes

**Autor:** Henry Lunazco  
**Proyecto:** Sistema Integrado de Patrimonio y Bienes (SIPREB)

---

## 📋 Archivos del Proyecto

Este directorio contiene los manifiestos de Kubernetes para desplegar la aplicación:

### 🔹 Backend Auth
- `henry-lunazco-auth-deployment.yml`
- `henry-lunazco-auth-service.yml` (Puerto: 5002)

### 🔹 Backend Mantenimiento
- `henry-lunazco-maintenance-deployment.yml`
- `henry-lunazco-maintenance-service.yml` (Puerto: 5007)

### 🔹 Frontend
- `henry-lunazco-web-deployment.yml`
- `henry-lunazco-web-service.yml` (Puerto: 5173)

### 🔹 Configuración (Reto)
- `henry-lunazco-configmap.yml`
- `henry-lunazco-secrets.yml`

---

## 🚀 Instrucciones de Ejecución

### 1. Aplicar Configuraciones
```powershell
kubectl apply -f henry-lunazco-configmap.yml
kubectl apply -f henry-lunazco-secrets.yml
```

### 2. Desplegar Servicios
```powershell
# Backend Auth
kubectl apply -f henry-lunazco-auth-deployment.yml
kubectl apply -f henry-lunazco-auth-service.yml

# Backend Mantenimiento
kubectl apply -f henry-lunazco-maintenance-deployment.yml
kubectl apply -f henry-lunazco-maintenance-service.yml

# Frontend
kubectl apply -f henry-lunazco-web-deployment.yml
kubectl apply -f henry-lunazco-web-service.yml
```

---

## ✅ Validación

### Verificar Estado
```powershell
# Ver todos los recursos
kubectl get all -l owner=henry-lunazco

# Ver solo pods (deben estar en Running)
kubectl get pods -l owner=henry-lunazco

# Ver servicios y puertos
kubectl get service -l owner=henry-lunazco
```

### Acceder a la Aplicación

Gracias a la configuración `LoadBalancer`, puedes acceder directamente:

- **Frontend:** [http://localhost:5173](http://localhost:5173)
- **Backend Auth:** [http://localhost:5002/actuator/health](http://localhost:5002/actuator/health)
- **Backend Mantenimiento:** [http://localhost:5007/actuator/health](http://localhost:5007/actuator/health)

---

## 🧹 Limpieza

Para eliminar todo el despliegue:

```powershell
kubectl delete all,configmap,secret -l owner=henry-lunazco
```

