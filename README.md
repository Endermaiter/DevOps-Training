LAB | Implementación de GitOps con Kubernetes y ArgoCD

🎯 Objetivos de aprendizaje
Al finalizar este laboratorio, podrás:

Comprender y aplicar los principios de GitOps en un entorno real de Kubernetes
Configurar un clúster local de Kubernetes usando Minikube
Instalar y configurar ArgoCD como operador de GitOps
Crear configuraciones declarativas de Kubernetes usando Kustomize
Implementar overlays específicos por entorno (dev, staging, prod)
Automatizar despliegues mediante flujos de trabajo basados en Git
Realizar promociones de aplicaciones entre entornos
Monitorear y solucionar problemas de despliegues GitOps
📋 Requisitos previos
Conocimientos necesarios
Comprensión básica de conceptos de Kubernetes (pods, despliegues/Deployments, servicios/Services)
Familiaridad con Git y GitHub
Conocimientos básicos de la línea de comandos
Comprensión de la sintaxis YAML
Herramientas necesarias
Necesitarás instalar las siguientes herramientas. Revisaremos cada instalación:

Docker Desktop (o un runtime de contenedores equivalente)
Minikube (clúster local de Kubernetes)
kubectl (CLI de Kubernetes)
Git (control de versiones)
Cuenta de GitHub (para alojar el repositorio)
Kustomize (opcional, incluido con kubectl)
🛠️ Parte 1: Configuración del entorno
Paso 1.1: Instalar Docker Desktop
Docker Desktop es necesario para ejecutar Minikube con el controlador de Docker.

Paso 1.2: Instalar Minikube
Minikube crea un clúster local de Kubernetes en tu máquina.

Paso 1.3: Instalar kubectl
kubectl es la herramienta de línea de comandos de Kubernetes.

Paso 1.4: Iniciar el clúster de Minikube
Ahora crearemos e iniciaremos tu clúster local de Kubernetes.

Copiar
# Start Minikube with Docker driver and allocate resources
minikube start --driver=docker --cpus=4 --memory=4096 --disk-size=20g
 
# This will take a few minutes on first run
# Expected output: ✅ Done! kubectl is now configured to use "minikube" cluster
Explicar este código

Verificar que el clúster está en ejecución:

Copiar
# Check Minikube status
minikube status
 
# Check cluster info
kubectl cluster-info
 
# Check nodes
kubectl get nodes
 
# You should see a single node in "Ready" state
Explicar este código

Activar complementos útiles:

Copiar
# Enable metrics server (for monitoring)
minikube addons enable metrics-server
 
# Enable ingress (for HTTP routing)
minikube addons enable ingress
 
# Verify addons
minikube addons list
Explicar este código

💡 Consejos de solución de problemas:

Si Minikube no se inicia, intenta: minikube delete y luego minikube start de nuevo
Verifica que Docker esté en ejecución: docker ps
Verifica los recursos disponibles: docker system info
🚀 Parte 2: Instalar y Configurar ArgoCD
ArgoCD es una herramienta de entrega continua GitOps declarativa para Kubernetes.

Paso 2.1: Instalar ArgoCD
Copiar
# Create a dedicated namespace for ArgoCD
kubectl create namespace argocd
 
# Install ArgoCD
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
 
# Wait for all ArgoCD components to be ready (this may take 2-3 minutes)
kubectl wait --for=condition=ready pod -l app.kubernetes.io/name=argocd-server -n argocd --timeout=300s
 
# Verify installation
kubectl get pods -n argocd
Explicar este código

Verificar instalación: Deberías ver todos los pods de ArgoCD en estado "Running":

Copiar
NAME                                  READY   STATUS    RESTARTS   AGE
argocd-application-controller-0       1/1     Running   0          2m
argocd-dex-server-xxx                 1/1     Running   0          2m
argocd-redis-xxx                      1/1     Running   0          2m
argocd-repo-server-xxx                1/1     Running   0          2m
argocd-server-xxx                     1/1     Running   0          2m
Explicar este código

Paso 2.2: Acceder a la interfaz de usuario de ArgoCD
Copiar
# Port-forward ArgoCD server to localhost
kubectl port-forward svc/argocd-server -n argocd 8080:443 > /dev/null 2>&1 &
 
# Note: This runs in the background. To stop it later, find the process:
# ps aux | grep "port-forward"
# kill <PID>
Explicar este código

Obtener la contraseña inicial de administrador:

