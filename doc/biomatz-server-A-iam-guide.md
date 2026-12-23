# biomatz-server-A 시작·중지 및 IP 접근 가이드

이 문서는 AWS 계정의 root 사용자가 `biomatz-server-A`의 전원 조작을 맡길 IAM 사용자를 만들었다고 가정한 예제다. 계정 번호, 사용자 이름, 인스턴스 ID, IP 주소는 모두 예시이며, 적용할 때 실제 값으로 바꾼다. 운영 환경에서는 IAM 관리 권한을 위임받은 관리자가 이 작업을 수행한다. [AWS IAM 관리 지침](https://docs.aws.amazon.com/IAM/latest/UserGuide/intro-managing-iam.html)

| 항목 | 예시 값 |
| --- | --- |
| AWS 계정 ID | `123456789012` |
| IAM 사용자 이름 | `biomatz-server-a-operator-demo` |
| IAM 로그인 주소 | `https://123456789012.signin.aws.amazon.com/console/` |
| 리전 | 서울 `ap-northeast-2` |
| EC2 이름과 ID | `biomatz-server-A`, `i-0123456789abcdef0` |
| 사용자 공인 IPv4 | `203.0.113.42` |
| 허용할 IPv4 CIDR | `203.0.113.42/32` |
| SSH 경로 예시 | 사용자 PC → `biomatz-bastion` → `biomatz-server-A` |
| SSH 예시 주소와 Linux 사용자 | `bastion.example.com`, `10.0.1.25`, `demo-user` |

## 1. 사용자의 공인 IP 확인

1. 실제로 접속할 PC에서 사내 VPN을 사용할 예정이면 먼저 VPN에 연결한다.
2. 같은 PC의 브라우저에서 [공인 IP 확인](https://checkip.amazonaws.com/)을 열거나 터미널에서 아래 명령을 실행한다.
3. 표시된 공인 IPv4가 `203.0.113.42`라면 관리자에게 `203.0.113.42/32`로 전달한다. `/32`는 IPv4 한 주소를 의미한다. Wi-Fi, VPN, 모바일 테더링을 바꿀 때는 다시 확인한다.

```bash
curl -4 -fsS https://checkip.amazonaws.com/
```

분할 터널 VPN이나 프록시를 쓰면 IP 확인 페이지, AWS API, SSH가 서로 다른 경로로 나갈 수 있다. AWS API 요청에 대해 AWS가 기록한 주소는 관리자가 서울 리전의 **CloudTrail → Event history**에서 `StartInstances` 또는 `StopInstances` 이벤트를 열어 `sourceIPAddress`로 확인할 수 있다. [CloudTrail 이벤트 필드](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-record-contents.html)

## 2. IAM 사용자 생성 및 AWS API 요청 IP 제한

1. 관리자가 **IAM → Users → Create user**에서 `biomatz-server-a-operator-demo`를 만들고 AWS Management Console 액세스를 활성화한다.
2. 사용자에게 초기 암호를 안전한 채널로 전달하고 MFA를 설정한다. 아래 예제는 EC2 권한만 제공하므로 첫 로그인에서 암호 변경을 요구할 경우 해당 계정에 자기 암호를 바꿀 권한도 설정한다. 웹 콘솔로 운영할 경우 액세스 키는 생성할 필요가 없다. [IAM 콘솔 액세스 설정](https://docs.aws.amazon.com/IAM/latest/UserGuide/console_controlling-access.html)
3. 해당 사용자의 **Permissions → Add permissions → Create inline policy → JSON**에서 다음 정책을 붙여 넣는다. 계정 ID, 인스턴스 ID, 공인 IP를 실제 값으로 바꾸고 `BiomatzServerAStartStop`이라는 이름으로 저장한다. [IAM 사용자 권한 설정](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_manage-attach-detach.html)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ViewInstancesInSeoulFromApprovedIp",
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeInstances",
        "ec2:DescribeInstanceStatus"
      ],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:RequestedRegion": "ap-northeast-2"
        },
        "IpAddress": {
          "aws:SourceIp": "203.0.113.42/32"
        }
      }
    },
    {
      "Sid": "StartStopServerAFromApprovedIp",
      "Effect": "Allow",
      "Action": [
        "ec2:StartInstances",
        "ec2:StopInstances"
      ],
      "Resource": "arn:aws:ec2:ap-northeast-2:123456789012:instance/i-0123456789abcdef0",
      "Condition": {
        "IpAddress": {
          "aws:SourceIp": "203.0.113.42/32"
        }
      }
    }
  ]
}
```

- **전원 조작**은 지정된 인스턴스 한 대에만 허용된다. 다른 EC2 시작·중지, 인스턴스 삭제, 보안 그룹 수정 권한은 부여하지 않는다. 이 범위를 유지하려면 사용자에게 같은 작업을 넓게 허용하는 다른 정책이나 그룹을 추가하지 않는다. [AWS의 EC2 권한 정책 예제](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_examples_ec2_instance-securitygroup.html)
- **목록 조회**는 콘솔 사용에 필요한 읽기 권한이다. 허용 IP에서 서울 리전의 다른 EC2도 목록에 표시될 수 있다.
- **IP 조건**은 이 정책의 EC2 API 요청에 적용된다. 허용 목록 밖에서도 AWS 로그인 화면에는 접속할 수 있으며, 목록 조회와 시작·중지 요청은 거부된다. 브라우저의 AWS 요청이 IPv6로 나간다면 실제 공인 IPv6의 `/128`도 허용 목록에 추가한다. 이 예제는 공용 AWS API 경로를 사용한다. VPC 엔드포인트를 통하는 요청에는 `aws:SourceIp`가 제공되지 않는다. [AWS SourceIp 조건](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-sourceip)
- **IP가 바뀌면** 관리자가 **IAM → Users → 해당 사용자 → Permissions → BiomatzServerAStartStop → Edit**에서 두 `aws:SourceIp` 값 모두를 새 `/32`로 교체한다. 예를 들어 `203.0.113.42/32`에서 `203.0.113.84/32`로 바꾼 뒤 사용자에게 재접속을 요청한다.

## 3. IAM 사용자 로그인과 EC2 시작·중지

1. 브라우저에서 실제 계정의 IAM 로그인 주소를 열고 IAM 사용자 이름, 암호, MFA로 로그인한다. [IAM 사용자 콘솔 로그인](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users_sign-in.html)
2. 오른쪽 상단에서 **서울 (ap-northeast-2)**을 선택하고 **EC2 → Instances**에서 `biomatz-server-A`의 인스턴스 ID를 확인한 후 선택한다.
3. **Startup**은 **Instance state → Start instance**를 선택한다. 상태가 `running`으로 바뀌고 상태 검사가 통과하면 접속한다.
4. **Shutdown**은 사용자에게 작업 저장과 Jupyter·Python 작업 종료를 요청한 후 **Instance state → Stop instance**를 선택한다. 상태가 `stopped`인지 확인한다. **Terminate instance**는 인스턴스를 삭제하는 메뉴다. [EC2 시작 및 중지](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Stop_Start.html)

## 4. SSH 접속 IP 제한

IAM IP 조건은 AWS API에 적용되고, SSH의 접속 IP는 EC2 **보안 그룹**에서 제어한다. 예시처럼 bastion을 거치면 사용자 공인 IP는 **bastion 보안 그룹**에 등록한다. `biomatz-server-A`의 SSH 인바운드 소스에는 bastion 보안 그룹을 지정한다. [EC2 보안 그룹 규칙 설정](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/changing-security-group.html)

1. 관리자가 **EC2 → Instances → biomatz-bastion → Security**에서 연결된 보안 그룹을 연다.
2. **Inbound rules → Edit inbound rules → Add rule**을 선택한다. 유형 **SSH**, 포트 **TCP 22**, 소스 **Custom**에 `203.0.113.42/32`를 입력하고 저장한다. **My IP** 버튼은 콘솔을 연 관리자 PC의 주소를 입력하므로, 사용자와 다른 PC에서 설정할 때는 사용자가 전달한 주소를 직접 입력한다.
3. `biomatz-server-A`에 연결된 보안 그룹의 TCP 22 소스가 bastion 보안 그룹인지 확인한다. 여러 보안 그룹이 연결돼 있다면 TCP 22를 전체 인터넷에 허용하는 규칙이 있는지도 확인한다.
4. 사용자의 IP가 바뀌면 bastion에서 기존 사용자 CIDR을 새 `/32`로 교체한다. AWS 콘솔을 통한 전원 조작에도 새 IP를 허용하려면 2절의 IAM 정책도 갱신한다.

SSH를 쓰려면 bastion이 실행 중이어야 하고, 별도의 Linux 계정과 사용자 본인의 SSH 키가 필요하다. 관리자는 공개 키(`.pub`)만 등록하고 사용자 개인 키는 각자 보관한다. IAM 전원 조작 계정만으로는 SSH나 Jupyter에 접속할 수 없다. 두 호스트에 SSH 키가 등록되어 있다면 사용자 PC에서 아래처럼 접속한다. [EC2 Linux 사용자 관리](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/managing-users.html)

```bash
ssh -J demo-user@bastion.example.com demo-user@10.0.1.25
```

Jupyter를 사용할 때는 위 SSH 세션에서 `jupyter lab --no-browser --ip=127.0.0.1 --port=8888`로 실행하고, 사용자 PC의 다른 터미널에서 다음 명령으로 터널을 연다. 로컬 브라우저에서 `http://127.0.0.1:8888`을 열고 Jupyter가 출력한 토큰으로 접속한다. [Jupyter Server 접속 설정](https://jupyter-server.readthedocs.io/en/latest/operators/public-server.html)

```bash
ssh -N -L 127.0.0.1:8888:127.0.0.1:8888 \
  -J demo-user@bastion.example.com demo-user@10.0.1.25
```

## 설정 후 확인

- 허용 IP에서 IAM 사용자가 서울 리전의 목록을 열 수 있고, 대상 EC2만 시작·중지할 수 있는지 확인한다. 다른 인스턴스나 삭제 권한은 실제 실행 대신 정책 시뮬레이터로 점검한다. [IAM 정책 시뮬레이터](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html)
- 허용 범위 밖에서는 같은 IAM 사용자로 EC2 목록 조회가 거부되는지 확인한다. VPN이나 프록시가 같은 공인 IP로 나가는 경우에는 별도 네트워크에서 확인한다.
- SSH를 사용하는 경우 등록된 IP에서 bastion을 거쳐 접속되는지, 이전 IP의 규칙이 제거됐는지 확인한다.
