# AI와 함께 시작하는 AWS 관리

사내 AWS 담당자가 Anthropic의 Claude Code와 AWS CLI를 설치하고, 자연어로 작업을 요청하는 안내서다. 첫 실습에서는 서울 리전에 있는 `biomatz-server-A`의 운영자에게 AWS 콘솔에서 서버를 켜고 끌 권한을 준다. 사용자가 등록한 공인 IP에서만 이 권한을 쓸 수 있도록 설정하고, 주소가 바뀌었을 때 갱신하는 방법까지 다룬다.

## AI의 도움으로 AWS를 관리하는 흐름

```mermaid
flowchart LR
    manager["관리자"] --> request["자연어로 요청"]
    request --> ai["AI · Claude Code"]
    ai --> cli["CLI · AWS CLI"]
    cli --> aws["AWS"]
```

비전산 관리자도 **누구에게, 어느 서버에서, 어떤 작업을 허용할지** 이해하면 업무를 진행할 수 있다. 예를 들어 “이 운영자는 등록한 IP에서만 server-A를 켜고 끌 수 있게 해 줘”라고 요청하면 Claude가 필요한 CLI 명령과 예상 결과를 설명한다. 관리자는 대상과 변경 범위를 확인해 승인하고, Claude는 AWS CLI를 실행한 뒤 조회 결과를 쉬운 말로 알려 준다.

## 1. 준비할 것

| 준비물 | 용도 |
| --- | --- |
| 회사 업무용 PC | 아래 설치 예제는 Mac 기준이다. Mac의 **터미널** 앱에 명령을 한 줄씩 붙여 넣고 Enter를 누른다. |
| 회사에서 사용을 승인한 Anthropic 계정 | **Claude Code**에 로그인한다. 회사 구독에 Claude Code 사용 권한이 있는지 확인한다. |
| 본인 명의의 AWS 관리자 로그인 | 회사의 AWS 계정에서 EC2를 조회하고 IAM 사용자를 만들거나 정책을 수정할 수 있어야 한다. AWS 계정 ID와 회사의 로그인 방법을 준비한다. |
| 운영자 이름과 공인 IP | 운영자 한 명당 개인 IAM 사용자 이름을 정한다. 운영자가 실제로 작업할 PC에서 공인 IP를 확인해 전달한다. |