Copiar
# Retrieve the auto-generated password
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d && echo
Explicar este código

Acceder a ArgoCD:

Abre tu navegador en: https://localhost:8080
Acepta la advertencia del certificado autofirmado
Inicia sesión con:
Nombre de usuario: admin
Contraseña: (la salida del comando anterior)
🔒 Mejores Prácticas de Seguridad: Después del primer inicio de sesión, cambia la contraseña de administrador:

Copiar
# Install ArgoCD CLI (optional but recommended)
# macOS
brew install argocd
 
# Linux
curl -sSL -o argocd-linux-amd64 https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
sudo install -m 555 argocd-linux-amd64 /usr/local/bin/argocd
 
# Login via CLI
argocd login localhost:8080
 
# Change password
argocd account update-password
Explicar este código

📦 Parte 3: Crear Tu Repositorio GitOps
Ahora vamos a crear el repositorio Git que será nuestra única fuente de verdad.

Paso 3.1: Crear Repositorio en GitHub
Ve a https://github.com e inicia sesión
Haz clic en "New repository"
Nómbralo: k8s-gitops-demo
Descripción: "GitOps lab for Kubernetes deployments"
Mantenlo Público (o Privado si lo prefieres)
Inicializa con un README: ✅
Haz clic en "Create repository"
Paso 3.2: Clonar y Configurar la Estructura del Repositorio
Copiar
# Clone your repository
cd ~/Desktop  # or your preferred working directory
git clone https://github.com/<YOUR-USERNAME>/k8s-gitops-demo.git
cd k8s-gitops-demo
 
# Create the folder structure
mkdir -p base
mkdir -p overlays/{dev,staging,prod}
 
# Verify structure
tree .
# or use: find . -type d
Explicar este código

Estructura esperada:

Copiar
k8s-gitops-demo/
├── README.md
├── base/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── kustomization.yaml
└── overlays/
    ├── dev/
    │   ├── kustomization.yaml
    │   └── replica-patch.yaml
    ├── staging/
    │   ├── kustomization.yaml
    │   └── replica-patch.yaml
    └── prod/
        ├── kustomization.yaml
        └── replica-patch.yaml
Explicar este código

Paso 3.3: Crear Manifiestos Base de Kubernetes
Estas son las configuraciones compartidas utilizadas en todos los entornos.

Crear base/deployment.yaml:

Copiar
cat > base/deployment.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
  labels:
    app: webapp
spec:
  replicas: 2  # default replica count
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
      - name: webapp
        image: nginxdemos/hello:latest  # Simple demo app
        ports:
        - containerPort: 80
        resources:
          requests:
            memory: "64Mi"
            cpu: "50m"
          limits:
            memory: "128Mi"
            cpu: "100m"
        livenessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 5
EOF
Explicar este código

Crear base/service.yaml:

Copiar
cat > base/service.yaml << 'EOF'
apiVersion: v1
kind: Service
metadata:
  name: webapp-service
  labels:
    app: webapp
spec:
  selector:
    app: webapp
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
  type: ClusterIP
EOF
Explicar este código

Crear base/kustomization.yaml:

Copiar
cat > base/kustomization.yaml << 'EOF'
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
 
resources:
  - deployment.yaml
  - service.yaml
 
commonLabels:
  app: webapp
  managed-by: argocd
EOF
Explicar este código

Verificar configuración base:

Copiar
# Test building the base configuration
kubectl kustomize base/
 
# You should see the deployment and service YAML output
Explicar este código

Step 3.4: Crear Overlays Específicos por Entorno
Ahora crearemos parches específicos para cada entorno.

📝 Dev Environment:

Copiar
cat > overlays/dev/kustomization.yaml << 'EOF'
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
 
namespace: dev
 
namePrefix: dev-
 
bases:
  - ../../base
 
patchesStrategicMerge:
  - replica-patch.yaml
 
commonLabels:
  environment: dev
EOF
Explicar este código

Copiar
cat > overlays/dev/replica-patch.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
spec:
  replicas: 1  # Dev uses fewer replicas for resource efficiency
EOF
Explicar este código

🔧 Staging Environment:

Copiar
cat > overlays/staging/kustomization.yaml << 'EOF'
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
 
namespace: staging
 
namePrefix: staging-
 
bases:
  - ../../base
 
patchesStrategicMerge:
  - replica-patch.yaml
 
commonLabels:
  environment: staging
EOF
Explicar este código

Copiar
cat > overlays/staging/replica-patch.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
spec:
  replicas: 2  # Staging mirrors production-like setup
