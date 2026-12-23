# 작업일지
1. **AWS, GitHub 계정 설정** 
kimch@monorama.kr으로 root 권한 부여.

2. **Mail ssl 적용**
- biomatz 도메인 접속 차단.
- whosi 법용 접속 환경으로만 접속 가능하도록 함.
- **작업 완료 2026.12.08** 

  ~~2. mail에 SSL 적용~~
  ~~ - whois는 ssl 관리를 사용자에게 위임하고 있음.해서 관리 역할이 없다보니 ssl 설치 없이 사용 중이었던 것으로 보임.~~
  ~~ - 당 사는 naver works를 쓰고 있고 이 경우 ssl은 naver에서 관리해 줌.(11년동안 신경 써 본적 없음)~~
  ~~ - 구독 현황에 구글 Workspace도 쓰고 있는 것으로 보이는데 구글 또는 Works로 이관을 권장하는 바임.~~
  ~~ - Whois를 사용하시겠다면 whois에 연락을 취하도록 하겠음.~~

3. **계정삭제**
- AWS에 있던 오범수(?) 계정 삭제(2026.12.06)
- 형상관리에 있는 퇴사자 계정 삭제(2026.12.06)
- **퇴사자의 것으로 보이는 외부 IP(221.148.114.22, 59.9.187.177)의 ssh 접속 차단 (2026.12.09)**

4. **CloudWatch (모니터링)**
- 서버(Ec2) 5대가 있는데 이 중 4대만 운영 중이나 사용율을 보면 사용하지 않는 것으로 보임.
- 일명 Server-A라고 불리는 Ec2 장비만 운영 중이라 할 수 있지만 다른 3대에 비해 사용율이 나올 뿐 이 역시 사용중이라 보기 어려움.
- **AWS의 자원에 사용율을 감시하는 CloudWatch 서비스를 사용 중인데 Ec2 자원에 대한 사용율이 매우 낮아 '감시'의 의미가 없어 해당 서비스는 삭제 하였음.**

5. **운영서비스 확인**
~~- AWS내에 구축 중인 서비스 목록(Erp, bastion, BASyMCo)을 확인하고 이 중 사용중인거과 사용하지 않은 것을 구분~~
~~- 해당 서비스들인 어떤 Ec2에서 작동 중인지 확인.~~
~~- 위에 언급함 바와 같이 사용율이 낮으므로 하나로 통합하던 삭제를 하는 것이 좋음.~~

6. **AWS Quick Search**
- **구독 해지(2026.12.10)**
~~- 데이타 분석툴인데 사용하고 있지 않고 구독료만 나가고 있음.~~
~~- 데이타를 S3에 백업은 받아놨음.~~


7. **Amazon Dev Ops Guru**
- **삭제하였음.**
~~- AWS에서도 서비스를 종료한 것이데 구독 중.~~
~~- '6.모니터' 와 마찬가지로 자원, 서비스를 감시하고 해결책을 제시하는 AI 서비스인데 언급한 바와 같이 이를 적용할만큼의 사용율이 나오지 않음~~


