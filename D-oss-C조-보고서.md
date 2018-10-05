### 1. Git/Github PR로 이름을 쓰는 실습에서는
먼저 팀원 모두가 자기의 계정에다가 README 파일을 새로 생성해서 팀 페이지에다가 pull-request
를 걸어서 먼저 마스터것을 merge한다. 
여기서 push, pull request, rebase에 관한것을 먼저 설명하자면
* push 란 현재까지의 역사를 Github에 밀어넣는 작업이다. git 실습에서 먼저 github에 넣기 위해서는
먼저 커밋할 목록에 추가하는 add명령을 사용하여 목록에 추가한후, commit명령을 통해 커밋을 만든후 
push를 이용해서 밀어넣는것이다. 

이렇게 push를 하게되면 github에 들어가서 본인프로젝트의 commit기록을 눌러보면 본인이 추가한 commit이 나오게 된다.

* pull-request란 다른 프로젝트에 내가 만든 commit을 제출한다는 의미이다.
이는 상대방 프로젝트를 fork해서 commit내용을 pull-reqeust에 제출한다.
이때 fork는 본인 프로젝트를 대상으로 하는것이 아닌, 원본프로젝트에 들어가서 fork를 누르고
clone으로 fork한 repo에서 복사한 URL을 받아온다.

* 마지막으로 rebase란 내가 push하기 전에 이미 다른사람이 push한 경우 충돌이 발생할 수 있다.
이때 나의 base를 다른사람이 push한걸로 갱신할 필요가 있는데, 이때 하는것이 rebase 작업이다. rebase를 할경우, 다른사람이 push헸던걸 fetch한 후 나의 것을 합쳐서 rebase한 후 이를 다시 최종적으로 push하게 되는것을 말한다.

##### 우리의 C조같은 경우에는 많은 충돌이 발생했는데, 
처음의 master가 merge를 한 후에 각각이 push를 동시에 하는 바람에 계속 다시 fetch를 해와서
rebase를 시켜야 하는 상황이 발생했다. 이로 인해 한 사람이 push를 끝낼때까지 기다리느라 
시간이 많이 소요되게 되었다.
단순히 add, commit하고 push하는 작업은 수월해 보였으나, 계속 수정을 해야할 경우에는
fetch를 통해서 rebase를 해서 다시 add하고 commit하고 push해야하는것이 조금 어려웠다.
하지만 팀원들이 모두 한사람이 merge가 될때까지 다같이 코드를 수정해주고 봐주며, 이름 한줄이 올라갈때까지 팀원 4명모두가 협력하여서 결국 모두의 이름을 적힌 창을 봤을때는 정말 뿌듯하였다.
겉보기에는 단순해 보였지만, 막상 해보니 단순한 작업이 아니였다. 하지만 팀원들과 함께 코드 하나부터 열까지 다같이 봐주게 되어 예상한 시간 내에 끝낼 수 있었다.
2일동안의 수업으로 인해서 git을 알 수 있었고, uftrace를 알 수 있었다. 
평소 학교에서는 배울 수 없었던 점을 배울 수 있어서 뜻깊은 시간이 되었다.

### 2.uftrace 
* #### 2-(1) uftrace란..

 uftrace 도구는 C/C++로 작성된 프로그램의 실행을 추적 및 분석하는 프로그램이다.
Linux 커널(특히 기능 그래프 추적기)의 ftrace 프레임워크를 기반으로 사용하였고, 
사용자 스페이스 프로그램을 지원한다.
또한, 다양한 명령과 필터를 지원하여 프로그램 실행 및 성능을 분석하는 역할을 하고 있다.

* #### 2-(2) virtualbox + ubuntu server 세팅법

 Debian, RPM, Gentoo, Slackware 계열중에서 설치할 리눅스의 배포판을 선택한다. 
우분투의 공식 사이트는 http://www.ubuntu.com 이고, 우분투의 최신 버전은 Ubuntu 9.04버전이다. 공식 사이트에 들어가서 자신의 플랫폼과 동일한 파일을 다운로드 받고 이미지 파일을 다운로드 하거나 cd로 굽는다. 
Virtual Machine은 CPU, memory 등 하드웨어를 흉내 내는 소프트웨어이다. 이 가상 머신 위에 여러 가지 운영체제를 설치할 수 있다. 대표적 가상 머신으로는 VMWARE, VirtualBox, Virtual PC가 있다. VirtualBox는 www.virtualbox.org 에서 자신의 기본운영체제에 맞는 것을 선택해서 다운로드 받고 설치 파일을 실행하면 된다.