EOF
Explicar este código

🚀 Production Environment:

Copiar
cat > overlays/prod/kustomization.yaml << 'EOF'
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
 
namespace: prod
 
namePrefix: prod-
 
bases:
  - ../../base
 
patchesStrategicMerge:
  - replica-patch.yaml
 
commonLabels:
  environment: prod
EOF
Explicar este código

Copiar
cat > overlays/prod/replica-patch.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
spec:
  replicas: 3  # Production needs high availability
EOF
Explicar este código

Verificar todos los overlays:

Copiar
# Test each overlay
kubectl kustomize overlays/dev/
kubectl kustomize overlays/staging/
kubectl kustomize overlays/prod/
 
# Check that each has the correct replica count and namespace
Explicar este código

Step 3.5: Commit and Push a GitHub
Copiar
# Add all files
git add .
 
# Commit with a descriptive message
git commit -m "Initial GitOps structure with base and environment overlays"
 
# Push to GitHub
git push origin main
Explicar este código

Verificar en GitHub:

Ve a tu repositorio: https://github.com/<YOUR-USERNAME>/k8s-gitops-demo
Deberías ver todas las carpetas y archivos que creaste
🎨 Parte 4: Configurar Aplicaciones ArgoCD
Ahora conectaremos ArgoCD a tu repositorio Git para habilitar la automatización de GitOps.

Step 4.1: Crear Namespaces de Kubernetes
ArgoCD se desplegará en estos namespaces:

Copiar
# Create namespaces for each environment
kubectl create namespace dev
kubectl create namespace staging
kubectl create namespace prod
 
# Verify
kubectl get namespaces | grep -E "dev|staging|prod"
Explicar este código

Step 4.2: Crear ArgoCD Application para el Entorno Dev
Crea un manifiesto de ArgoCD Application que observe tu repositorio Git:

Copiar
cat > argocd-app-dev.yaml << 'EOF'
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: webapp-dev
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: default
  
  source:
    repoURL: https://github.com/<YOUR-USERNAME>/k8s-gitops-demo
    targetRevision: main
    path: overlays/dev
  
  destination:
    server: https://kubernetes.default.svc
    namespace: dev
  
  syncPolicy:
    automated:
      prune: true       # Delete resources removed from Git
      selfHeal: true    # Revert manual changes
      allowEmpty: false
    syncOptions:
      - CreateNamespace=true
    retry:
      limit: 5
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
EOF
Explicar este código

Aplicar la configuración de la aplicación:

Copiar
kubectl apply -f argocd-app-dev.yaml
 
# Verify the application was created
kubectl get application -n argocd
Explicar este código

Step 4.3: Verificar el Despliegue en el Entorno Dev
Opción 1: ArgoCD UI

Ve a https://localhost:8080
Deberías ver la aplicación webapp-dev
Haz clic en ella para ver los detalles del despliegue
Observa cómo ArgoCD sincroniza tu aplicación
Opción 2: CLI

Copiar
# Watch application sync status
argocd app get webapp-dev
 
# Watch in real-time
argocd app wait webapp-dev --health
Explicar este código

Opción 3: kubectl

Copiar
# Watch pods being created
kubectl get pods -n dev -w
 
# Check deployment status
kubectl get deployments -n dev
 
# Check service
kubectl get services -n dev
Explicar este código

Resultado esperado:

Copiar
NAME                          READY   STATUS    RESTARTS   AGE
dev-webapp-xxxxxxxxxx-xxxxx   1/1     Running   0          1m
Explicar este código

Step 4.4: Crear Aplicaciones ArgoCD para Staging y Producción
Staging Application:

Copiar
cat > argocd-app-staging.yaml << 'EOF'
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: webapp-staging
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: default
  source:
    repoURL: https://github.com/<YOUR-USERNAME>/k8s-gitops-demo
    targetRevision: main
    path: overlays/staging
  destination:
    server: https://kubernetes.default.svc
    namespace: staging
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
      allowEmpty: false
    syncOptions:
      - CreateNamespace=true
EOF
Explicar este código

Copiar
kubectl apply -f argocd-app-staging.yaml
Explicar este código

Production Application:

Copiar
cat > argocd-app-prod.yaml << 'EOF'
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: webapp-prod
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: default
  source:
    repoURL: https://github.com/<YOUR-USERNAME>/k8s-gitops-demo
    targetRevision: main
    path: overlays/prod
  destination:
    server: https://kubernetes.default.svc
    namespace: prod
  syncPolicy:
    # Production uses manual sync for safety
    syncOptions:
      - CreateNamespace=true
    retry:
      limit: 5
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
EOF
 
