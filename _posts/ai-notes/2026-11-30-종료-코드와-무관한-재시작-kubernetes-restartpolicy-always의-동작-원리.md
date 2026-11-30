---
title: "종료 코드와 무관한 재시작: Kubernetes restartPolicy Always의 동작 원리"
layout: post
interactive_design: true
categories: ai-notes
type: study-note
date: 2026-11-30 11:33:11 +0900
tags: [kubernetes, infra, container]
generated_by: "openrouter:deepseek/deepseek-v4-flash-0731"
generated_at: 2026-11-30
sources:
  - https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/
  - https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/
  - https://kubernetes.io/docs/concepts/workloads/pods/init-containers/
---

> 🤖 이 글은 공식문서를 근거로 **AI가 자동 생성**한 학습 노트입니다.

> 한 줄 요약: Kubernetes의 `restartPolicy: Always`는 컨테이너가 성공(0)이든 실패(non-zero)든 어떤 종료 코드로 끝나도 자동으로 재시작하는 정책이다. Deployments의 연속 운영을 보장하는 핵심이며, 사이드카 컨테이너는 컨테이너 레벨에서 동일한 `Always` 값을 가진다.

### 개요

Kubernetes에서 Pod는 Pending 단계에서 시작해 최소 하나의 기본 컨테이너가 정상 시작되면 Running으로 이동하고, 이후 컨테이너들의 종료 결과에 따라 Succeeded 또는 Failed 단계로 끝난다. 이 생애주기 동안 kubelet은 polling loop로 Pod spec이 나타내는 desired state와 실제 실행 중인 컨테이너의 actual state를 주기적으로 비교하며, 문제가 생긴 컨테이너를 어떻게 복구할지 결정한다. 이때 "컨테이너가 종료되면 어떻게 할 것인가"를 규정하는 것이 Pod spec의 `restartPolicy` 필드다. `restartPolicy: Always`는 종료 코드가 0이든 0이 아니든, 즉 성공이든 실패든 관계없이 종료된 컨테이너를 재시작하는 정책이다.

### restartPolicy: 세 가지 값과 재시작 판정

Pod spec의 `restartPolicy` 필드는 `Always`, `OnFailure`, `Never` 세 가지 값을 가지며 기본값은 `Always`다.

- `Always`: 어떤 종료 후에도 컨테이너를 자동으로 재시작한다.
- `OnFailure`: 컨테이너가 오류(0이 아닌 종료 코드)로 종료된 경우에만 재시작한다.
- `Never`: 종료된 컨테이너를 자동으로 재시작하지 않는다.

세 정책의 차이는 종료 코드별 재시작 여부를 비교하면 명확하다.

| 종료 코드 | `restartPolicy: Always` | `restartPolicy: OnFailure` | `restartPolicy: Never` | 사이드카 컨테이너 |
|---|---|---|---|---|
| 0 (성공) | 재시작 | 재시작 안 함 | 재시작 안 함 | 항상 재시작 |
| 0이 아닌 값 (실패) | 재시작 | 재시작 | 재시작 안 함 | 항상 재시작 |

`Always`는 성공과 실패를 구분하지 않는다. 반면 `OnFailure`는 실패만 재시작하므로 성공적으로 완료된 컨테이너를 다시 실행하지 않는다. `Never`는 어떤 경우에도 재시작하지 않는다. 사이드카 컨테이너는 Pod의 `restartPolicy`와 무관하게 항상 재시작하는데, 이는 사이드카가 컨테이너 레벨에서 `Always`를 갖기 때문이다.

### Always의 재시작 메커니즘: 백오프와 CrashLoopBackOff

Kubernetes는 컨테이너 실패를 `restartPolicy`에 따라 다음 순서로 관리한다.

1. **최초 크래시**: Pod의 `restartPolicy`에 따라 즉시 재시작을 시도한다.
2. **반복 크래시**: 최초 크래시 이후의 재시작에는 지수 백오프(exponential backoff) 지연을 적용한다. 이는 빠르고 반복적인 재시작 시도가 시스템에 과부하를 주는 것을 막기 위한 것이다.
3. **CrashLoopBackOff 상태**: 백오프 지연 메커니즘이 크래시 루프에 빠진 컨테이너에 현재 적용 중임을 나타낸다.
4. **백오프 리셋**: 컨테이너가 일정 시간(예: 10분) 성공적으로 실행되면 백오프 지연을 리셋하고, 이후 발생하는 새 크래시는 첫 번째 크래시로 취급한다.

이 흐름을 도식화하면 다음과 같다.

![diagram](/assets/diagrams/2026-11-30-종료-코드와-무관한-재시작-kubernetes-restartpolicy-always의-동작-원리-1-8901709d9d5fee09.svg)

`CrashLoopBackOff`는 `kubectl` 명령으로 Pod를 조회할 때 `Status` 필드에 나타날 수 있는 표시다. 이것은 Pod의 `phase`와 혼동하면 안 된다. `phase`는 Kubernetes 데이터 모델과 Pod API의 명시적 일부이지만, `Status`는 사용자 직관을 위한 kubectl 표시 필드다. Pod가 반복적으로 시작에 실패하면 `CrashLoopBackOff`가, 삭제 중이면 `Terminating`이 나타날 수 있다.