* #### 2-(3) uftrace 설치방법

 Uftrace는 Os체계는 Linux이고 , Arch는 x86_64, ARM(v6 이상), AArch64이다.
먼저, Oracle VM VirtualBox를 다운 받은 후 , 새로만들기를 들어가서 종류는 Linux, 버전은 Ubuntu(64-bit)로 선택한다. 메모리 크기는 4096MB을 선택한 후, 새 가상 하드 디스크를 만들고, 하드 디스크 파일 종류를 선택한 다음, 동적 할당 하드 디스크 파일을 선택한다. 파일은 20.00GB를 선택한 후, Oracle를 시작한다. 
여기서 uftrace가 설치되려면 sudo get-install build-essential git libelf-dev
Sudo apt-get update && sudo apt-get –y upgrade 
Sudo apt-get install pkg-congif 
Sudo make install을 치면 시작이 된다. 

* #### 2-(4) uftrace사용법

 먼저, Uftrace를 사용하려면 uftrace와 함께 해당 프로그램을 실행시킨다. 이 실행 시킨 결과를 데이터로 저장하고 저장된 데이터를 분석하면서 프로그램을 사용한다. 

### 3.uftrace osseu17 실습 설명

* #### nmap_examples

Step 1. Recompile Nmap with -pg or -finstrument-functions

(1단계. -pg 또는 -frument-function으로 Nmap을 다시 컴파일한다.)

Step 2. Nmap record & replay in 2 ~3 depth level

(2단계. 2 ~ 3 깊이에서 Nmap 기록 및 재생한다.)

Step 3. Statistics and summary

(3단계. 통계 및 요약한다.)

Step 4. Print Arguments

(4단계. 인수를 프린트한다.)

### 3. uftrace-osseu17 실습성명

```
printf() example
 $cd uftrace.data.printf_kern/ ----------------> recorded data on X86_6
$ uftrace replay
# DURATION TID FUNCTION
1.057 us [31071] | __monstartup();
0.940 us [31071] | __cxa_atexit();
           [31071] | main() {
           [31071] | printf() {
...
           [31071] | sys_write() {
           [31071] | __fdget_pos() {
0.470 us [31071] | __fget_light();
1.337 us [31071] | } /* __fdget_pos */
           [31071] | vfs_write() {
           [31071] | rw_verify_area() {
1.224 us [31071] | security_file_permission();
2.330 us [31071] | } /* rw_verify_area */
            [31071] | __vfs_write() {
13.830 us [31071] | tty_write();
```

```
$cd uftrace.data.printf_xen/ ----------------> recorded data on xen

$ uftrace replay
# DURATION TID FUNCTION
3.215 us [ 3148] | __monstartup();
2.751 us [ 3148] | __cxa_atexit();
           [ 3148] | main() {
            [ 3148] | printf() {
...
            [ 3148] | sys_write()  {
            [ 3148] | xen_evtchn_do_upcall() {
           [ 3148] | irq_enter() {
0.423 us [ 3148] | rcu_irq_enter();
2.085 us [ 3148] | } /* irq_enter */
...
            [ 3148] | tty_write() {
1.842 us [ 3148] | xen_evtchn_do_upcall();
1.050 us [ 3148] | xen_maybe_preempt_hcall();
25.477 us [ 3148] | } /* tty_write
```

* #### printf함수란 출력해주는 함수인데 옵션들을 활용하여 여러가지 기능을 실행할 수 있다. 옵션들은 아래와 같다.
 %c : 하나의 char 형 문자를 출력

%s :  char*형의 문자열을 출력

%p : 주소갑을 출력

%n : %n이 나오기 전까지 프린트한 문자의 개수 출력

%o : 값을 8진수로 출력

%x : 값을 16진수로 출력 

%d 값을 singed 형태의 10진수로 출력

%i : %d와 같음

%u : 값을 unsinged 형태로 출력