**Claude Code**는 담당자의 한국어 요청을 읽고 필요한 명령을 제안하거나 승인받아 실행하는 AI 도구다. **AWS CLI**는 터미널에서 AWS에 조회나 변경을 요청하는 공식 도구다. 실제로 할 수 있는 작업은 현재 AWS CLI로 로그인한 담당자의 권한에 따라 결정된다. 일상 업무는 회사가 위임한 관리자 로그인으로 수행한다. [Claude Code 소개](https://code.claude.com/docs/en/overview) · [AWS IAM 관리 지침](https://docs.aws.amazon.com/IAM/latest/UserGuide/intro-managing-iam.html)

## 2. Claude Code와 AWS CLI 설치

1. **Claude Code**는 Anthropic의 공식 설치 안내를 열고 Mac용 명령을 사용한다. 설치가 끝나면 새 터미널을 열어 `claude --version`을 실행한다. [Claude Code 공식 설치 안내](https://code.claude.com/docs/en/setup)

   ```bash
   curl -fsSL https://claude.ai/install.sh | bash
   claude --version
   ```

2. **AWS CLI v2**는 AWS 공식 Mac 설치 파일을 내려받아 열고 화면에 따라 설치한다. 새 터미널에서 `aws --version`을 실행해 `aws-cli/2`로 시작하는 버전이 표시되는지 확인한다. Windows 사용자는 각 공식 설치 안내에서 Windows 절차를 선택한다. [Mac용 AWS CLI 설치 파일](https://awscli.amazonaws.com/AWSCLIV2.pkg) · [AWS CLI 공식 설치 안내](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)

   ```bash
   aws --version
   ```

3. **AWS 관리자 로그인**은 회사에서 쓰는 방식에 맞춰 아래 둘 중 하나를 실행한다. `biomatz-admin`은 이 안내서에서 쓰는 **프로필 이름**이다. 프로필은 PC에서 어느 AWS 로그인으로 작업할지 선택하는 이름이다. 회사에서 기존 프로필을 지정했다면 이 문서의 명령과 예제 요청에서 그 이름을 사용한다.

   **AWS 액세스 포털로 로그인하는 경우**에는 IAM Identity Center를 사용한다. 처음 설정할 때 회사에서 받은 시작 URL, Identity Center 리전, AWS 계정과 권한을 선택한다. 프로필 이름으로 `biomatz-admin`을 입력한다. 다음부터는 `aws sso login`으로 로그인한다. [AWS CLI의 IAM Identity Center 설정](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html)

   ```bash
   aws configure sso --profile biomatz-admin
   aws sso login --profile biomatz-admin
   ```

   **회사에서 AWS 콘솔 로그인으로 CLI 접속을 허용한 경우**에는 아래 명령으로 열린 브라우저에서 본인 관리자 계정으로 로그인한다. 위임된 IAM 사용자나 역할에는 관리자가 부여한 CLI 로그인 권한이 필요하다. [AWS 콘솔 자격 증명으로 CLI 로그인](https://docs.aws.amazon.com/signin/latest/userguide/command-line-sign-in.html)

   ```bash
   aws login --profile biomatz-admin --region ap-northeast-2
   ```

   로그인 후 다음 명령으로 AWS 계정 번호와 로그인 신원을 확인한다. `Account`가 회사 AWS 계정 번호와 일치하는지, `Arn`이 본인에게 위임된 관리자 신원인지 확인한다. 회사 계정과 다르면 작업을 진행하기 전에 로그인부터 바로잡는다.

   ```bash
   aws sts get-caller-identity --profile biomatz-admin --region ap-northeast-2
   ```

4. **Claude Code 실행**은 터미널에서 아래 명령으로 한다. 처음 열면 안내에 따라 회사의 Anthropic 계정에 로그인한다. **Manual** 권한 모드를 사용해 터미널 명령 실행 요청을 확인한다. [Claude Code 권한 모드](https://code.claude.com/docs/en/how-claude-code-works)

   ```bash
   claude --permission-mode default
   ```

AWS 암호, OTP, 액세스 키, PEM 파일 내용은 AI 대화에 붙여 넣지 않는다. 암호와 MFA는 AWS가 연 로그인 화면에서 직접 입력한다. 작업 대상이나 영향이 이해되지 않으면 실행을 승인하기 전에 Claude에게 쉬운 말로 설명해 달라고 한다.

## 3. IAM과 IP 필터링 이해하기

**EC2**는 AWS에서 빌려 쓰는 서버다. **IAM**은 사람이나 프로그램이 AWS에서 어떤 일을 할 수 있는지 정하는 권한 관리 기능이다. 이번에는 운영자 개인의 **IAM 사용자**를 만들고, 그 사용자에게 허용할 작업을 적은 **정책**을 붙인다. 운영자는 서울 리전의 목록을 열고 `biomatz-server-A`만 시작하거나 중지할 수 있다. 콘솔 목록 조회에 필요한 읽기 권한 때문에 같은 리전의 다른 EC2 이름과 상태도 보일 수 있다. [AWS EC2 권한 정책 예제](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_examples_ec2_instance-securitygroup.html)

**공인 IP**는 AWS가 인터넷 요청을 받을 때 출발지로 보는 주소다. **IP 필터링**은 등록한 주소에서 들어온 요청에만 권한을 적용해, 계정 암호가 유출되더라도 다른 네트워크에서 서버를 조작하기 어렵게 만드는 조치다. 이번 IAM 정책에서는 AWS에 로그인한 뒤 수행하는 EC2 목록 조회와 시작·중지 요청에 IP 제한을 건다. 로그인 화면 자체는 다른 IP에서도 열릴 수 있다. SSH로 서버 안에 접속하는 경우에는 별도의 Linux 계정과 보안 그룹 규칙이 필요하다. [AWS IAM SourceIp 조건](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-sourceip) · [SSH 보안 그룹 예제](biomatz-server-A-iam-guide.md#4-ssh-접속-ip-제한)

운영자가 **실제로 작업할 PC와 네트워크**에서 [공인 IP 확인 페이지](https://checkip.amazonaws.com/)를 열고 표시된 주소를 관리자에게 전달한다. 사내 VPN을 사용할 예정이면 먼저 연결한 뒤 확인한다. 예를 들어 `203.0.113.42`가 표시되면 정책에는 `203.0.113.42/32`로 넣는다. `/32`는 그 IPv4 한 개만 허용한다는 뜻이다. 이 문서와 상세 예제의 IP는 설명용이므로 실제 주소로 바꿔 사용한다.

## 4. Claude에 한국어로 요청해 IAM 사용자 만들기

### 첫 요청은 조회

Claude Code에 아래 문장을 붙여 넣는다. 이름이 같은 서버가 있을 수 있으므로 결과에서 계정 번호, 서울 리전, 인스턴스 ID를 확인한다. EC2 이름 옆의 `i-`로 시작하는 번호가 그 서버의 고유 번호다.

```text
나는 비전산 AWS 담당자야. AWS CLI의 biomatz-admin 프로필을 사용해
현재 AWS 계정과 로그인 신원을 확인해 줘. 서울 리전(ap-northeast-2)에서
이름이 정확히 biomatz-server-A인 EC2를 찾아 인스턴스 ID와 상태를 알려 줘.
동일한 이름의 서버가 여러 대면 후보를 보여 줘. 지금은 조회만 해 줘.
```

### 두 번째 요청은 계획 확인과 적용

아래 대괄호 부분을 실제 값으로 채워 붙여 넣는다. Claude가 보여 준 계정과 서버 ID가 첫 조회와 일치하는지, 공인 IP가 운영자가 전달한 주소인지 확인한다.

```text
biomatz-admin 프로필에서 이 작업의 적용 계획을 먼저 설명해 줘.
AWS 계정은 [회사 AWS 계정 번호], 서울 리전의 서버는 biomatz-server-A,
인스턴스 ID는 [조회한 i-로 시작하는 ID]야.
운영자 개인용 IAM 사용자 이름은 [정한 사용자 이름]이야.
해당 사용자가 이미 있으면 기존 권한을 확인해 알려 주고 변경은 보류해 줘.

새 사용자에게 이 서버 한 대의 시작과 중지 권한을 줘.
콘솔 사용에 필요한 EC2 읽기 권한은 서울 리전으로 제한해 줘.
목록·상태 조회와 시작·중지에 모두 [운영자의 공인 IPv4]/32 조건을 적용해 줘.
인스턴스 삭제, 다른 서버의 전원 조작, 보안 그룹 수정 권한은 부여하지 마.
액세스 키는 발급하지 말고, 콘솔 로그인 설정은 다음 단계에서 별도로 진행할게.

변경할 사용자와 붙일 권한 정책을 먼저 보여 줘. 내가 적용을 요청하면
IAM 사용자와 정책을 만들고 실제 AWS에 저장된 설정을 다시 조회해 확인해 줘.
검증은 IAM 정책 시뮬레이터로 하고, 실제 인스턴스는 켜거나 끄지 마.
```

결과가 맞으면 **“확인한 사용자와 정책을 적용해 줘”**라고 보낸다. 검증 결과에서 허용 IP의 대상 서버 시작·중지는 허용, 다른 서버의 시작·중지와 대상 서버 삭제는 거부, 다른 IP의 대상 서버 시작·중지도 거부로 나오는지 확인한다. 정책 시뮬레이터는 실제 서버를 조작하지 않으므로, 설정 후에는 운영자 로그인으로 목록이 보이는지 확인하고 실제 전원 조작은 예정된 작업 시점에 확인한다. [IAM 정책 시뮬레이터](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html)

### 관리자와 운영자가 콘솔에서 마무리

1. **관리자**가 AWS 콘솔의 **IAM → Users → 새 사용자 → Security credentials → Manage console access**에서 콘솔 로그인과 초기 암호를 설정한다. 초기 암호 변경을 요구하려면 운영자에게 자기 암호를 바꿀 권한도 있어야 한다. 로그인 주소, 사용자 이름, 초기 암호는 승인된 사내 전달 방식으로 운영자에게 안내한다. 회사 정책에 맞춰 인증 앱이나 패스키로 MFA를 설정한다. [IAM 사용자 암호 관리](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_passwords_admin-change-user.html) · [IAM MFA 안내](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa.html)
2. **운영자**가 등록된 네트워크에서 IAM 사용자로 로그인한다. **서울 리전 → EC2 → Instances → biomatz-server-A**를 선택한다. 켤 때는 **Instance state → Start instance**, 끌 때는 실행 중인 업무를 저장한 뒤 **Instance state → Stop instance**를 선택한다. 상태 표시가 각각 `running`, `stopped`가 되는지 확인한다. **Terminate instance**는 서버를 삭제하는 메뉴다. [EC2 시작 및 중지](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Stop_Start.html)

### 같은 로그인 설정을 Claude와 AWS CLI로 진행하기

IAM 사용자와 전원 조작 정책을 만든 뒤, 위 콘솔 절차의 **관리자 단계**를 아래 요청으로 대신할 수 있다. Claude에 보내기 전에 대괄호 안에 실제 계정 번호와 사용자 이름을 넣는다. 여기서 **로그인 프로필**은 운영자의 AWS 웹 콘솔 암호 설정을 뜻한다. 관리자 PC에서 사용하는 CLI 프로필 `biomatz-admin`과는 별개다.

```text
AWS CLI에서 biomatz-admin 프로필을 사용해 줘.
회사 AWS 계정은 [회사 AWS 계정 번호], 운영자는 [IAM 사용자 이름]이야.
계정 번호와 IAM 사용자를 조회하고, aws iam get-login-profile로
이 사용자에게 콘솔 로그인이 이미 설정되어 있는지 먼저 확인해 줘.
설정이 있으면 로그인 주소와 사용자 이름만 알려 주고 기존 암호는 변경하지 마.
조회 권한이 없거나 사용자 정보가 일치하지 않으면 그 이유를 알려 줘.

사용자가 확인됐고 로그인 설정만 없으면, 적용 계획을 먼저 설명해 줘.
내가 적용을 요청하면 회사 AWS 암호 정책에 맞는 임의의 초기 암호를
내 PC에서 생성하고 aws iam create-login-profile로 콘솔 로그인을 설정해 줘.
첫 로그인 때 암호 변경이 필요한 설정으로 만들되, 먼저 사용자가 자기 암호를
변경할 수 있는지 확인해 줘. 변경 권한이 없다면 필요한 조치를 설명하고
로그인 설정과 권한 변경을 보류해 줘.

초기 암호는 내 계정만 열 수 있는 프로젝트 밖의 로컬 파일에 권한 600으로 저장해 줘.
암호를 명령 인수, 화면 출력이나 대화에 넣지 말고 CLI 입력으로만 전달해 줘.
완료되면 로그인 설정을 다시 조회한 뒤 AWS 로그인 주소, IAM 사용자 이름,
초기 암호를 보관한 로컬 파일의 경로를 알려 줘. 액세스 키는 만들지 마.
```

대상 계정과 사용자가 맞으면 **“확인한 사용자에게 콘솔 로그인을 설정해 줘”**라고 승인한다. AWS CLI의 `get-login-profile`은 암호 설정 여부를 확인하는 명령이며 저장된 암호를 표시하지 않는다. 이미 설정된 암호를 잊었다면 관리자가 별도로 초기화해야 한다. [로그인 설정 조회 명령](https://docs.aws.amazon.com/cli/latest/reference/iam/get-login-profile.html) · [로그인 설정 생성 명령](https://docs.aws.amazon.com/cli/latest/reference/iam/create-login-profile.html)

관리자는 로컬 파일을 직접 열어 초기 암호를 확인하고, 로그인 주소와 사용자 이름을 함께 회사에서 승인한 방식으로 전달한다. 계정 ID가 `123456789012`인 예시의 로그인 주소는 `https://123456789012.signin.aws.amazon.com/console/`이다. 전달을 마치면 임시 암호 파일을 지운다. 운영자는 브라우저에서 로그인하고 회사 정책에 따라 암호 변경과 MFA 등록을 진행한다. [IAM 사용자 콘솔 로그인](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users_sign-in.html)

## 5. 공인 IP가 바뀌어 접속이 안 될 때

가정이나 이동 중에 쓰는 **동적 IP**는 인터넷 회사, Wi-Fi, VPN에 따라 바뀔 수 있다. 운영자가 AWS에 로그인했는데 EC2 목록이 열리지 않거나 시작·중지에서 권한 오류가 나면 먼저 서울 리전과 IAM 사용자 이름을 확인한다. 같은 PC에서 공인 IP를 다시 확인해 등록된 주소와 비교한다. 주소가 그대로라면 관리자가 오류와 현재 정책을 확인한다. 주소가 바뀌었다면 등록된 운영자에게서 요청을 받은 뒤 관리자 로그인으로 IAM 정책을 갱신한다.

```text
biomatz-admin 프로필로 [운영자 IAM 사용자 이름]의 server-A 권한을 조회해 줘.
목록·상태 조회와 시작·중지 조건에 등록된 공인 IP를 보여 줘.
운영자가 확인한 새 공인 IPv4는 [새 IP]야.
위 두 곳의 IP 조건에서 이 사용자의 이전 주소를 새 주소의 /32로 바꾸는
계획을 보여 줘. 내가 적용을 요청하면 저장하고 새 주소로 허용되는지,
이전 주소로는 거부되는지 확인해 줘. 실제 EC2는 켜거나 끄지 마.
```

갱신 후 운영자가 AWS 콘솔에서 새로 고침해 목록이 보이는지 확인한다. 사용자가 AWS 로그인 화면에서 암호나 MFA 단계부터 실패하면 로그인 문제를 먼저 확인한다. 운영자가 별도로 SSH도 사용한다면, SSH 경로에 등록한 IP도 해당 보안 그룹에서 갱신해야 한다. [IAM 정책 JSON과 콘솔·SSH 상세 절차](biomatz-server-A-iam-guide.md)