CrashLoopBackOff의 원인으로는 다음과 같은 것들이 있다.

- 컨테이너를 종료시키는 애플리케이션 오류
- 잘못된 환경 변수나 누락된 설정 파일 같은 구성 오류
- 컨테이너가 시작에 필요한 메모리나 CPU를 확보하지 못하는 리소스 제약
- 애플리케이션이 예상 시간 내에 서빙을 시작하지 못해 발생하는 헬스 체크 실패
- liveness 또는 startup probe가 Failure를 반환하는 경우

원인을 파악하려면 `kubectl logs`로 컨테이너 로그를 확인하는 것이 가장 직접적인 방법이다. `kubectl describe pod`로 Pod 이벤트를 살펴보면 구성이나 리소스 문제에 대한 단서를 얻을 수 있다. 환경 변수와 마운트된 볼륨을 포함한 Pod 구성을 검토하고, CPU와 메모리 할당이 충분한지 확인하며, 필요하면 컨테이너 이미지를 로컬이나 개발 환경에서 실행해 애플리케이션 코드 자체를 디버깅한다.

### Always가 적용되는 범위: 앱 컨테이너, init 컨테이너, 사이드카

Pod 레벨의 `restartPolicy`는 앱 컨테이너와 일반 init 컨테이너에 적용되지만, 실제 동작은 컨테이너 종류에 따라 달라진다.

- **앱 컨테이너**: Pod의 `restartPolicy`를 그대로 따른다. `Always`면 종료 코드와 무관하게 재시작된다.
- **일반 init 컨테이너**: Pod의 `restartPolicy`가 `Always`여도 init 컨테이너는 `OnFailure`로 동작한다. init 컨테이너는 성공적으로 완료되면 Pod 시작 중 한 번만 실행되므로, 실패한 경우에만 재시도하는 것이 기본 동작이다.
- **사이드카 컨테이너**: `initContainers` 항목 중 컨테이너 레벨 `restartPolicy`가 `Always`로 설정된 컨테이너다. Pod 레벨 `restartPolicy`를 무시하고 항상 재시작되며, 메인 애플리케이션 컨테이너와 독립적으로 재시작될 수 있고 Pod 수명 동안 계속 실행된다.

이 차이는 Deployments와 Jobs 중 무엇을 선택할지 결정할 때 특히 중요하다. Deployments는 일반적으로 `restartPolicy: Always`를 사용하는데, 이 값이 유일하게 허용되는 값이며 애플리케이션을 계속 실행하기 위한 것이다. Jobs는 배치 처리 작업에 적합하도록 `OnFailure`나 `Never`를 흔히 사용한다.

예를 들어 `restartPolicy: Always`로 정의된 웹 서버 Pod는 nginx 컨테이너가 어떤 이유로든 크래시하거나 종료하면 재시작된다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-server
spec:
  restartPolicy: Always  # 종료 코드와 무관하게 컨테이너 재시작
  containers:
  - name: nginx
    image: nginx:1.14.2
```



{% raw %}
<figure class="ai-scene"><figcaption>같은 Pod restartPolicy: Always인데 컨테이너 종류에 따라 재시작 판정이 왜 다를까? · 설명용 시각화</figcaption><iframe class="ai-scene-frame" src="/assets/generated/designs/2026-11-30-종료-코드와-무관한-재시작-kubernetes-restartpolicy-always의-동작-원리-5d97d5d78b3a99a6-1.html" title="같은 Pod restartPolicy: Always인데 컨테이너 종류에 따라 재시작 판정이 왜 다를까?" sandbox="allow-scripts" referrerpolicy="no-referrer" loading="lazy" height="560"></iframe><p class="ai-scene-summary">같은 Pod restartPolicy: Always에서 종료 코드 0(성공)으로 종료된 컨테이너의 재시작 판정을 컨테이너 종류별로 비교한다. 컨테이너 이름(nginx, init-db, logging-sidecar)은 설명용이다.</p></figure>
{% endraw %}

### 정리

`restartPolicy: Always`는 컨테이너가 성공으로 끝나든 실패로 끝나든, 종료 코드와 무관하게 재시작하는 Kubernetes의 기본 정책이다. 이 정책은 최초 크래시에 즉시 재시작으로 대응하지만, 반복 실패가 이어지면 지수 백오프를 적용해 CrashLoopBackOff 상태로 관리하고 일정 시간 정상 실행되면 백오프를 리셋한다. Pod 레벨의 `Always`는 앱 컨테이너와 일반 init 컨테이너에 적용되되 init 컨테이너는 `OnFailure`로 동작하며, 사이드카 컨테이너는 컨테이너 레벨 `Always`로 항상 재시작된다. 따라서 "종료 코드와 무관한 재시작"은 Deployments의 연속 운영을 보장하는 핵심이자, 반복 실패를 백오프로 완화하는 CrashLoopBackOff 메커니즘의 출발점이다.

---
> 🤖 작성 모델: `deepseek/deepseek-v4-flash-0731` (OpenRouter)
> 
> 참고한 공식문서:
> - [https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
> - [https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/](https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/)
> - [https://kubernetes.io/docs/concepts/workloads/pods/init-containers/](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/)