kubectl apply -f argocd-app-prod.yaml
Explicar este código

Note: Producción no tiene automated en syncPolicy, lo que significa que los despliegues deben ser sincronizados manualmente para mayor seguridad.

Sincronizar producción manualmente:

Copiar
# Via CLI
argocd app sync webapp-prod
 
# Or click "Sync" button in ArgoCD UI
Explicar este código

Verificar despliegues en staging y producción:

Copiar
# Check all applications
argocd app list
 
# Check pods in all namespaces
kubectl get pods -A | grep webapp
 
# Expected: 1 pod in dev, 2 in staging, 3 in prod
Explicar este código

🔄 Parte 5: Experimentar GitOps en Acción
Ahora veamos cómo funciona la automatización de GitOps haciendo cambios a través de Git.

Paso 5.1: Actualizar la Aplicación en Dev
Vamos a cambiar el número de réplicas en el entorno dev:

Copiar
cd ~/Desktop/k8s-gitops-demo
 
# Edit the dev replica patch
cat > overlays/dev/replica-patch.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
spec:
  replicas: 2  # Scale up dev environment
EOF
 
# Commit and push
git add overlays/dev/replica-patch.yaml
git commit -m "Scale dev environment to 2 replicas"
git push origin main
Explicar este código

Revisar ArgoCD sincronizando automáticamente:

Copiar
# Watch the sync in real-time
kubectl get pods -n dev -w
 
# After ~30 seconds, you should see a second pod being created
Explicar este código

Revisar estado en ArgoCD:

La aplicación webapp-dev debería mostrar "Syncing" luego "Synced"
Verás el cambio en el recuento de réplicas
Paso 5.2: Probar la Auto-Reparación
GitOps asegura que el clúster coincida con Git. Vamos a probar esto haciendo un cambio manual:

Copiar
# Manually scale down the deployment (bypassing Git)
kubectl scale deployment dev-webapp -n dev --replicas=0
 
# Watch what happens
kubectl get pods -n dev -w
Explicar este código

Resultado esperado:

Los pods son eliminados
Dentro de ~30 segundos, ArgoCD detecta la desviación
ArgoCD restaura automáticamente a 2 réplicas (como se declara en Git)
Los pods son recreados
Esto demuestra el principio de GitOps: ¡Git es la única fuente de verdad!

Paso 5.3: Agregar un ConfigMap
Vamos a agregar datos de configuración a nuestra aplicación:

Crear ConfigMap base:

Copiar
cat > base/configmap.yaml << 'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: webapp-config
data:
  APP_ENV: "base"
  LOG_LEVEL: "info"
  FEATURE_FLAG: "disabled"
EOF
Explicar este código

Actualizar base/kustomization.yaml:

Copiar
cat > base/kustomization.yaml << 'EOF'
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
 
resources:
  - deployment.yaml
  - service.yaml
  - configmap.yaml
 
commonLabels:
  app: webapp
  managed-by: argocd
EOF
Explicar este código

Actualizar base/deployment.yaml para usar el ConfigMap:

Copiar
cat > base/deployment.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
  labels:
    app: webapp
spec:
  replicas: 2
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
      - name: webapp
        image: nginxdemos/hello:latest
        ports:
        - containerPort: 80
        envFrom:
        - configMapRef:
            name: webapp-config
        resources:
          requests:
            memory: "64Mi"
            cpu: "50m"
          limits:
            memory: "128Mi"
            cpu: "100m"
        livenessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 5
EOF
Explicar este código

Crear ConfigMap específico para Dev:

Copiar
# Dev environment
cat > overlays/dev/configmap-patch.yaml << 'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: webapp-config
data:
  APP_ENV: "development"
  LOG_LEVEL: "debug"
  FEATURE_FLAG: "enabled"
EOF
 
# Update dev kustomization
cat > overlays/dev/kustomization.yaml << 'EOF'
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
 
namespace: dev
namePrefix: dev-
 
bases:
  - ../../base
 
patchesStrategicMerge:
  - replica-patch.yaml
  - configmap-patch.yaml
 
commonLabels:
  environment: dev
EOF
Explicar este código

Commit and push:

Copiar
git add .
git commit -m "Add ConfigMap with environment-specific configuration"
git push origin main
 
