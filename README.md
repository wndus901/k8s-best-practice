# 💻 Kubernetes 실무 활용 예제

Kubernetes는 실제 운영 환경에서 **무중단 배포, 자동 확장, 자원 관리**를 위해 광범위하게 사용됩니다.  
아래는 실무에서 자주 활용되는 대표적인 예제입니다.

---

## 1. 무중단 서비스 배포 (Rolling Update)

애플리케이션을 업데이트할 때 서비스 **다운타임 없이** 새로운 버전으로 전환하는 방법입니다.  
사용자는 서비스 중단을 전혀 느끼지 못하며, 문제가 발생하면 쉽게 **롤백**할 수 있습니다.

### 📌 주요 개념
- **Deployment**: Pod 상태를 관리하고, 업데이트 전략 정의  
- **RollingUpdate**: 구 버전 Pod를 하나씩 교체하는 전략  
- **maxSurge**: 업데이트 중 기존 Pod 개수 대비 추가 생성 가능한 Pod 개수  
- **maxUnavailable**: 업데이트 중 일시적으로 비활성화될 수 있는 Pod 개수  

### 📝 예제 Manifest
```yaml
# deploy-rolling-update.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app-deployment
  labels:
    app: my-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: my-app-container
        image: my-registry/my-app:v2.0 # 새로운 이미지 태그
```
## 2. 서비스 자동 확장 (Horizontal Pod Autoscaler, HPA)

애플리케이션의 CPU, 메모리 또는 **커스텀 지표**를 모니터링하여 Pod 개수를 자동으로 늘리거나 줄입니다.  
이를 통해 **트래픽 부하 대응** 및 **자원 효율적 활용**이 가능합니다.

### 📌 주요 개념
- **HorizontalPodAutoscaler**: Pod 자동 스케일링 정책 정의  
- **minReplicas**: 최소 Pod 개수  
- **maxReplicas**: 최대 Pod 개수  
- **target**: 확장 기준 지표 (예: `averageUtilization: 80`)  

### 📝 예제 Manifest
```yaml
# hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: my-app-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app-deployment
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 80 # CPU 사용률이 80%를 초과하면 Pod를 추가
        ports:
        - containerPort: 8080
```
## 3. 클러스터 관리 자동화 및 보안

Kubernetes의 내장 기능을 활용하여 **운영 자동화**와 **보안 강화**를 실현할 수 있습니다.

### 📌 주요 개념
- **LivenessProbe**: 컨테이너 상태를 주기적으로 확인 → 실패 시 자동 재시작  
- **ReadinessProbe**: 컨테이너가 트래픽을 받을 준비가 되었는지 확인  
- **Secret**: DB 비밀번호, API 키 같은 민감 정보를 안전하게 저장 및 관리  
- **ConfigMap**: 환경 설정 데이터를 키-값 형태로 저장하고 애플리케이션과 분리  

### 📝 예제 Manifest
```yaml
# probes-and-secret.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: probe-example-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: probe-example
  template:
    metadata:
      labels:
        app: probe-example
    spec:
      containers:
      - name: my-app-container
        image: my-registry/my-app:v1.0
        ports:
        - containerPort: 8080
        livenessProbe:
          httpGet:
            path: /healthz # 컨테이너 상태 확인 경로
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 5
        readinessProbe:
          httpGet:
            path: /readiness # 트래픽 준비 상태 확인 경로
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 5
        env:
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: my-db-credentials # Secret 리소스에서 값 참조
              key: password
---
# my-db-credentials.yaml (민감 정보는 별도 파일로 관리)
apiVersion: v1
kind: Secret
metadata:
  name: my-db-credentials
type: Opaque
stringData:
  password: my-secure-password
```