8. **FarmIT**
- FarmIT 홈페이지 만 운영(http://farmit.biomatz.com)
- 실질적인 접속이나 내부 연계 시스템이 없는데 사용할 것인지 ?
- 관련 자원들 (프로그램은 없고 정적 파일만 존재)

  | AWS 자원 | 현재 연결 | 이관 시 처리 |
  |---|---|---|
  | Route 53 | `biomatz.com` 호스팅 영역 `Z0756526CG9WVV22IS8O`의 `farmit.biomatz.com` A Alias | 새 호스팅 검증 후 이 레코드의 대상 변경 |
  | CloudFront | 배포 `E1VQAAI1HUQY07` · `d30mo022e2c55v.cloudfront.net` | 기본 문서 `index.html`, HTTP→HTTPS 리디렉션, 403·404 발생 시 `/index.html`을 200으로 반환하는 설정 확인 |
  | S3 | 서울 리전 `s3://biomatz-frontend/farmit-prod/` · HTML 4개, 이미지 12개, README 1개 | `farmit-prod/` 안의 파일을 경로 구조 그대로 복사. 같은 버킷을 홈페이지·ERP·BASyMCo도 사용 중 |
  | S3 원본 접근 제어 | CloudFront OAC `E1GKUUDL7SI8B5`와 버킷 정책 | 새 CloudFront가 비공개 S3를 원본으로 사용한다면 새 배포에 맞춰 접근 권한 설정 |
  | ACM 인증서 | 미국 동부 `us-east-1`의 `*.biomatz.com` 공유 인증서 · 2027-06-20 만료 | 새 호스팅에서 `farmit.biomatz.com`용 HTTPS 인증서 설정 |
  | AWS WAF | `CreatedByCloudFront-9da21dfc` · AWS 관리형 규칙 3개 | 동일한 보호가 필요하면 새 호스팅의 보안 설정에 반영 |
  | EC2·Lambda·API Gateway·RDS | CloudFront 원본 설정과 HTML 4개에서 직접 연결 미확인 | 정적 사이트 이관 범위에서 확인된 별도 백엔드 없음 |

9. 홈페이지(http://biomatz.com)
- 사전준비: 사내에 홈페이지 담당자를 지정, 담당자에게 홈페이지 형상관리 repository에 권한 부여, 담당자의 바이브코딩지원되는 AI 구독
- 현재 홈페이지에 대한 형상관리(dev.biomatz.com)가 적용 중임.
- 웹셀러에게 해당 형상관리에 접근권한을 부여하고 작업 내용을 형상관리에 반영하도록 함.
- 형상관리에 update된 소스를  담당자가 자신의 컴퓨터로 가져옴.
- 담당자의 컴퓨터에서 홈페이지를 확인하고 수정사항을 AI를 통해 반영함.(예: 글씨가 너무 작어, font. 크기를 끼워봐)
- 수정 과정에서 웹셀러에게 요청할 것이 있다면 작업을 요청하고 형상관리에 반영해 달라고 요청함.
- 담당자의 작업과 웹설레의 작업을 병합(merge)하여 완성된 소스를 만들어내고 형상관리에 반영함.
- 형상관리의 소스를 dev.biomatz.com 으로 반영하고 담당자의 장비에서 확인했던 내용이 잘 반영되었는지 확인함.
- 반영이 잘 되었다면 www.biomatz.com 로 이관을 함.
- 형상관리된 내용만 aws로 이관함. 담당자의 컴퓨터에 있는 내용을 바로 aws로 이관할 수 없음.
- 웹설러와 담당자는 형상관리로만 파일을 공유, 작업을 함. 메일/usb따위로는 하지 않음.
- 담당자와 웹셀러 모두 작업 전 형상관리 내용을 본인의 컴퓨터로 내려 받고서 그 상태에서 작업을 하고 작업물을 다시 형상관리에 반영한다.
* 상기내용에 대해 온리인으로 담당자에게 필요한 교육과 작업 환경을 지원하겠음

10. S3
- S3 정적 리소스 및 백업 분류
  [Excel 원본 다운로드](./s3-resource-classification-2026-12-10.xlsx?raw=true)
- 조회 2026-12-10 11:26 KST · 계정 소유 버킷 14개 및 CloudFront에 남은 원본 1개
- EFS·QuickSight 백업 버킷 전체 17.19 TB · CloudWatch 2026-12-08 · 경로별 용량 미분리
- biomatz-s3 현재 파일 177.93 GB · 버전 등 포함 19.49 TB · 과거 버전 용도 미분류
- 아래 표는 파일 단위 집계 결과입니다. EFS 백업 본체 용량은 위 버킷 지표에서 확인할 수 있습니다.
- 용량 단위는 1 GB = 10억 바이트, 1 TB = 1조 바이트입니다.

  | 분류 | 경로 수 | 집계 파일 수 | 집계 용량 (GB) | 분류 근거 및 범위 |
  |---|---:|---:|---:|---|
  | 정적 리소스 · 웹 연결 확인 | 11 | 1,836 | 0.173 | CloudFront 정적 배포 및 파일 배포 경로와 일치 |
  | 정적 리소스 · 연결 미확인 | 2 | 44 | 0.008 | 기존 홈페이지 이미지로 추정. 현재 배포 연결 미확인 |
  | 백업 | 2 | 32 | 0.005 | QuickSight는 파일 합계. EFS 본체는 버킷 저장량 시트 참조 |
  | 업무·연구 데이터 | 6 | 379 | 178.517 | 연구 원본, 업무 문서, 분석 결과 또는 DB |
  | 로그·배포·설정 | 8 | 3,757 | 0.230 | AWS 설정·배포 산출물 및 로그형 객체 |
  | 용도 미확인 | 1 | 1 | 0.000 | 파일 형식과 경로만으로 용도 미확인 |
  | 폴더 표시 | 17 | 24 | 0.000 | 크기 0인 폴더 표시 객체 포함 |
  | 현재 파일 없음 | 6 | 0 | 0.000 | 현재 파일이 없는 버킷 또는 CloudFront 경로 |
  | 원본 버킷 확인 불가 | 2 |  |  | CloudFront 설정상 존재하지만 S3가 NoSuchBucket 응답 |

- 두가지 형태 (1.백업용, 2.정적 리소스.연결)로 관리되고 있음.
- 이중 1번은 별도의 Storage를 장만하고 이쪽을 백업을 받고 AWS상에서는 삭제하고 필요 시 필요한 파일을 upload 하도록 함.
- 2번은 Cloud이관 작업 수행 시 신규서버의 Nginx 역할을 담당할 서버의 로컬스토리지로 이관시킴.
- 비용을 당장이라도 줄이기 위해서는 백업 데이타를 처리하는 것이 중요
~~서비스를 위해 운영 중인 데이타가 아닌 백업 데이타로 보임.~~
~~로컬로 다운로드 받고 aws에서는 삭제하는 것을 권장~~
현재 저장 공간 36.68 TB

11. EFS
~~사용자 1명. N명이 사용하는 것이 아니기 때문에 외부인원에게 서비스를 하기 전까지는 로컬로 다운로드 받고 AWS에서는 삭제할 것을 권장.~~
~~일명 Server-A라 지칭되는 ec2(가상머신)에서만 사용 중.~~
~~현재 외부사용자 또는 N명이 동시접속하여 사용 중이 아니므로 Server-A 급 사용의 데스크탑을 구매해서 사내에서 직접 사용하는 것이 좋음.~~
~~* 사내에 cloud를 관리할 인원도 없음. 데스크탑에 스토리지를 증설해서 사용하는 것이 최적의 선택이라 생각됩.~~
-'AWS vs Oracle 벤치마킹 및 TOBE 제안' 참조 바람
현재 저장 공간은 17.57TB

12. ECR
- Container Registry 저장소.
- 23개의 저장소를 사용 중인데 이중 15개는 inactive 상태인데 회사에 업무에 아무런 문제가 없다는건 삭제해도 된다라는 의미임.
- 8개가 active상태인데 사용율은 낮음. inactive 상태의 것을 삭제.
- **향 후 docker를 제거하는 방향으로 재개발하여 ECR를 사용하지 않는 것으로 추진함.**

13. Lambda
- 12개가 등록되어 있으나 사용 중인 것은 없음.
- 최근 한달간 호출 건수 0개. 비용 지불 없음
- **삭제해도 무방함.**

14. EC2 (가상머신)
- 본 서버는 외부 사용자에게 ssh로 cloud의 접속을 허용해 주는 중계 서비스임.
- 보안상의 취약점이 될 수 있어 삭제하였음. ** 외부에의 접속 기능을 2026.12.09 부터 차단하였음 **
- 데이타는 s3로 백업 받아놨음.
- biomatz 프로젝트 Bastion, Server-A 가상머신 중지
- biomatz_2의 3대 가상머신 중지 시킴.

15.Amazon OpenSource Search
- Elastic Logger Kibana의 Amazon 버전인데 데이타는 없으나 구독자체로만 비용이 지불됨.
- **사용이 없어 삭제 하였음.(2026.12.11)**

16. biomatz_2 ebs 정리
- biomatz_2 ebs 현황
  | EC2 | 삭제한 EBS | S3 압축본 |
  |---|---:|---:|
  | `opensearch-viewer` | 40 GiB | 9.43 GiB |
  | `biomatz-poc-chatbot-ec2` | 50 GiB | 4.33 GiB |
  | `biomatz-vpn-server` | 30 GiB | 9.47 GiB |
  | **합계** | **120 GiB** | **23.23 GiB** |

17. EFS@Biomatz
- IA에 있는 대부분이 백업용이고 접속 흔적이 없어 Archive로 이동시켰음.
- **전환비용이 있기 때문에 최소 2달은 유지해야 감가삼각이 됨.**
- 비용 현황

  | 운영 방식 | 월 저장료 추정 | Archive 전환 비용 |
  |---|---:|---:|
  | 현재 Bursting + IA | **$449** | — |
  | Elastic 처리량 + IA 유지 | **$331** | — |
  | Elastic 처리량 + 현재 IA의 90%를 Archive로 전환 | **$184** | 약 **$486** |

- biomatz 프로젝트 내 EFS 현황

  | 이름 | 파일 시스템 ID | 암호화 상태 | 총 크기 | Standard 크기 | IA 크기 | Archive 크기 | 프로비저닝된 처리량 (MiB/s) |
  |---|---|---|---:|---:|---:|---:|---:|
  | `Efs0` | `fs-05d12496887ca187f` | 암호화됨 | 15.98 TiB | 12.22 GiB | 893.99 GiB | 15.10 TiB | — |

***

# 분석해 본 결과 및 TO-BE 제안 
전체적으로 AWS에 배치되 자원의 사용율이 현저히 떨어짐.
사실 이 정도 사용율이라면 cloud 사용할 이유가 없고 써야한다면 비용이 저렴한 다른 cloud로 이관하는 것이 좋음.
## 작업우선순위
1. ssl설치는 우리가 직접할 수 없는 구조로 후이즈에 연락해 설치를 요청하고 필요한 비용을 지불한다.
2. 현재 aws상에 배포된 서비스(예: 바심코, 홈페이지, ERP, 검색, FarmIT) 와 그 사용정도를 파악. 
-  사용율이 없다는건는 개발을 잘못 했거나, 요구사항을 충족하지 못 해서 사용에 의미가 없다는 것이므로 유지하기보다는 과감히 삭제하고 새로 잘 만드는 것이 좋음.
- 삭제할 서비스와 유지할 서비스가 부분이 되어야 aws의 자원을 최적화 시킬 수 있음.
- aws의 자원은 거미줄처럼 묶여있기 때문에 어느 하나를 빼내서 삭제할 수 있는 구조가 아님. 프로세스에 입각해서 자원을 삭제할 지, 유지할 지를 결정해야 하므로 사용중인 서비스와 정리할 서비스를 명확히 하지 않으면 최적화할 수 없음.
3. 권장
- 사용율이 거의 0에 가까움. server-a 정도만 미미하게 사용 중.
- server-a급의 desktop과 내장 또는 외장형 스토리지를 확장 적용하여 사내에서 운영
-> cloud 구독료를 아끼고 그 만큼에 해당하는 자원을 구매하여 사내에서 직접 운영. 
-> 예상비용 500만원
  | EC2 | 확인한 연결 | 삭제 판단 |
  |---|---|---|
  | `Biomatz-ERP-PROD-API` | 운영 로드밸런서의 유일한 정상 대상. 최근 30일 요청 **14,646건** | 서비스 이관 또는 종료 결정 후 정리 |
  | `BASyMCo-PROD-API` | 운영 로드밸런서의 유일한 정상 대상. 최근 30일 요청 **69,640건** | 서비스 이관 또는 종료 결정 후 정리 |
  | `biomatz-server-A` | **17.57 TB EFS**에 연결된 것으로 확인된 서버 | 서버에서 실행하는 작업과 데이터 이관 범위를 확인한 후 정리 |
  | `biomatz-bastion` | Server-A·ERP·HeadNode에 대한 관리 접속 경로가 보안 그룹에 설정되어 있음. 실제 사용 여부는 미확인 | 대체 접속 경로 확인 후 중지 테스트 |
  | `HeadNode` | `biomatz-hpc-cluster` 소속이며 현재 **중지 상태**. `ParallelCluster`와 `ParallelClusterUI`는 Lambda에 연결되어 있음 | **우선 정리 후보.** 클러스터를 폐기해도 된다면 보관할 EBS 데이터를 확인한 뒤 클러스터 단위로 정리 |


# 홈페이지 구축 방안
## precodition
- 'claude anthropic' 을 유료 구독해야 함. IT, 홈페이지의 지식을 보유한 인원이 없으므로 AI의 도움을 받도록 함. 별도의 공용 컴퓨터 장비에 세팅할 것을 권장함.
- Cloud에 이관은 전문가에 요청,의뢰할 것
- 하지만 형상관리에 대한 개념은 숙지 하기 바람.

## 진행순서
1. 내부에 우선 홈페이지를 담당할 직원을 지정하고 이 인원은 GitHub에 회원가입을 함.
2. GitHub 최고관리자(supervisor)는 이 인원에게 아래의 repository에 admin 권한을 부여하고 담당자(admin)를 '관리자의 초대'에 응함으로써 해당 repository를 책임지게 됨.

  https://github.com/BIOMATZ/biomatz-landing-frontend.git 

3. 작업을 수행할 컴퓨터에  홈페이지 작업 공간(디렉토리)을 만듦. 예: c:/proj/homepage
4. claude anthropic(이하 claude라고 함)을 설치하고 로그인 함.
5. claude에게 github cli(command line interface)를 설치해 달라고 하고 요청하고 지시에 따른다. 이때 github에 로그인하라고 할텐데 'admin' 계정으로 로그인한다. (supervisor 계정은 사용하지 않음)
5.git cli에 설치 완료 되면 형상관리 repository에 있는 소스코드를 작업디렉토리로 가져와 달라고 요청함.
6. 다운로드가 완료되면 claude에게 이를 실행할 수 있는 환경을 설치해 달라고 요청함. 그럼 node 라는 프로그램과 개발된 홈페이지를 실행하기 위한 프로그램이 같이 설치되게 됨. 
7.설치가 완료되면 claude에게 홈페이지를 실행해 줘 라고 함. 그럼 http://127.0.0.01:8898 또는 http://localhost:8898로 실행되었습니다 와 같은 메세지가 나옴. 이를 클릭하여 홈페이지를 확인해 볼 수 있음. '8898'은 port 번호라고 하는데 이 숫자를 바뀔 수 있음. 진행간에 'npm install'을 해 주세요라고 나올 수 있음. 지시에 따라 실행해 주면 됨.

8.홈페이지를 보고 수정하고 싶은 부분이 있다면 claude에게 지시를 함. 
예: footer에 회사 주소 '서울시~~~~' 를 넣어줘.
예: A상품 이미지를 첨부 파일로 업로드하는 이미지료 교체해 줘.

9.claude에게 지시한 내용을 브라우저 reload(ctl+f5)를 통해 반영되었는지 확인. 맘에 드는 산출물이 나올때까지 이와 같이 반복
10. 만족스러운 결과가 나왔다면 claud에게 소스코드를 형상관리에 반영해 줘 라고 지시함.
11. 소스코드 반영이 cloud 담당자에게 형상괸리에 반영된 것을 '배포' 해 달라고 요청함. 이 단계부터는 cloud 담당자가 처리해야 함.

## 주의
홈페이지 반영할 산출물은 형상관리를 통해서만 공유함.
반영된 소스코드는 배포후 dev.biomatz.com 에서 확인 가능함.

12. dev.biomatz.com의 결과물이 확인되면 다시 cloud 담당자에게 '배포'를 요청한다.
13. 배포가 완료되었다면 biomatz.com 에서 확인할 수 있음.
14. 수정이 필요하면 claude에세 지시를 하고(작업디렉토리) 형상관리에 배포함. cloud 담당자에게 배포(to dev.biomatz.com)를 요청함. 만족스러우면 cloud 담당자에게 배포(to biomatz.com 또는 운영환경)를 요청함

추후에 cloud 담당자가 지정되면 배포 방법은 알려드림.

***
# 홈페이지 산출물 공유 및 배포 흐름

![발주처와 디자인업체가 GitHub로 소스와 이미지를 공유하고, 발주처가 필요 시 Claude로 수정한 뒤 DEV(개발환경)에서 검수한 버전을 클라우드 담당자가 PROD(운영환경)에 배포하는 흐름](./website-delivery-workflow.png)

***
# 데이타 분석을 위한 AWS vs Oracle 벤치마킹 및 TOBE 제안
## 목적
aws 에서 운영 중인 일명 'server-A'에서의 작업이 오라클 클라우드 환경에서도 동일한 결과로 수행하는지를 확인하고 최적의 사용율을 보장할 수 있는 스펙을 찾고 비용을 최소, 최적화하고자 함.

## 실행 환경
### case1,2 AWS  -> Oracle
- CPU : 32 -> 16
- RAM : 64 -> 32GB
* 테스트 시간 : '2026.12.08 18:44~20:19

### case3, AWS  -> Oracle
- CPU : 32 -> 24 ( case2 대비 8개 증설)
- RAM : 64 -> 32GB
* 테스트 시간 : '2026.12.09 10:18~11:15


## 결론
- 테스트를 위해 제공받은 python 코드(real world)가 panda api를 사용하고 있어 RAM 보다는 CPU power가 중요함. (보유 중인 다른 소크 코드 분석 필요)
- AWS에서 적용 중인 사양은 32 CPU, RAM 64 GB를 사용 중인데 이에 대한 사용율이 높지 않아 24cpu, RAM 32GB가 적정한 것으로 판단.
- 소스코드를 refactoring하여 RAM사용율을 높여 분석효율(시간단축, 자원 활용 시간 최소화)을 향상시켜보는 시도도 의미 있음.
- AWS에서 오라클로 이관 검토 필요 
- data를 EFS 저장소에 업로드하는데 EFS( 다른 Cloud에서는 NFS라고 함)는 여러 사용자, 여러 서버에서, 동시에 데이타를 공유할 때 사용하는 저장형태이므로 지금 고비용의 EFS를 써야하는지 검토 바람.
- 동시에, 여러 서버나 사용자가 분석을 수행하는 것이 아니라면 서버 자체에 디스크(저장소)를 부착시키는 것이 속도, 가격면에서 유리함.

### 분석 실행 아키텍처와 보안 비교

#### AS-IS · 1안 — SSH 및 JupyterLab

```mermaid
flowchart LR
    U["분석 사용자"]
    subgraph S["분석 서버"]
        SSH["SSH<br/>서버 셸"]
        J["JupyterLab<br/>.sh / .py 업로드 및 실행"]
        P["분석 프로세스<br/>접속·실행 계정 권한으로 동작"]
        D[("작업 데이터 및 결과")]
        SSH --> P
        J --> P
        P <-->|"읽기·쓰기"| D
    end
    U -->|"SSH 인증"| SSH
    U -->|"JupyterLab 접속"| J

    style SSH fill:#fff1e9,stroke:#b84a21,color:#371b10
    style P fill:#fff1e9,stroke:#b84a21,color:#371b10
```

#### TO-BE · 2안 — 웹 애플리케이션에서 업로드 후 실행

```mermaid
flowchart LR
    U["분석 사용자"]
    subgraph W["웹 서비스"]
        A["웹 애플리케이션<br/>로그인 · 작업별 권한 확인"]
        Q["작업 제출<br/>입력 파일과 실행 요청 전달"]
        A --> Q
    end
    subgraph X["격리된 분석 실행 영역"]
        R["작업별 실행 환경<br/>제한된 권한으로 .py 실행"]
        D[("작업별 입력 및 결과")]
        R -->|"결과 저장"| D
        D -->|"해당 작업 입력만 읽기"| R
    end
    U -->|"HTTPS · 해석 파일 및 .py 업로드 · Run"| A
    Q -->|"승인된 작업 전달"| R
    D -->|"권한 확인 후 결과 제공"| A
    U -. "분석 서버 SSH 접속 경로 차단" .-> B["SSH 차단"]

    style B fill:#fff1e9,stroke:#b84a21,color:#371b10
    style R fill:#e7f6ef,stroke:#16704f,color:#143e31
```

  | 보안 관점 | 1안 · SSH 및 JupyterLab | 2안 · 웹 애플리케이션 |
  |---|---|---|
  | 장점 | 기존 접속 체계를 활용할 수 있고, 운영자가 셸에서 실행 상태를 직접 확인할 수 있음 | 분석 사용자에게 SSH 계정을 부여하지 않고, 로그인·업로드·실행·결과 조회를 작업 단위로 통제하고 기록할 수 있음 |
  | 단점 | SSH나 JupyterLab 계정이 탈취되면 해당 계정의 권한 범위에서 명령 실행과 파일 접근이 가능함 | 웹 인증·파일 업로드·결과 조회가 새 보안 관리 대상이 됨. 업로드된 Python 코드는 실행 환경의 권한을 사용하므로 작업 격리가 약하면 다른 데이터나 자원에 영향을 줄 수 있음 |
  | 핵심 통제 | SSH와 JupyterLab 접속 범위 제한, 계정별 최소 권한, 접속·실행 기록 | 분석 서버로의 사용자 SSH 경로 차단, 작업별 파일 접근 권한 확인, 업로드 코드의 격리 실행, 외부 통신 및 실행 시간·자원 제한 |

**발표 요점** · 1안은 사용자가 서버에 접속해 직접 실행합니다. 2안은 사용자가 웹에서 작업을 제출하고 제한된 실행 환경이 코드를 실행합니다. SSH를 차단해도 업로드한 Python은 서버 측에서 실행되므로, 2안의 보안은 작업별 격리와 최소 권한 적용에 달려 있습니다.

## Case_1
Biomatz에서 제공해 준 dummy data 를 갖고 수행.
### 결론
![dummy](image.png)

## Case_2
- Biomatz에서 제공해 준 Real World Data 로 수행
- 16CPU, RAM 32GB으로 수행. 
- 소요시간 : 92분 32초
![RealWorldData](./benchmart_output_images/case_2_realworld.png)

## Case_3
- Biomatz에서 제공해 준 Real World Data 로 수행
- 24CPU, RAM 32GB으로 수행. 
- case2 대비 case3 소요시간 92분 -> 65분으로 단축.
- RAM 6GB 사용으로 저조. RAM을 활용할 수 있는 구조로 코드 변경 검토 권장.
![RealWorldData](./benchmart_output_images/case3_realworld.png)

## 분석 결과 확인
* 결과표를 열려면 JupyterLab 로그인이 필요합니다.

  | 실행 | 결과표 |
  |---|---|
  | 1차 · 테스트 데이터 | [QUAST 결과표 열기](https://146.56.189.56/lab/tree/test-output/2.unicycler_output/test/quast/summary.html) |
  | 2차 · 원본 데이터 | [QUAST 결과표 열기](https://146.56.189.56/lab/tree/original-output/2.unicycler_output/original/quast/summary.html) |
  | 3차 · 원본 데이터 재실행 | [QUAST 결과표 열기](https://146.56.189.56/lab/tree/original-output-2026-12-09-101850/2.unicycler_output/original/quast/summary.html) |

***
## Route 53
- 도메인을 등록하고 dns를 aws에서 이용하면 비용이 발생함.
- 가비아로 이관하여 등록비를 최소로 하고 dns사용료를 0원으로 할 수 있음.
- SSL(보안통신)은 Let's Encrypt 무료 버전으로 자동으로 배포되도록 조치

# 자원통합
## 개요
- 현재 시스템 아키텍쳐는 교과서적으로 구성되어 있어 '구조(아키텍쳐)'자체로는 완벽함.
- 단, 현재 현저희 낮은 사용율과 그 높은 비용을 감암했을 때 조정이 필요하다고 보임.
- 외부침입 가능 및 암호구간없는 접속 환경은 우선 접속 차단하고 우회할 수 있도록 조치함.
- 시스템 이관이라는 복잡한 절차가 필요한 것을 제외한 나머지 것 중 사용이 없는 자원에 대해서 비용 절감을 위해 구독중지 및 삭제하였음.(작업일지 참조바람)
- ~~aws내에 있는 ec2서버의  사용율이 평균 2%가 안 되므로 한 대의 서버와 'server-A'와 '통합 서버' 1대하여 총 2대를 운영하고 관련 리소스를 재편하할 것을 권장~~

## 추진방향
- 사내에서 개발하여 운영 중이 office, farmit, 분석툴(server-a), basymco 이상 4개의 독립적인 애플리케이션 과 각 각의 다양한 자원을 간소화하고 가상머신 중심으로 통합함.
- 해당 시스템의 접속은 http/https로 만 접속 가능하도록 함. 기존의 ssh 접속은 일체 불허함.
- 퇴사자한테 배포된 보안키 (pem,ppk) 파일을 파기하고 새로 생성
- 개발환경과 운영 환경을 분리
- 요청 시 ip filtering 적용 가능

## 이관순서
1. biomatz 홈페이지

   개발 환경 `dev.biomatz.com`에서 변경사항을 검수한 뒤, 검수한 결과를 운영 환경 `biomatz.com`에 배포합니다. AWS 자원은 2026-12-12에 조회했습니다.

   | AWS 자원 및 배포 항목 | 운영 `biomatz.com` | 개발 `dev.biomatz.com` |
   |---|---|---|
   | Route 53 | `biomatz.com`과 `www.biomatz.com`의 A Alias가 `d20nwe6swxhi5p.cloudfront.net`을 가리킴 | `dev.biomatz.com`의 A Alias가 `d2ytvxg6154s40.cloudfront.net`을 가리킴 |
   | CloudFront | 배포 `E1FYJFD1BHRK82` 활성, 홈페이지 HTTPS 200 응답 확인 | 배포 `E16YW45JOSL7WM` 활성, 홈페이지 HTTPS 200 응답 확인 |
   | S3 정적 파일 원본 | `s3://biomatz-frontend/landing-prod/` | `s3://biomatz-frontend/landing-dev/` |
   | S3 원본 접근 제어 | 서울 리전(`ap-northeast-2`) 버킷과 CloudFront OAC `E1GKUUDL7SI8B5` 공유 | 같은 버킷과 OAC를 사용하며, 개발 전용 경로에서 파일 제공 |
   | HTTPS 인증서 | 미국 동부(`us-east-1`) ACM 인증서 `biomatz.com`, 만료일 2027-06-20 | 운영과 같은 인증서 사용, `*.biomatz.com`에 포함 |
   | CloudFront 동작 | HTTP → HTTPS 리디렉션, 기본 문서 `index.html`, 403·404는 `/index.html`로 200 응답 | 운영과 동일 |
   | AWS WAF 및 엣지 함수 | CloudFront에 연결된 Web ACL, CloudFront Functions, Lambda@Edge 없음 | 운영과 동일 |
   | 프런트엔드 API 설정 | `api.biomatz.com` → Elastic Beanstalk 환경 `Biomatz-ERP-PROD-API`의 서울 리전 Application Load Balancer | `api.dev.biomatz.com`의 Route 53 A Alias는 설정돼 있으나, 대상 로드밸런서와 도메인 해석을 확인하지 못함 |
   | GitHub Actions 배포 | 검수한 변경사항을 `main`에 반영하면 운영 경로에 빌드 결과를 업로드하고 CloudFront 캐시 무효화 실행 | `dev`에 푸시하면 개발 경로에 빌드 결과를 업로드하고 CloudFront 캐시 무효화 실행 |

2. farmit 홈페이지

   | AWS 자원 | `farmit.biomatz.com` 연결 현황 (2026-12-12 조회) |
   |---|---|
   | Route 53 | `biomatz.com` 호스팅 영역의 A Alias가 `d30mo022e2c55v.cloudfront.net`을 가리킴 |
   | CloudFront | 배포 `E1VQAAI1HUQY07` 활성. HTTP → HTTPS 리디렉션, 기본 문서 `index.html`, 403·404는 `/index.html`로 200 응답 |
   | S3 정적 파일 원본 | 서울 리전(`ap-northeast-2`)의 `s3://biomatz-frontend/farmit-prod/`. HTML 4개, 이미지 12개, README 1개 |
   | S3 원본 접근 제어 | CloudFront OAC `E1GKUUDL7SI8B5`로 S3 원본에 접근 |
   | ACM 인증서 | 미국 동부(`us-east-1`)의 공유 인증서 `biomatz.com` 사용. `*.biomatz.com`에 포함되며 만료일은 2027-06-20 |
   | AWS WAF | CloudFront Web ACL `CreatedByCloudFront-9da21dfc` 연결. AWS 관리형 규칙 그룹 3개 적용 |
   | 백엔드 및 앱 연결 | CloudFront 원본은 S3 1개이며 CloudFront Functions와 Lambda@Edge 연결 없음. 홈페이지의 앱 시작 링크는 [`dev.farmit.app`](https://dev.farmit.app/)으로 연결됨. |

3. server-A
4. office 및 ERP 운영 API

   **2026-12-23 복구 후 확인 기준.** `office.biomatz.com`이 제공하는 ERP 웹 화면은 사용자 브라우저에서 `api.office.biomatz.com`을 직접 호출합니다. `api.biomatz.com`도 같은 운영 API 로드밸런서로 연결됩니다.

   ```mermaid
   flowchart LR
       User["ERP 사용자 브라우저"]

       subgraph Web["ERP 웹 화면"]
           Office["Route 53<br/>office.biomatz.com"]
           CF["CloudFront<br/>E35GU1ACRHWB4V"]
           S3[("S3 정적 파일<br/>biomatz-frontend/erp-prod/")]
           Office --> CF -->|"S3 원본 접근 제어"| S3
       end

       subgraph API["ERP 운영 API · 서울 리전"]
           OfficeAPI["Route 53<br/>api.office.biomatz.com"]
           CompanyAPI["Route 53<br/>api.biomatz.com"]
           ALB["Application Load Balancer<br/>HTTPS 443"]
           TG["대상 그룹<br/>awseb-AWSEB-NRCTO6GUE74H"]
           EC2["EC2 · ERP 애플리케이션<br/>i-04a4bd3e673d96835"]
           EB["Elastic Beanstalk<br/>Biomatz-ERP-PROD-API"]
           ASG["Auto Scaling<br/>최소 1대 · 최대 2대"]
           OfficeAPI --> ALB
           CompanyAPI --> ALB
           ALB --> TG --> EC2
           EB -. 관리 .-> ALB
           EB -. 관리 .-> ASG
           ASG -. 인스턴스 관리 .-> EC2
       end

       User -->|"웹 화면 요청"| Office
       User -->|"웹 코드에서 인증 API 호출"| OfficeAPI
       EC2 -. "보안 그룹에서 TCP 80 허용" .-> BAS["BASyMCo-PROD-API 보안 그룹"]
   ```

   | AWS 자원 | 현재 연결과 상태 |
   |---|---|
   | Route 53 | `office.biomatz.com`은 `d1e2p84evoocwh.cloudfront.net`을 가리킵니다. `api.office.biomatz.com`과 `api.biomatz.com`은 복구한 ERP 로드밸런서를 가리킵니다. |
   | CloudFront 및 S3 | CloudFront 배포 `E35GU1ACRHWB4V`는 활성 상태이며, 기본 문서는 `index.html`입니다. 원본은 서울 리전의 `s3://biomatz-frontend/erp-prod/`이고, S3 접근에는 OAC `E1GKUUDL7SI8B5`를 사용합니다. 웹 배포에는 Web ACL, CloudFront Functions, Lambda@Edge가 연결돼 있지 않습니다. |
   | HTTPS | 웹 화면은 미국 동부 리전(`us-east-1`)의 공유 ACM 인증서를, API 로드밸런서는 서울 리전(`ap-northeast-2`)의 ACM 인증서를 사용합니다. |
   | 로드밸런서 및 대상 그룹 | `awseb--AWSEB-hlnp4MkzEVnu-1914400445.ap-northeast-2.elb.amazonaws.com`의 HTTPS 443 리스너가 `awseb-AWSEB-NRCTO6GUE74H` 대상 그룹으로 요청을 전달합니다. |
   | Elastic Beanstalk 및 EC2 | `Biomatz-ERP-PROD-API`(`e-im7pmsmm5s`)는 `Ready / Green`입니다. Auto Scaling은 최소 1대, 최대 2대, 희망 용량 1대이며, `i-04a4bd3e673d96835`(`t4g.medium`, `ap-northeast-2a`)가 실행 중이고 로드밸런서 상태는 `healthy`입니다. |
   | BASyMCo 연동 | 복구된 ERP 보안 그룹에서 BASyMCo 운영 보안 그룹으로 TCP 80 접근을 허용하는 기존 규칙을 복원했습니다. 이 규칙으로 확인한 범위는 네트워크 접근 허용이며, 실제 기능별 호출 여부는 확인하지 않았습니다. |
   | RDS | 기존 작업일지에 `AWS_RDS_HOST` 사용 기록이 있습니다. 현재 데이터베이스 인스턴스 또는 클러스터는 식별하지 못했습니다. |
   | 백업 | 종료 전 원본 EC2의 AMI `ami-07c1f12e54982929b`와 EBS 스냅샷 `snap-0f61c711f37d3ae37`을 보관하고 있습니다. AMI는 `available`입니다. |

   **웹과 API를 독립적으로 종료하기 어려운 이유**

   - 2026-12-23 ERP API 환경과 두 API DNS 별칭을 제거했을 때, `office.biomatz.com`은 CloudFront에서 HTTP `200`으로 계속 열렸습니다. 하지만 배포된 웹 코드의 인증 요청 주소인 `api.office.biomatz.com/api/employee/authenticate`에 연결할 수 없었습니다. 정적 웹 페이지의 HTTP `200`만으로 ERP 로그인이나 업무 기능의 정상 여부를 판단할 수 없습니다. [배포된 ERP 웹 코드](https://office.biomatz.com/assets/index-B-8F2zPI.js)
   - 복구 후에는 웹 화면과 인증 API의 브라우저 사전 요청(`OPTIONS`)이 HTTP `200`을 반환했고, API가 `https://office.biomatz.com`을 허용하는 것을 확인했습니다. 실제 사용자 로그인과 로그인 이후 업무 기능은 검증 범위에 포함되지 않았습니다.
   - 웹과 API의 AWS 자원은 각각 이관할 수 있습니다. 다만 `office.biomatz.com`을 계속 운영하려면 기존 API 주소와 인증 흐름을 유지하거나, 대체 API에 맞춰 프런트엔드 설정을 변경하고 배포해야 합니다. 기존 API를 종료하기 전에 대체 환경에서 DNS·HTTPS·CORS, 실제 사용자 로그인, 주요 ERP 업무 기능을 확인해야 합니다. 같은 로드밸런서를 사용하는 `api.biomatz.com`의 호출처와 별도로 유지할 데이터베이스도 확인 대상입니다.

5. BASyMCo

   | AWS 자원 | `basymco.biomatz.com` 연결 현황 (2026-12-12 조회) |
   |---|---|
   | Route 53 | `basymco.biomatz.com`의 A Alias는 `d1obe06ggz4jv3.cloudfront.net`을 가리킴. `api.basymco.biomatz.com`의 A Alias는 서울 리전의 BASyMCo 로드밸런서를 가리킴 |
   | CloudFront | 배포 `E1LUXHWD450ZKI` 활성. HTTP → HTTPS 리디렉션, 기본 문서 `index.html`, 403·404는 `/index.html`로 200 응답. 홈페이지 HTTPS 200 응답 확인 |
   | S3 정적 파일 원본 | 서울 리전(`ap-northeast-2`)의 `s3://biomatz-frontend/prod/`. 기본 문서 `index.html` 확인 |
   | S3 원본 접근 제어 | CloudFront OAC `E1GKUUDL7SI8B5`로 S3 원본에 접근 |
   | ACM 인증서 | 웹 배포는 미국 동부(`us-east-1`)의 공유 인증서 `biomatz.com` 사용. `basymco.biomatz.com`은 `*.biomatz.com`에 포함되며 만료일은 2027-06-20 |
   | AWS WAF 및 엣지 함수 | 웹 CloudFront 배포에 연결된 Web ACL, CloudFront Functions, Lambda@Edge 없음 |
   | Application Load Balancer | `api.basymco.biomatz.com` → 서울 리전 `awseb--AWSEB-Ar899E1rVXj2` → 대상 그룹 `awseb-AWSEB-K9JFLC1FFSNJ` |
   | Elastic Beanstalk 및 EC2 | 운영 API 환경 `BASyMCo-PROD-API`는 `Ready` / `Green`. 대상 그룹의 EC2 `i-0faa24618888f69b1` (`t4g.large`) 1대가 실행 중이며 로드밸런서 상태 확인 결과 정상 |
   | RDS | 조회한 Elastic Beanstalk 설정에서 연결된 DB 인스턴스 또는 클러스터 ID를 확인하지 못함 |


~~## 시스템별 자원 배치 현황~~
~~### 1. 홈페이지 - biomatz.com~~
~~### 2. 홈페이지 - farmit.biomatz.com~~
~~### 3. office.biomatz.com~~
~~- 관련 자원 현황(구성요소)~~
~~  | 구간 | 확인한 자원 |~~
~~  |---|---|~~
~~  | 웹 화면 | `office.biomatz.com` → **CloudFront → S3**. ERP 프런트엔드 배포 설정의 S3 경로는 `s3://biomatz-frontend/erp-prod/`입니다. |~~
~~  | API | 웹 화면이 **`api.office.biomatz.com`**을 호출합니다. 이 주소는 **`Biomatz-ERP-PROD-API`**의 Beanstalk 주소와 같은 로드밸런서 IP로 해석됩니다. |~~
~~  | EC2 | 지난 AWS 조회에서 ERP의 정상 대상은 **`i-0920b7e7a92fd5bb2` (`t4g.medium`)** 1대였습니다. |~~
~~  | Lambda | 확인한 API 경로는 ERP 로드밸런서로 연결됩니다. CloudFront의 Lambda@Edge 연결 여부는 AWS ~~재인증 후 확인할 수 있습니다. |~~
~~  | RDS | ERP 운영 배포가 `AWS_RDS_HOST`를 DB 호스트로 사용합니다. ~~
~~**실제 연결된 RDS 인스턴스 또는 클러스터 ID**는 아직 확인하지 못했습니다. |~~



# Biomatz_2 현황
1. biomatz_2의 eip 할당 현황
  | Elastic IP | 연결 리소스 | 상태 |
  |---|---|---|
  | `3.34.68.145` | EC2 `biomatz-poc-chatbot-ec2` | 중지 |
  | `3.35.64.202` | EC2 `biomatz-vpn-server` | 중지 |
  | `3.34.78.6`, `43.202.87.189` | Application Load Balancer `biomatz-poc-xalb-embedding` | 활성 |
  | `43.203.65.200` | NAT Gateway `biomatz-poc-nat` | 사용 가능 |