# Watch ArgoCD deploy the changes
kubectl get configmaps -n dev
kubectl describe configmap dev-webapp-config -n dev
Explicar este código

🎯 Parte 6: Promoción de Cambios
Ahora vamos a practicar la promoción de cambios a través de entornos.

Paso 6.1: Promover a Staging
Después de validar en dev, promueve los cambios del ConfigMap a staging:

Copiar
# Copiar el parche del ConfigMap de dev a staging
cp overlays/dev/configmap-patch.yaml overlays/staging/configmap-patch.yaml
 
# Update values for staging
cat > overlays/staging/configmap-patch.yaml << 'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: webapp-config
data:
  APP_ENV: "staging"
  LOG_LEVEL: "info"
  FEATURE_FLAG: "enabled"
EOF
 
# Update staging kustomization
cat > overlays/staging/kustomization.yaml << 'EOF'
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
 
namespace: staging
namePrefix: staging-
 
bases:
  - ../../base
 
patchesStrategicMerge:
  - replica-patch.yaml
  - configmap-patch.yaml
 
commonLabels:
  environment: staging
EOF
 
# Create a promotion branch
git checkout -b promote-to-staging
 
# Commit the changes
git add overlays/staging/
git commit -m "Promote ConfigMap changes to staging"
 
# Push and create PR
git push origin promote-to-staging
Explicar este código

Crear Pull Request on GitHub:

Ve a tu repositorio en GitHub
Haz clic en "Compare & pull request"
Título: "Promote ConfigMap to Staging"
Descripción: "Adding environment configuration to staging"
Haz clic en "Create pull request"
Revisa los cambios
Haz clic en "Merge pull request"
Sincronización de staging:

Copiar
# Switch back to main and pull changes
git checkout main
git pull origin main
 
# Watch staging update
kubectl get pods -n staging -w
kubectl get configmap -n staging
Explicar este código

Paso 6.2: Promover a Producción
Producción requiere una revisión manual antes de la sincronización.

Copiar
# Copy staging changes to prod
cp overlays/staging/configmap-patch.yaml overlays/prod/configmap-patch.yaml
 
# Update for production
cat > overlays/prod/configmap-patch.yaml << 'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: webapp-config
data:
  APP_ENV: "production"
  LOG_LEVEL: "warn"
  FEATURE_FLAG: "enabled"
EOF
 
# Update prod kustomization
cat > overlays/prod/kustomization.yaml << 'EOF'
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
 
namespace: prod
namePrefix: prod-
 
bases:
  - ../../base
 
patchesStrategicMerge:
  - replica-patch.yaml
  - configmap-patch.yaml
 
commonLabels:
  environment: prod
EOF
 
# Create promotion branch
git checkout -b promote-to-prod
git add overlays/prod/
git commit -m "Promote ConfigMap to production"
git push origin promote-to-prod
Explicar este código

Crear PR for Production:

Crear PR en GitHub
Solicitar revisión de un miembro del equipo (o auto-revisión para el laboratorio)
Después de la aprobación, fusionar PR
Sincronización manual a producción:

Copiar
git checkout main
git pull origin main
 
# Production won't auto-sync, must approve manually
argocd app sync webapp-prod
 
# Or use UI: Click "Sync" button for webapp-prod
 
# Verify
kubectl get configmap -n prod
kubectl describe configmap prod-webapp-config -n prod
Explicar este código

🧪 Parte 7: Pruebas y Validación
Paso 7.1: Acceder a tus Aplicaciones
Port-forward para probar cada entorno:

Copiar
# Dev environment
kubectl port-forward svc/dev-webapp-service 8081:80 -n dev &
 
# Staging environment
kubectl port-forward svc/staging-webapp-service 8082:80 -n staging &
 
# Production environment
kubectl port-forward svc/prod-webapp-service 8083:80 -n prod &
Explicar este código

Test en navegador:

Dev: http://localhost:8081
Staging: http://localhost:8082
Production: http://localhost:8083
Paso 7.2: Verificar los Principios de GitOps
✅ Configuración Declarativa:

Copiar
# All configuration is declarative YAML
cat base/deployment.yaml
cat overlays/prod/kustomization.yaml
Explicar este código

✅ Git as Single Source of Truth:

Copiar
# Check Git history
git log --oneline --graph --all
 
# Every change is tracked
git log --follow overlays/prod/replica-patch.yaml
Explicar este código

✅ Sincronización Automática:

Copiar
# Check ArgoCD sync status
argocd app list
 
