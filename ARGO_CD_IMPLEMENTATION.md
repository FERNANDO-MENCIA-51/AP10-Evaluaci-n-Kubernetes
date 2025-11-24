# Implementación de Argo CD en Kubernetes

Este documento detalla los pasos para cumplir con el RETO de levantar Argo CD en el mismo cluster y poder ingresar a su interfaz.

## 1. Crear el Namespace
Argo CD necesita su propio espacio de nombres para organizar sus recursos.

```powershell
kubectl create namespace argocd
```

## 2. Instalar Argo CD
Aplicamos el manifiesto oficial de instalación estable.

```powershell
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

## 3. Verificar la Instalación
Esperamos a que todos los componentes estén en estado `Running`.

```powershell
kubectl get pods -n argocd
```
*Debes ver pods como `argocd-server`, `argocd-repo-server`, `argocd-application-controller`, etc.*

## 4. Acceder a la Interfaz (UI)
Por defecto, el servidor de Argo CD no se expone externamente. Usaremos `port-forward` para acceder desde nuestra máquina local.

**Ejecuta este comando en una terminal y déjala abierta:**
```powershell
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Ahora, abre tu navegador e ingresa a:
👉 **https://localhost:8080**

*(Es normal que el navegador te muestre una advertencia de seguridad porque el certificado es autofirmado. Acepta el riesgo y continúa).*

## 5. Obtener la Contraseña de Administrador
El usuario por defecto es `admin`. Para obtener la contraseña generada automáticamente, ejecuta:

**En Windows (PowerShell):**
```powershell
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | ForEach-Object { [System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String($_)) }
```

**Opción alternativa (si el comando anterior es complejo):**
1. Obtén el base64:
   ```powershell
   kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}"
   ```
2. Copia el resultado y decodifícalo en una página como base64decode.org o usando una herramienta local.

## 6. Iniciar Sesión
1. Ve a `https://localhost:8080`.
2. Usuario: `admin`
3. Contraseña: La que obtuviste en el paso 5.

¡Listo! Ya tienes Argo CD corriendo y has accedido a él.

---

## (Opcional) Despliegue de tu Aplicación con Argo CD
Para desplegar tus YAMLs usando Argo CD (GitOps):

1. Sube tus archivos YAML (`henry-lunazco-*.yml`) a un repositorio de GitHub.
2. En la UI de Argo CD, haz clic en **"New App"**.
3. **Application Name:** `sipreb-app`
4. **Project:** `default`
5. **Sync Policy:** `Automatic` (opcional, para que se actualice solo).
6. **Repository URL:** La URL de tu repo en GitHub.
7. **Path:** La carpeta donde están tus YAMLs (ej. `K8s`).
8. **Cluster URL:** `https://kubernetes.default.svc`
9. **Namespace:** `default` (o el que quieras usar).
10. Clic en **Create**.

## 7. Limpieza (Cómo detener Argo CD)

Si deseas detener Argo CD y liberar recursos en tu cluster, tienes dos opciones:

### Opción A: Eliminar solo la Aplicación (Tus Pods)
Si quieres borrar tus deployments (`sl-sipreb-hl`) pero dejar Argo CD corriendo:
1. En la UI de Argo CD, haz clic en el botón **DELETE** en la tarjeta de tu aplicación.
2. Escribe el nombre de la app para confirmar.
3. Argo borrará todos los recursos (Deployments, Services) que creó en tu cluster.

### Opción B: Desinstalar Argo CD completamente
Si quieres borrar todo (Argo CD y sus configuraciones):

```powershell
kubectl delete -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl delete namespace argocd
```
*Esto eliminará Argo CD, pero NO eliminará tus aplicaciones si ya estaban corriendo, a menos que las hayas borrado primero desde la UI (Opción A).*

