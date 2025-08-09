# Kubernetes CIS Benchmark 완전 가이드

## 목차
1. [CIS Benchmark 개요](#cis-benchmark-개요)
2. [Kubernetes CIS Benchmark란?](#kubernetes-cis-benchmark란)
3. [주요 보안 영역](#주요-보안-영역)
4. [kube-bench 도구](#kube-bench-도구)
5. [설치 및 실행](#설치-및-실행)
6. [주요 검사 항목](#주요-검사-항목)
7. [결과 해석 및 대응](#결과-해석-및-대응)
8. [자동화 및 CI/CD 통합](#자동화-및-cicd-통합)
9. [모범 사례](#모범-사례)
10. [관련 도구 및 리소스](#관련-도구-및-리소스)

---

## CIS Benchmark 개요

### CIS(Center for Internet Security)란?
- **비영리 조직**: 사이버 보안 모범 사례를 개발하고 공유
- **CIS Controls**: 사이버 보안 위험을 줄이기 위한 우선순위 기반 보안 조치
- **CIS Benchmarks**: 시스템 및 소프트웨어의 보안 구성 가이드라인

### CIS Benchmark의 특징
- **합의 기반**: 전 세계 보안 전문가들의 협업으로 개발
- **무료 제공**: 누구나 다운로드하여 사용 가능
- **정기 업데이트**: 새로운 위협과 기술 변화에 맞춰 지속적으로 업데이트
- **실용적**: 실제 환경에서 적용 가능한 구체적인 가이드라인 제공

---

## Kubernetes CIS Benchmark란?

### 정의
Kubernetes CIS Benchmark는 Kubernetes 클러스터의 보안 구성을 평가하고 강화하기 위한 **표준화된 보안 가이드라인**입니다.

### 목적
- **보안 취약점 최소화**: 잘못된 구성으로 인한 보안 위험 감소
- **규정 준수**: 다양한 보안 표준 및 규정 요구사항 충족
- **일관성 확보**: 조직 내 모든 Kubernetes 클러스터의 일관된 보안 수준 유지
- **자동화 지원**: 보안 검사 및 모니터링 자동화 기반 제공

### 적용 범위
- **Master Node Components**: API Server, etcd, Controller Manager, Scheduler
- **Worker Node Components**: kubelet, kube-proxy
- **Network Policies**: 네트워크 보안 정책
- **Pod Security**: 파드 보안 컨텍스트 및 정책
- **RBAC**: 역할 기반 접근 제어

---

## 주요 보안 영역

### 1. Master Node 보안
#### API Server 보안
- **인증 및 권한 부여**: 강력한 인증 메커니즘 구현
- **TLS 암호화**: 모든 통신에 TLS 적용
- **감사 로깅**: 모든 API 요청에 대한 상세한 로그 기록
- **보안 포트**: 안전하지 않은 포트 비활성화

#### etcd 보안
- **데이터 암호화**: 저장 데이터 및 전송 데이터 암호화
- **접근 제어**: etcd에 대한 접근 권한 엄격히 제한
- **백업 보안**: 백업 데이터의 안전한 저장 및 관리

#### Controller Manager & Scheduler
- **서비스 계정 토큰**: 자동 마운트 비활성화
- **보안 바인딩**: 안전한 주소에만 바인딩
- **권한 최소화**: 필요한 최소 권한만 부여

### 2. Worker Node 보안
#### kubelet 보안
- **인증서 기반 인증**: 클라이언트 인증서 검증
- **읽기 전용 포트**: 익명 접근 방지
- **컨테이너 런타임**: 보안 강화된 런타임 사용

#### 파일 시스템 보안
- **파일 권한**: 중요 파일의 적절한 권한 설정
- **소유권**: 올바른 사용자/그룹 소유권 설정
- **디렉터리 보안**: 중요 디렉터리의 접근 제한

### 3. 네트워크 보안
#### Network Policies
- **기본 거부**: 모든 트래픽을 기본적으로 차단
- **최소 권한**: 필요한 통신만 허용
- **세분화된 제어**: 네임스페이스, 파드, 포트 수준의 세밀한 제어

#### Service Mesh
- **mTLS**: 서비스 간 상호 TLS 인증
- **트래픽 암호화**: 모든 내부 통신 암호화
- **정책 적용**: 중앙화된 보안 정책 관리

---

## kube-bench 도구

### kube-bench란?
**kube-bench**는 Kubernetes 클러스터가 CIS Kubernetes Benchmark에 정의된 보안 검사를 통과하는지 확인하는 오픈소스 도구입니다.

### 주요 특징
- **자동화된 검사**: 수백 개의 보안 검사를 자동으로 실행
- **상세한 보고서**: 각 검사 항목에 대한 상세한 결과 제공
- **다양한 출력 형식**: JSON, YAML, JUnit 등 다양한 형식 지원
- **커스터마이징**: 조직의 요구사항에 맞게 검사 항목 조정 가능

### 지원하는 Kubernetes 배포판
- **일반 Kubernetes**: kubeadm으로 설치된 클러스터
- **Amazon EKS**: AWS의 관리형 Kubernetes 서비스
- **Google GKE**: Google Cloud의 관리형 Kubernetes 서비스
- **Azure AKS**: Microsoft Azure의 관리형 Kubernetes 서비스
- **OpenShift**: Red Hat의 Kubernetes 플랫폼
- **Rancher**: Rancher Labs의 Kubernetes 관리 플랫폼

---

## 설치 및 실행

### 1. 바이너리 직접 다운로드
```bash
# 최신 버전 다운로드
curl -L https://github.com/aquasecurity/kube-bench/releases/latest/download/kube-bench_linux_amd64.tar.gz -o kube-bench.tar.gz

# 압축 해제
tar -xvf kube-bench.tar.gz

# 실행 권한 부여
chmod +x kube-bench

# 실행
./kube-bench
```

### 2. Docker 컨테이너로 실행
```bash
# Master Node에서 실행
docker run --pid=host -v /etc:/etc:ro -v /var:/var:ro -t aquasec/kube-bench:latest master --version 1.23

# Worker Node에서 실행
docker run --pid=host -v /etc:/etc:ro -v /var:/var:ro -t aquasec/kube-bench:latest node --version 1.23
```

### 3. Kubernetes Job으로 실행
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: kube-bench
spec:
  template:
    spec:
      hostPID: true
      nodeSelector:
        node-role.kubernetes.io/master: ""
      tolerations:
      - key: node-role.kubernetes.io/master
        operator: Exists
        effect: NoSchedule
      containers:
      - name: kube-bench
        image: aquasec/kube-bench:latest
        command: ["kube-bench"]
        args: ["master", "--version", "1.23"]
        volumeMounts:
        - name: var-lib-etcd
          mountPath: /var/lib/etcd
          readOnly: true
        - name: var-lib-kubelet
          mountPath: /var/lib/kubelet
          readOnly: true
        - name: etc-systemd
          mountPath: /etc/systemd
          readOnly: true
        - name: etc-kubernetes
          mountPath: /etc/kubernetes
          readOnly: true
        - name: usr-bin
          mountPath: /usr/local/mount-from-host/bin
          readOnly: true
      restartPolicy: Never
      volumes:
      - name: var-lib-etcd
        hostPath:
          path: "/var/lib/etcd"
      - name: var-lib-kubelet
        hostPath:
          path: "/var/lib/kubelet"
      - name: etc-systemd
        hostPath:
          path: "/etc/systemd"
      - name: etc-kubernetes
        hostPath:
          path: "/etc/kubernetes"
      - name: usr-bin
        hostPath:
          path: "/usr/bin"
```

### 4. Helm Chart로 설치
```bash
# Helm 저장소 추가
helm repo add aqua https://aquasecurity.github.io/helm-charts/
helm repo update

# kube-bench 설치
helm install kube-bench aqua/kube-bench
```

---

## 주요 검사 항목

### Master Node 검사 항목

#### 1. API Server 구성 (1.2.x)
```bash
# 예시 검사 항목들
1.2.1  - API Server의 익명 인증 비활성화 확인
1.2.2  - 기본 인증 비활성화 확인
1.2.3  - DenyServiceExternalIPs 어드미션 컨트롤러 활성화
1.2.4  - kubelet 클라이언트 인증서 및 키 파일 설정
1.2.5  - kubelet 인증서 권한 확인
```

#### 2. etcd 구성 (2.x)
```bash
2.1    - etcd 인증서 파일 권한 확인
2.2    - etcd 키 파일 권한 확인
2.3    - etcd 피어 인증서 파일 권한 확인
2.4    - etcd 피어 키 파일 권한 확인
2.5    - etcd 소유권 확인
```

### Worker Node 검사 항목

#### 1. kubelet 구성 (4.2.x)
```bash
4.2.1  - kubelet 익명 인증 비활성화
4.2.2  - kubelet 권한 부여 모드 설정
4.2.3  - kubelet 클라이언트 CA 파일 설정
4.2.4  - kubelet 읽기 전용 포트 비활성화
4.2.5  - kubelet 스트리밍 연결 유휴 시간 초과 설정
```

#### 2. 파일 권한 (4.1.x)
```bash
4.1.1  - kubelet 서비스 파일 권한 (644 이하)
4.1.2  - kubelet 서비스 파일 소유권 (root:root)
4.1.3  - 프록시 kubeconfig 파일 권한 (644 이하)
4.1.4  - 프록시 kubeconfig 파일 소유권 (root:root)
```

### 정책 및 절차 (5.x)
```bash
5.1.1  - RBAC 사용 확인
5.1.2  - 클러스터 관리자 역할 최소화
5.1.3  - 기본 서비스 계정 사용 최소화
5.1.4  - 서비스 계정 토큰 자동 마운트 비활성화
5.2.1  - Pod Security Standards 적용
5.3.1  - CNI 플러그인이 네트워크 정책을 지원하는지 확인
```

---

## 결과 해석 및 대응

### 결과 분류
kube-bench는 각 검사 항목을 다음과 같이 분류합니다:

#### PASS (통과)
- ✅ **의미**: 해당 보안 검사를 통과
- **조치**: 현재 구성 유지

#### FAIL (실패)
- ❌ **의미**: 보안 취약점이 발견됨
- **조치**: 즉시 수정 필요

#### WARN (경고)
- ⚠️ **의미**: 수동 확인이 필요한 항목
- **조치**: 관리자가 직접 확인 후 판단

#### INFO (정보)
- ℹ️ **의미**: 참고용 정보
- **조치**: 필요에 따라 검토

### 우선순위 기반 대응 전략

#### 1. 높은 우선순위 (즉시 수정)
- API Server 익명 접근 허용
- etcd 데이터 암호화 미적용
- kubelet 읽기 전용 포트 활성화
- 기본 서비스 계정 사용

#### 2. 중간 우선순위 (단기간 내 수정)
- 파일 권한 설정 오류
- 네트워크 정책 미적용
- 감사 로깅 미설정
- 컨테이너 보안 컨텍스트 미설정

#### 3. 낮은 우선순위 (장기 계획)
- 문서화 및 절차 개선
- 모니터링 강화
- 교육 및 훈련

### 수정 예시

#### API Server 익명 인증 비활성화
```yaml
# /etc/kubernetes/manifests/kube-apiserver.yaml
apiVersion: v1
kind: Pod
metadata:
  name: kube-apiserver
spec:
  containers:
  - command:
    - kube-apiserver
    - --anonymous-auth=false  # 추가
    - --enable-admission-plugins=NodeRestriction,PodSecurityPolicy  # 수정
    name: kube-apiserver
```

#### kubelet 구성 수정
```yaml
# /var/lib/kubelet/config.yaml
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
authentication:
  anonymous:
    enabled: false  # 익명 인증 비활성화
  webhook:
    enabled: true   # 웹훅 인증 활성화
authorization:
  mode: Webhook     # 권한 부여 모드 설정
readOnlyPort: 0     # 읽기 전용 포트 비활성화
```

---

## 자동화 및 CI/CD 통합

### 1. GitHub Actions 통합
```yaml
name: Kubernetes Security Scan
on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  kube-bench:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v2
    
    - name: Run kube-bench
      run: |
        docker run --rm -v $PWD:/host aquasec/kube-bench:latest \
          --config-dir /host/kube-bench-config \
          --outputfile /host/results.json \
          --json
    
    - name: Upload results
      uses: actions/upload-artifact@v2
      with:
        name: kube-bench-results
        path: results.json
```

### 2. Jenkins Pipeline 통합
```groovy
pipeline {
    agent any
    
    stages {
        stage('Kubernetes Security Scan') {
            steps {
                script {
                    sh '''
                        docker run --rm \
                          -v /etc:/etc:ro \
                          -v /var:/var:ro \
                          -v $WORKSPACE:/workspace \
                          aquasec/kube-bench:latest \
                          --outputfile /workspace/kube-bench-results.json \
                          --json
                    '''
                }
            }
        }
        
        stage('Process Results') {
            steps {
                script {
                    def results = readJSON file: 'kube-bench-results.json'
                    def failedTests = results.Controls.findAll { 
                        it.tests.any { test -> test.results.any { result -> result.status == 'FAIL' } }
                    }
                    
                    if (failedTests.size() > 0) {
                        error("Security vulnerabilities found: ${failedTests.size()} failed controls")
                    }
                }
            }
        }
    }
    
    post {
        always {
            archiveArtifacts artifacts: 'kube-bench-results.json', fingerprint: true
            publishHTML([
                allowMissing: false,
                alwaysLinkToLastBuild: true,
                keepAll: true,
                reportDir: '.',
                reportFiles: 'kube-bench-results.json',
                reportName: 'Kube-bench Security Report'
            ])
        }
    }
}
```

### 3. 정기적인 스캔 설정
```yaml
# CronJob으로 정기 스캔 설정
apiVersion: batch/v1
kind: CronJob
metadata:
  name: kube-bench-cronjob
spec:
  schedule: "0 2 * * *"  # 매일 오전 2시 실행
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: kube-bench
            image: aquasec/kube-bench:latest
            command:
            - sh
            - -c
            - |
              kube-bench --json > /tmp/results.json
              # 결과를 외부 시스템으로 전송하는 로직 추가
              curl -X POST -H "Content-Type: application/json" \
                -d @/tmp/results.json \
                https://your-monitoring-system.com/api/security-scan
          restartPolicy: OnFailure
```

---

## 모범 사례

### 1. 정기적인 스캔 실시
- **일일 스캔**: 프로덕션 환경에서 매일 자동 스캔 실행
- **배포 전 스캔**: 새로운 배포 전 필수 보안 검사
- **변경 후 스캔**: 클러스터 구성 변경 후 즉시 검증

### 2. 결과 모니터링 및 알림
```yaml
# Prometheus AlertManager 규칙 예시
groups:
- name: kube-bench-alerts
  rules:
  - alert: KubeBenchFailedChecks
    expr: kube_bench_failed_checks > 0
    for: 5m
    labels:
      severity: warning
    annotations:
      summary: "Kubernetes security checks failed"
      description: "{{ $value }} security checks failed in kube-bench scan"
```

### 3. 예외 관리
```yaml
# 조직별 예외 설정 파일
controls:
  groups:
  - id: "1"
    checks:
    - id: "1.2.1"
      # 특정 환경에서 예외 처리가 필요한 경우
      skip: true
      reason: "Legacy system compatibility"
      approved_by: "security-team@company.com"
      expiry_date: "2024-12-31"
```

### 4. 문서화 및 추적
- **베이스라인 설정**: 초기 스캔 결과를 베이스라인으로 설정
- **변경 추적**: 모든 보안 구성 변경사항 문서화
- **정기 검토**: 분기별 보안 정책 및 구성 검토

### 5. 팀 교육 및 인식 제고
- **정기 교육**: 개발팀 대상 Kubernetes 보안 교육
- **보안 가이드라인**: 조직 내 Kubernetes 보안 가이드라인 수립
- **인시던트 대응**: 보안 이슈 발생 시 대응 절차 수립

---

## 관련 도구 및 리소스

### 1. 보완적인 보안 도구

#### Falco
- **실시간 위협 탐지**: 런타임 보안 모니터링
- **이상 행위 탐지**: 비정상적인 시스템 호출 및 네트워크 활동 감지
- **통합**: kube-bench와 함께 사용하여 포괄적인 보안 커버리지 제공

```yaml
# Falco 설치 예시
helm repo add falcosecurity https://falcosecurity.github.io/charts
helm install falco falcosecurity/falco
```

#### Open Policy Agent (OPA) Gatekeeper
- **정책 기반 제어**: 클러스터 리소스에 대한 정책 적용
- **어드미션 컨트롤**: 리소스 생성/수정 시 정책 검증
- **규정 준수**: 조직의 보안 정책 자동 적용

```yaml
# Gatekeeper 제약 조건 예시
apiVersion: templates.gatekeeper.sh/v1beta1
kind: ConstraintTemplate
metadata:
  name: k8srequiredsecuritycontext
spec:
  crd:
    spec:
      names:
        kind: K8sRequiredSecurityContext
      validation:
        properties:
          runAsNonRoot:
            type: boolean
  targets:
    - target: admission.k8s.gatekeeper.sh
      rego: |
        package k8srequiredsecuritycontext
        
        violation[{"msg": msg}] {
          container := input.review.object.spec.containers[_]
          not container.securityContext.runAsNonRoot
          msg := "Container must run as non-root user"
        }
```

#### Trivy
- **취약점 스캔**: 컨테이너 이미지 및 Kubernetes 매니페스트 스캔
- **설정 오류 탐지**: Kubernetes 리소스의 보안 설정 오류 탐지
- **통합 스캔**: CI/CD 파이프라인에 통합하여 자동화된 보안 검사

```bash
# Trivy로 Kubernetes 매니페스트 스캔
trivy config ./k8s-manifests/
```

### 2. 클라우드 제공업체별 도구

#### AWS
- **Amazon Inspector**: EKS 클러스터 보안 평가
- **AWS Config**: 리소스 구성 규정 준수 모니터링
- **AWS Security Hub**: 중앙화된 보안 대시보드

#### Google Cloud
- **GKE Security Posture**: GKE 클러스터 보안 상태 평가
- **Binary Authorization**: 컨테이너 이미지 배포 정책 적용
- **Security Command Center**: 통합 보안 관리

#### Azure
- **Azure Security Center**: AKS 클러스터 보안 권장사항
- **Azure Policy**: Kubernetes 리소스 정책 적용
- **Azure Defender**: 실시간 위협 탐지

### 3. 학습 리소스

#### 공식 문서
- [CIS Kubernetes Benchmark](https://www.cisecurity.org/benchmark/kubernetes)
- [Kubernetes Security Documentation](https://kubernetes.io/docs/concepts/security/)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)

#### 온라인 과정
- **Certified Kubernetes Security Specialist (CKS)**: CNCF 공식 보안 인증
- **Kubernetes Security Best Practices**: 다양한 온라인 플랫폼에서 제공
- **Cloud Security Courses**: 클라우드 제공업체별 보안 교육

#### 커뮤니티 리소스
- **CNCF Security SIG**: Kubernetes 보안 특별 관심 그룹
- **Kubernetes Security Slack**: 실시간 커뮤니티 지원
- **GitHub Security Advisories**: 최신 보안 취약점 정보

### 4. 규정 준수 프레임워크

#### SOC 2 Type II
- **보안 제어**: 정보 보안 관리 시스템
- **가용성**: 시스템 및 서비스 가용성 보장
- **기밀성**: 민감한 정보의 보호

#### ISO 27001
- **정보 보안 관리**: 체계적인 보안 관리 시스템
- **위험 관리**: 정보 보안 위험 식별 및 관리
- **지속적 개선**: 보안 프로세스의 지속적 개선

#### PCI DSS
- **결제 카드 데이터 보호**: 신용카드 정보 보안
- **네트워크 보안**: 안전한 네트워크 구축 및 유지
- **접근 제어**: 카드 소지자 데이터에 대한 접근 제한

---

## 결론

Kubernetes CIS Benchmark와 kube-bench는 Kubernetes 클러스터의 보안을 체계적으로 관리하고 개선하는 데 필수적인 도구입니다. 정기적인 스캔, 자동화된 모니터링, 그리고 지속적인 개선을 통해 조직의 Kubernetes 환경을 안전하게 유지할 수 있습니다.

보안은 일회성 작업이 아닌 지속적인 프로세스임을 기억하고, 팀 전체가 보안 의식을 갖고 협력하여 안전한 Kubernetes 환경을 구축해 나가시기 바랍니다.