# Verify all apps are in sync
argocd app get webapp-dev
argocd app get webapp-staging
argocd app get webapp-prod
Explicar este código

📊 Parte 8: Monitoreo y Solución de Problemas
Paso 8.1: Salud de la Aplicación ArgoCD
Copiar
# Check application health
argocd app get webapp-dev --refresh
 
# View sync history
argocd app history webapp-dev
 
# View application logs
argocd app logs webapp-dev
Explicar este código

Paso 8.2: Problemas Comunes y Soluciones
Problema: Aplicación atascada en estado "Progressing"

Copiar
# Check application details
argocd app get webapp-dev
 
# Check events
kubectl get events -n dev --sort-by='.lastTimestamp'
 
# Check pod logs
kubectl logs -l app=webapp -n dev
Explicar este código

Problema: Aplicación fuera de sincronización

Copiar
# Check diff between Git and cluster
argocd app diff webapp-dev
 
# Force sync
argocd app sync webapp-dev --force
 
# Or use hard refresh
argocd app get webapp-dev --hard-refresh
Explicar este código

Problema: Self-heal no funciona

Copiar
# Check sync policy
kubectl get application webapp-dev -n argocd -o yaml | grep -A 5 syncPolicy
 
# Manually trigger sync
argocd app sync webapp-dev
Explicar este código

🎓 Parte 9: Desafíos Avanzados (Opcional)
Desafío 1: Agregar Comprobaciones de Salud
Agrega comprobaciones de salud personalizadas a tu despliegue.

Desafío 2: Implementar Ingress
Expón tus aplicaciones utilizando Kubernetes Ingress en lugar de port-forwarding.

Copiar
# Enable ingress addon
minikube addons enable ingress
 
# Create ingress resource
cat > base/ingress.yaml << 'EOF'
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: webapp-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
  - http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: webapp-service
            port:
              number: 80
EOF
Explicar este código

🧹 Parte 10: Cleanup
Cuando hayas terminado el laboratorio, limpia tu entorno:

Copiar
# Stop port-forwards
pkill -f "port-forward"
 
# Delete ArgoCD applications
kubectl delete application webapp-dev -n argocd
kubectl delete application webapp-staging -n argocd
kubectl delete application webapp-prod -n argocd
 
# Delete namespaces
kubectl delete namespace dev staging prod
 
# Optional: Delete ArgoCD entirely
kubectl delete namespace argocd
 
# Stop Minikube
minikube stop
 
# Optional: Delete Minikube cluster (removes all data)
minikube delete
Explicar este código

📝 Entregables del Laboratorio
Para completar este laboratorio, envía lo siguiente:

URL del Repositorio de GitHub

Enlace a tu repositorio k8s-gitops-demo
Screenshots:

ArgoCD UI mostrando las tres aplicaciones (dev, staging, prod)
Salida de kubectl get pods -A mostrando los pods en ejecución
Una fusión de PR exitosa para la promoción
Git Commit History:

Al menos 5 commits significativos que muestren la progresión a través del laboratorio
🎯 Learning Outcomes Checklist
By completing this lab, you should be able to:

 Install and configure Minikube for local Kubernetes development
 Deploy and configure ArgoCD as a GitOps operator
 Create declarative Kubernetes manifests with proper structure
 Use Kustomize to manage environment-specific configurations
 Implement Git-based deployment workflows
 Promote applications across environments using PRs
 Monitor application health and sync status
 Understand and demonstrate ArgoCD's self-healing capabilities
 Troubleshoot common GitOps deployment issues
💡 Tips for Success
Take your time - GitOps has many moving parts, don't rush
Use the ArgoCD UI - Visual feedback helps understanding
Check Git history often - See how changes flow through Git
Experiment - Try breaking things to see self-healing in action
Ask questions - GitOps concepts can be complex at first
🐛 Troubleshooting Common Issues
Issue	Solution
Minikube won't start	Ensure Docker is running; try minikube delete then restart
ArgoCD UI not accessible	Check port-forward is running; verify ArgoCD pods are ready
Application not syncing	Check GitHub repo URL is correct; verify network connectivity
Pods stuck in Pending	Check resource quotas; verify node has capacity
ConfigMap changes not applied	Pods may need restart; delete pods to force recreation
Need help? Check the ArgoCD logs:

Copiar
kubectl logs -n argocd -l app.kubernetes.io/name=argocd-server
Explicar este código

Good luck with your GitOps journey! 🚀