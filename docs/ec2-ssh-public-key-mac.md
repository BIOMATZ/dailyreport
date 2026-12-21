# Mac에서 EC2 SSH 공개키 만들기

EC2 Linux 서버에 접속하려면 본인 Mac에서 SSH 키를 만든 뒤 **공개키 파일 `biomatz_ec2.pub`만 관리자에게 전달**하세요. 관리자가 해당 키를 본인에게 배정된 Linux 계정에 등록하면 SSH로 접속할 수 있습니다.

## 왜 공개키만 전달하나요?

SSH 키는 공개키와 개인키가 한 쌍입니다. 접속할 때 Mac은 개인키로 서명하고, 서버는 등록된 공개키로 서명을 검증합니다. 개인키는 접속 과정에서 서버로 전송되지 않습니다. [OpenSSH 인증 설명](https://man.openbsd.org/ssh.1#AUTHENTICATION)

사용자마다 고유한 키를 쓰면 관리자 접속 키를 공유할 필요가 없고, 접근 권한을 회수할 때는 관리자가 해당 사용자의 공개키만 제거할 수 있습니다. Mac이나 개인키를 분실했다면 관리자에게 바로 알려 기존 공개키를 제거하고 새 키를 등록하세요. [AWS EC2의 Linux 사용자 관리](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/managing-users.html) · [AWS EC2 공개키 교체](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/replacing-key-pair.html)

## Mac에서 키 만들기

1. Spotlight에서 **터미널**을 열고 아래 두 줄을 실행합니다. macOS에 기본 포함된 `ssh-keygen`을 사용합니다.

   ```bash
   mkdir -p -m 700 "$HOME/.ssh"
   ssh-keygen -t ed25519 -f "$HOME/.ssh/biomatz_ec2" -C "biomatz-ec2"
   ```

   같은 이름의 키가 이미 있어서 덮어쓸지 묻는다면 `n`을 입력하세요. 새 키가 필요하면 `biomatz_ec2_2`처럼 다른 파일명을 사용하고 아래 명령에도 같은 이름을 넣으세요.

2. `Enter passphrase`가 나오면 **개인키를 보호할 암호**를 입력하고, 같은 암호를 한 번 더 입력합니다. 입력하는 동안 화면에 글자가 표시되지 않습니다. 이 암호는 본인만 보관하세요. [OpenSSH ssh-keygen 매뉴얼](https://man.openbsd.org/ssh-keygen.1)

3. 아래 명령으로 공개키 파일을 Finder에서 표시합니다. 선택된 `biomatz_ec2.pub` 파일을 관리자에게 첨부해 보내세요.

   ```bash
   open -R "$HOME/.ssh/biomatz_ec2.pub"
   ```

   확장자 없는 `biomatz_ec2`는 **개인키**입니다. 본인 Mac에 보관하고 메일이나 메신저로 보내지 마세요.

## 등록 안내를 받은 뒤 접속하기

관리자에게 받은 실제 포트, Linux 계정명, 서버 주소로 `PORT`, `USER`, `HOST`를 바꿔 실행합니다. 처음 연결할 때 서버의 호스트 키 지문이 표시되면 관리자가 알려준 지문과 일치하는지 확인합니다.

```bash
ssh -i "$HOME/.ssh/biomatz_ec2" -p PORT USER@HOST
```
