# Mac에서 EC2 접속용 파일 만들기

EC2 서버에 접속하려면 본인 Mac에서 파일 두 개를 만든 뒤 **이름이 `.pub`로 끝나는 파일만 관리자에게 보내세요.** 파일명에 본인 ID가 들어가면 관리자가 누구의 파일인지 구분해 해당 계정에 등록할 수 있습니다.

## 왜 파일을 하나만 보내나요?

ID가 `jiyun.kim`인 경우 아래 두 파일이 만들어집니다.

| 파일명 | 역할 | 어떻게 하나요? |
|---|---|---|
| `biomatz_ec2_jiyun.kim.pub` | 서버가 내 접속을 확인하는 데 쓰는 **등록용 파일**(공개키) | 관리자에게 보냅니다. |
| `biomatz_ec2_jiyun.kim` | 접속할 때 내 Mac에서 사용하는 **열쇠 파일**(개인키) | 내 Mac에 보관하고 다른 사람과 공유하지 않습니다. |

접속할 때 Mac은 열쇠 파일을 가지고 있다는 것을 서버에 증명합니다. 서버는 등록용 파일로 이를 확인하고, 열쇠 파일은 Mac에 남습니다. 등록용 파일만으로는 내 계정에 접속할 수 없습니다. 각자 만든 파일을 등록해 두면 사용자가 바뀌거나 Mac을 분실했을 때 관리자가 해당 사용자의 등록만 해제할 수 있습니다. [OpenSSH 인증 설명](https://man.openbsd.org/ssh.1#AUTHENTICATION) · [AWS EC2 공개키 교체](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/replacing-key-pair.html)

## Mac에서 만들고 보내기

1. Spotlight에서 **터미널**을 엽니다. 아래 첫 줄의 `jiyun.kim`을 관리자에게 안내받은 **본인 ID**로 바꾼 뒤 세 줄을 실행하세요. 예를 들어 본인 ID가 `minsu.lee`라면 첫 줄을 `biomatz_id="minsu.lee"`로 바꿉니다. 터미널에 필요한 명령은 macOS에 기본으로 들어 있습니다.

   ```bash
   biomatz_id="jiyun.kim"
   mkdir -p -m 700 "$HOME/.ssh"
   ssh-keygen -t ed25519 -f "$HOME/.ssh/biomatz_ec2_${biomatz_id}" -C "$biomatz_id"
   ```

   같은 이름의 파일을 덮어쓸지 묻는다면 `n`을 입력하세요. 이미 만든 파일을 사용해도 되는지 관리자에게 확인하세요.

2. `Enter passphrase`가 나오면 **내 Mac에 보관할 열쇠 파일을 보호하는 암호**를 정해 입력합니다. 확인을 위해 같은 암호를 한 번 더 입력하세요. 입력하는 동안 화면에 글자가 보이지 않는 것은 정상입니다. 이 암호는 본인만 알고 있으면 됩니다. [OpenSSH ssh-keygen 매뉴얼](https://man.openbsd.org/ssh-keygen.1)

3. 같은 터미널 창에서 아래 명령을 실행하면 Finder에서 보내야 할 파일이 선택됩니다. 파일명이 **`.pub`로 끝나는지** 확인한 뒤 관리자에게 첨부해 보내세요. 예를 들어 ID가 `minsu.lee`라면 보낼 파일은 **`biomatz_ec2_minsu.lee.pub`**입니다.

   ```bash
   open -R "$HOME/.ssh/biomatz_ec2_${biomatz_id}.pub"
   ```

## 등록 안내를 받은 뒤 접속하기

아래 예시에서 `jiyun.kim`은 본인 ID로 바꾸고, `PORT`, `USER`, `HOST`는 관리자가 알려준 포트, 서버 계정명, 서버 주소로 각각 바꿉니다. 처음 연결할 때 서버 확인 문자열(호스트 키 지문)이 표시되면 관리자가 알려준 값과 일치하는지 확인합니다.

```bash
ssh -i "$HOME/.ssh/biomatz_ec2_jiyun.kim" -p PORT USER@HOST
```
