**# 배포자동화(CI/CD)**

- CI : 테스트, 빌드 자동 (도구로 Github Actions를 사용)
- CD : 배포 자동 (도구로 CodeDeploy를 사용)  

**# 무중단배포**

- 무중단 배포 (도구로 Nginx를 사용)

![Github Actions + CodeDeploy + Nginx2](https://user-images.githubusercontent.com/97428109/160569872-491c56fe-70b4-499c-aa0a-2fcaf8053e56.png)

**# 배포 플로우**

* Github Actions에서 프로젝트 빌드 후, jar 파일을 압축해서 S3에 업로드합니다.
* 이어서 CodeDeploy에게 S3에 있는 jar 파일을 가지고 배포를 진행해달라고 전달합니다.
* CodeDeploy는 배포할 EC2 인스턴스 내부에 있는 CodeDeploy Agent에게 배포 명령을 내리고, Agent는 jar 파일을 S3에서 받아서 주어진 스크립트에 따라 배포를 진행합니다.
* 새로운 Spring Boot WAS를 띄우고, Nginx 스위칭을 통해 무중단 배포를 할 수 있도록 Agent에게 배포 스크립트를 제공합니다.

**# GitHub Actions의 개념**

Github Actions은 18년에 공개되어 베타 테스트를 거쳐 19년 부터 서비스를 하고 있는 비교적 최신 기술이다. 
Github Actions은 Github 저장소를 기반으로 소프트웨어 개발 Workflow를 자동화 할 수 있는 도구이다.
간단하게 말하자면 Github에서 직접 제공하는 CI/CD 도구라고 할 수 있다.
Workflow는 Github 저장소에서 발생하는 build, test, package, release, deploy 등 다양한 이벤트를 기반으로 직접 원하는 Workflow를 만들 수 있다.
Workflow는 Runners라고 불리는 Github에서 호스팅 하는 Linux, macOS, Windows 환경에서 실행된다.
그리고 이 Runners를 사용자가 직접 호스팅하는 환경에서 직접 구동시킬 수도 있다.(self-hosted runner)
Github 마켓 플레이스에는 여러 사람이 공유한 Workflow는 찾을 수 있으며, 자신이 직접 만들어서 공유할 수도 있다.
사용료는 public 저장소는 무료이며, private저장소는 해당 계정에 부여된 무료 사용량 이후에 과금이 부과된다.
Github 무료 계정의 전체 비공개 저장소를 기준으로 한달에 500MB 스토리지와 실행 시간 2,000분(minute)까지 제공된다.

**# GitHub Actions 사용 이점**

* 기존의 Circle CI / Travis CI / Jenkins CI와 같은 서비스 또는 설치형 CI처럼 Github에서도 Actions이라는 CI툴을 선보였으며 별다른 복잡한 절차 없이 Github을 통해 사용할 수 있다는 장점이 있다.
* 워크 플로우 복제 용이
* GitHub와 통합
* 라이브 로그
* 다중 컨테이너 테스트
* 리눅스, 맥, 윈도우, ARM 및 컨테이너를 쉽게 빌드, 테스트
* 여러 운영체제 및 런타임 버전에서 동시 테스트 가능
* 모든 언어 어플리케이션 빌드, 테스트 및 배포
* Github Marketplace 를 통해 서로 공유 할 수 있다는 것 입니다. 다른 개발자가 작성한 액션을 재사용 할 수 있으므로 충분한 시간을 절약하고 이미 사용 가능한 코드를 다시 작성하지 않아도된다.

**# GitHub Actions를 사용하여 배포 자동화를 하는 이유**

Circle CI / Travis CI / Jenkins CI와 같이 별도의 설치과정 없이 Github의 Action을 통해 간단히 사용할 수 있다는 장점이 가장 컸다.
현재 하는 프로젝트가 규모가 크지 않은 작은 프로젝트 이기도 하고 또 다른 이유로는 Github의 다양한 기능들을 써보고 싶었는데 지금 이 기회에 써보고 싶다는 생각이 강하게 들어 망설임 없이 결정하게 되었다.


***


**# Nginx란?**

엔진엑스(Nginx)는 Igor Sysoev라는 러시아 개발자가 동시접속 처리에 특화된 웹 서버 프로그램이다. Apache보다 동작이 단순하고, 전달자 역할만 하기 때문에 동시접속 처리에 특화되어 있다.
동시접속자(약 700명) 이상이라면 서버를 증설하거나 Nginx 환경을 권장한다고 한다. 

**# Nginx의 역할**

* 정적 파일을 처리하는 HTTP 서버로서의 역할
웹서버의 역할은 HTML, CSS, Javascript, 이미지와 같은 정보를 웹 브라우저(Chrome, Iexplore, Opera, Firefox 등)에 전송하는 역할을 한다. (HTTP 프로토콜을 준수)
* 응용프로그램 서버에 요청을 보내는 리버스 프록시로서의 역할
두번째 역할은 리버스 프록시(reverse proxy)인데, 한마디로 말하면 클라이언트는 가짜 서버에 요청(request)하면, 프록시 서버가 배후 서버(reverse server)로부터 데이터를 가져오는 역할을 한다. 여기서 프록시 서버가 Nginx, 리버스 서버가 응용프로그램 서버를 의미한다.
웹 응용프로그램 서버에 리버스 프록시(Nginx)를 두는 이유는 요청(request)에 대한 버퍼링이 있기 때문이다. 클라이언트가 직접 App 서버에 직접 요청하는 경우, 프로세스 1개가 응답 대기 상태가 되어야만 한다. 따라서 프록시 서버를 둠으로써 요청을 배분하는 역할을 한다.
nginx.conf 파일에서 location 지시어를 사용하여 요청을 배분한다.
* Nginx는 비동기 처리 방식(Event-Drive) 방식을 채택하고 있다.
(1)동기(Synchronous) : A가 B에게 데이터를 요청했을 때, 이 요청에 따른 응답을 주어야만 A가 다시 작업 처리가 가능 (하나의 요청, 하나의 작업에 충실)
(2)비동기(Asynchronous) : A의 요청을 B가 즉시 주지 않아도, A의 유휴시간으로 또 다른 작업 처리가 가능한 방식

**# Nginx를 사용하여 무중단 배포를 하는 이유**

가장 큰 이유는 가장 저렴하기 떄문이다.
또 기존에 쓰던 EC2에 적용하면 되어서 인스턴스를 하나 더 만들지 않아도 된다.
하나의 EC2 혹은 리눅스 서버에 Nginx 1대와 스프링부트 jar를 2대를 사용하면 된다.
Nginx는 80(http), 443(https) 포트를 할당하고,
스프링부트1은 8081포트로,
스프링부트2는 8082포트로 실행한다.

