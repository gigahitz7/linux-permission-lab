# 계정과 권한 점검 체크리스트 (산출물 1)

Ubuntu 24.04 컨테이너에서 sudo를 쓸 수 있는 일반 계정 `learner`로 실행한 출력 원문입니다. 줄 앞의 `learner$`, `devuser$`가 그 명령을 실행한 계정입니다.

## 한 장으로 보는 점검표

| 항목 | 확인 명령어 | 결과 |
|---|---|---|
| 그룹 안 사용자 | `id devuser` | 추가 그룹에 `devteam` 있음 |
| 그룹 밖 사용자 | `id guestuser` | `devteam` 없음 |
| 계정 전환 | `whoami` | `devuser`로 바뀜 |
| 444 파일 삭제, 디렉토리 쓰기 가능 | `rm -f`, `ls` | **지워짐** |
| 444 파일 삭제, 디렉토리 쓰기 불가(555) | `rm -f`, `ls` | **거부**, 파일이 남음 |
| 공유 디렉토리 권한 | `ls -ld /srv/practice/shared` | `drwxrws---`, 그룹 `devteam` |
| 그룹 안 계정의 읽기·쓰기 | `cat`, `echo >`(devuser) | 됨 |
| 그룹 밖 계정의 읽기·쓰기 | `cat`, `touch`(guestuser) | 둘 다 `Permission denied` |
| 내 계정으로 띄운 프로세스 | `ps -eo user:20,pid,comm` | `learner` |
| sudo로 띄운 프로세스 | `ps -eo user:20,pid,comm` | `root` |
| 일반 계정으로 root 프로세스 종료 | `kill` | `Operation not permitted` |
| 권한 거부 3종 재현과 복구 | [failure-recovery.md](failure-recovery.md) | 3종 모두 복구 |

아래는 항목별 출력 원문입니다.

## 1. 실습 디렉토리, 계정, 그룹

```text
learner$ whoami
learner
learner$ sudo mkdir /srv/practice
learner$ sudo chown learner:learner /srv/practice
learner$ ls -ld /srv/practice
drwxr-xr-x 2 learner learner 4096 Dec 25 07:36 /srv/practice
learner$ sudo groupadd devteam
learner$ sudo useradd -m -s /bin/bash -G devteam devuser
learner$ sudo useradd -m -s /bin/bash guestuser
learner$ id devuser
uid=30034(devuser) gid=30035(devuser) groups=30035(devuser),30034(devteam)
learner$ id guestuser
uid=30035(guestuser) gid=30036(guestuser) groups=30036(guestuser)
```

`devuser`의 `groups=`에만 `devteam`이 있습니다. 전환에 쓸 암호는 따로 정했고 문서에는 남기지 않습니다.

```text
learner$ su - devuser
Password: 
devuser$ whoami
devuser
devuser$ exit
logout
learner$ whoami
learner
```

## 2. 읽기 전용 파일을 두 번 지워 보기

첫 번째: 디렉토리에 쓰기 권한이 있을 때

```text
learner$ cd /srv/practice
learner$ echo "지우지 마세요" > notice.txt
learner$ chmod 444 notice.txt
learner$ ls -ld . notice.txt
drwxr-xr-x 2 learner learner 4096 Dec 25 07:36 .
-r--r--r-- 1 learner learner   20 Dec 25 07:36 notice.txt
learner$ rm -f notice.txt
learner$ echo "종료 코드 $?"
종료 코드 0
learner$ ls -l notice.txt
ls: cannot access 'notice.txt': No such file or directory
```

두 번째: 같은 파일을 다시 만들고, 디렉토리의 쓰기 권한을 뺀 뒤

```text
learner$ echo "지우지 마세요" > notice.txt
learner$ chmod 444 notice.txt
learner$ chmod 555 /srv/practice
learner$ ls -ld . notice.txt
dr-xr-xr-x 2 learner learner 4096 Dec 25 07:36 .
-r--r--r-- 1 learner learner   20 Dec 25 07:36 notice.txt
learner$ rm -f notice.txt
rm: cannot remove 'notice.txt': Permission denied
learner$ echo "종료 코드 $?"
종료 코드 1
learner$ ls -l notice.txt
-r--r--r-- 1 learner learner 20 Dec 25 07:36 notice.txt
```

쓰기 권한을 되돌리고 정리했습니다.

```text
learner$ chmod 755 /srv/practice
learner$ ls -ld /srv/practice
drwxr-xr-x 2 learner learner 4096 Dec 25 07:36 /srv/practice
learner$ rm -f notice.txt
```

| 시도 | 결과 |
|---|---|
| 실습 디렉토리에 읽기 전용 파일을 만들고 삭제해 본다 | 종료 코드 0. 파일이 사라져 `No such file or directory` |
| 같은 파일을 다시 만들고, 디렉토리의 쓰기 권한을 제거한 뒤 삭제해 본다 | `Permission denied`, 종료 코드 1. 파일이 그대로 남음 |

**결과가 달랐던 이유.** 파일은 두 번 모두 444였습니다. 달라진 것은 디렉토리뿐입니다(755 → 555). 파일 이름은 파일 안이 아니라 **디렉토리 안의 목록**에 적혀 있습니다. 삭제는 파일의 내용을 고치는 일이 아니라 그 목록에서 이름 한 줄을 지우는 일입니다. 그래서 삭제할 수 있는지는 파일의 권한이 아니라 **디렉토리의 쓰기(w) 권한**이 정합니다. (목록을 고치려면 디렉토리에 들어갈 수 있어야 하므로 x도 함께 필요합니다.)

444는 "내용을 고치지 못하게" 할 뿐 "지우지 못하게" 하지 않습니다. 남이 내 문서를 지우지 못하게 하려면 그 문서가 든 디렉토리의 쓰기 권한을 막아야 합니다.

`rm -f`를 쓴 이유는, 그냥 `rm`은 읽기 전용 파일 앞에서 정말 지울지 물어보기 때문입니다. 이 물음은 `rm`의 친절일 뿐 권한 검사가 아닙니다.

## 3. 파일과 디렉토리의 rwx 대응표

| 대상 | r로 할 수 있던 것 | w로 할 수 있던 것 | x로 할 수 있던 것 | 숫자 표기 |
|---|---|---|---|---|
| 파일 | 내용 읽기 (`cat`) | 내용 고치기 (`echo >`) | 프로그램으로 실행 (`./run.sh`) | `444` = r--r--r-- : 모두 읽기만 |
| 디렉토리 | 안의 이름 목록 보기 (`ls`) | 안에서 이름 만들기·지우기 (`touch`, `rm`) | 안으로 들어가기, 안의 파일에 닿기 (`cd`) | `555` = r-xr-xr-x : 목록을 보고 들어가지만 만들거나 지우지 못함 |

숫자는 r=4, w=2, x=1을 더한 값이고 소유자, 그룹, 기타 순서로 세 자리입니다. 755는 7(4+2+1), 5(4+1), 5(4+1)입니다.

## 4. 공유 디렉토리: 그룹 안과 밖

```text
learner$ sudo mkdir /srv/practice/shared
learner$ sudo chgrp devteam /srv/practice/shared
learner$ sudo chmod 2770 /srv/practice/shared
learner$ ls -ld /srv/practice/shared
drwxrws--- 2 root devteam 4096 Dec 25 07:36 /srv/practice/shared
```

그룹 안 계정 `devuser`

```text
learner$ su - devuser
Password: 
devuser$ echo "팀 회의는 10시" > /srv/practice/shared/memo.txt
devuser$ cat /srv/practice/shared/memo.txt
팀 회의는 10시
devuser$ ls -l /srv/practice/shared
total 4
-rw-rw-r-- 1 devuser devteam 20 Dec 25 07:36 memo.txt
devuser$ exit
logout
```

그룹 밖 계정 `guestuser`

```text
learner$ su - guestuser
Password: 
guestuser$ cat /srv/practice/shared/memo.txt
cat: /srv/practice/shared/memo.txt: Permission denied
guestuser$ touch /srv/practice/shared/memo2.txt
touch: cannot touch '/srv/practice/shared/memo2.txt': Permission denied
guestuser$ ls /srv/practice/shared
ls: cannot open directory '/srv/practice/shared': Permission denied
guestuser$ exit
logout
```

정말 만들어지지 않았는지 그룹 안 계정으로 다시 확인했습니다.

```text
learner$ su - devuser
Password: 
devuser$ ls -l /srv/practice/shared
total 4
-rw-rw-r-- 1 devuser devteam 20 Dec 25 07:36 memo.txt
devuser$ exit
logout
```

- **어느 자리가 거부했나:** `drwxrws---`에서 `guestuser`는 소유자(`root`)도 아니고 그룹(`devteam`) 구성원도 아니어서 마지막 세 자리 **기타(`---`)** 로 판정됩니다. 여기에 r, w, x가 하나도 없습니다.
- **소유자를 `root`로 둔 이유:** 소유자를 `learner`로 하면 그룹 밖인 `learner`도 소유자 자리로 들어올 수 있습니다. 그룹 구성원만 쓰게 하려고 바꾸지 않았습니다.
- **2770의 2(setgid):** 이 디렉토리 안에 만든 파일의 그룹이 저절로 `devteam`이 됩니다. 위에서 `memo.txt`의 그룹이 `devuser`가 아니라 `devteam`인 이유입니다. 이 설정이 없으면 새 파일이 만든 사람의 개인 그룹에 속해 팀원이 함께 쓰기 어렵습니다.

### 팀원이 늘어나면

새 팀원 `newbie`가 들어오고 나가는 상황을 해 봤습니다. 디렉토리의 권한은 한 번도 건드리지 않았습니다.

```text
learner$ sudo useradd -m -s /bin/bash newbie
learner$ sudo -u newbie ls /srv/practice/shared
ls: cannot open directory '/srv/practice/shared': Permission denied
learner$ sudo usermod -aG devteam newbie
learner$ sudo -u newbie ls /srv/practice/shared
memo.txt
learner$ sudo gpasswd -d newbie devteam
Removing user newbie from group devteam
learner$ sudo -u newbie ls /srv/practice/shared
ls: cannot open directory '/srv/practice/shared': Permission denied
learner$ getent group devteam
devteam:x:30034:devuser
learner$ sudo userdel -r newbie 2>/dev/null
```

권한을 **사람이 아니라 역할(그룹)** 에 주었기 때문에, 사람이 바뀌어도 그룹의 구성원 명단만 고치면 됩니다.

| 팀원 20명, 공유 디렉토리 5개일 때 | 사람마다 권한을 주면 | 그룹에 주면 (지금) |
|---|---|---|
| 새 팀원이 들어옴 | 디렉토리 5곳을 각각 설정 | `usermod -aG` 한 번 |
| 팀원이 나감 | 5곳에서 각각 빼야 함. 한 곳만 빠뜨려도 계속 들어올 수 있음 | `gpasswd -d` 한 번이면 5곳 모두 막힘 |
| 누가 볼 수 있는지 확인 | 디렉토리마다 살펴봄 | `getent group devteam` 한 줄 |
| 새 디렉토리를 만듦 | 20명을 모두 등록 | 그룹을 `devteam`으로 정하면 끝 |

- 소유자 자리는 하나뿐이라 여러 사람에게 줄 수 없고, 기타 자리에 열면 서버의 모든 계정에 열립니다. 여러 명에게만 열려면 그룹이 맞습니다.
- 읽기만 할 사람과 고칠 사람이 나뉘면 그룹도 둘로 나눕니다. 디렉토리 하나에 그룹은 하나만 붙으므로, 이때는 접근 제어 목록(`setfacl`)이 필요합니다.
- 이미 로그인해 있던 사람은 다시 로그인해야 바뀐 소속이 적용됩니다. 소속은 로그인할 때 정해집니다.
- `usermod`에서 `-a`를 빠뜨리면 원래 속해 있던 다른 그룹에서 빠지므로 조심해야 합니다.

## 5. 프로세스의 실행 계정

```text
learner$ sleep 300 &
[1] 21660
learner$ sudo -b sleep 301
learner$ ps -eo user:20,pid,args | grep "[s]leep 30"
learner              21660 sleep 300
root                 21662 sudo -b sleep 301
root                 21663 sudo -b sleep 301
root                 21664 sleep 301
learner$ kill $(pgrep -x -u root sleep)
-bash: kill: (21664) - Operation not permitted
learner$ echo "종료 코드 $?"
종료 코드 1
learner$ sudo pkill -x -u root sleep
learner$ kill %1
learner$ sleep 1; ps -eo user:20,pid,args | grep "[s]leep 30"
[1]+  Terminated              sleep 300
```

같은 `sleep`인데 하나는 `learner`, 하나는 `root`의 권한으로 돕니다(`sudo` 두 줄은 sleep을 띄운 sudo 자신입니다). 프로세스는 실행한 계정의 권한을 그대로 물려받으므로, 그 프로세스가 무엇을 읽고 지울 수 있는지는 실행 계정을 봐야 압니다. 일반 계정은 다른 계정의 프로세스를 끝낼 수 없어 `Operation not permitted`가 나왔고, sudo로는 끝낼 수 있었습니다.

**sudo를 쓰는 범위:** 여기서 sudo가 필요했던 일은 계정·그룹 만들기, `/srv` 아래 첫 디렉토리 만들기, 소유자 바꾸기, root 프로세스 다루기뿐입니다. 프로그램을 습관처럼 sudo로 실행하면 그 프로그램의 실수나 결함이 서버 전체에 미칩니다. 게다가 root는 권한 검사를 대부분 건너뛰므로 권한 설정이 잘못되어도 드러나지 않습니다.

## 6. 한 걸음 더: 공유 디렉토리에서 남의 파일 지키기

2번에서 "디렉토리에 쓸 수 있으면 지울 수 있다"를 확인했습니다. 그렇다면 `shared`에서는 **팀원이 다른 사람의 파일도 지울 수 있습니다.** `root`가 만든 읽기 전용 파일로 확인했습니다.

```text
learner$ sudo sh -c 'echo "중요한 공지" > /srv/practice/shared/notice.txt; chmod 444 /srv/practice/shared/notice.txt'
learner$ sudo ls -l /srv/practice/shared/notice.txt
-r--r--r-- 1 root devteam 17 Dec 25 07:36 /srv/practice/shared/notice.txt
learner$ su - devuser
Password: 
devuser$ rm -f /srv/practice/shared/notice.txt
devuser$ echo "종료 코드 $?"
종료 코드 0
devuser$ ls /srv/practice/shared
memo.txt
devuser$ exit
logout
```

읽기 전용이고 주인도 다른 파일이 지워졌습니다. 스티키 비트(`+t`)를 켜고 다시 했습니다.

```text
learner$ sudo chmod +t /srv/practice/shared
learner$ sudo ls -ld /srv/practice/shared
drwxrws--T 2 root devteam 4096 Dec 25 07:36 /srv/practice/shared
learner$ sudo sh -c 'echo "중요한 공지" > /srv/practice/shared/notice.txt; chmod 444 /srv/practice/shared/notice.txt'
learner$ su - devuser
Password: 
devuser$ rm -f /srv/practice/shared/notice.txt
rm: cannot remove '/srv/practice/shared/notice.txt': Operation not permitted
devuser$ echo "종료 코드 $?"
종료 코드 1
devuser$ rm /srv/practice/shared/memo.txt && echo "내 파일은 지워짐"
내 파일은 지워짐
devuser$ exit
logout
learner$ sudo rm /srv/practice/shared/notice.txt
learner$ sudo chmod -t /srv/practice/shared
```

스티키 비트가 있으면 디렉토리에 쓸 수 있어도 **파일의 주인, 디렉토리의 주인, root만** 지울 수 있습니다. 거부 문구도 `Permission denied`가 아니라 `Operation not permitted`로 다릅니다. 누구나 쓰는 `/tmp`가 `drwxrwxrwt`인 이유가 이것입니다.

| 원하는 것 | 설정 |
|---|---|
| 아무도 못 지우게 | 디렉토리의 `w`를 뺌 (2번) |
| 팀원만 쓰되 서로의 파일은 못 지우게 | `3770` (setgid 2 + 스티키 1) |
| 팀원끼리 자유롭게 고치고 지우게 | `2770` (지금 설정) |

## 7. 자주 하는 실수: chmod 777

거부가 나올 때 `777`로 바꾸면 대부분 해결됩니다. 하지만 원인을 찾은 것이 아니라 문을 모두 연 것입니다. 서버의 모든 계정과, 침입자가 빼앗은 어떤 계정이든 읽고 고치고 지울 수 있습니다. 이번 실습에서는 필요한 자리에 필요한 권한만 더했습니다.

| 막힌 일 | 777 대신 |
|---|---|
| 내가 내 파일을 못 읽음 | `chmod u+r` |
| 팀원이 못 씀 | 그룹을 `devteam`으로 바꾸고 `chmod g+w` |
| 프로그램이 못 읽음 | 그 프로그램의 실행 계정을 확인(5번)하고 그 계정이 속한 그룹에만 `r` |

이것이 최소 권한 원칙입니다. 자기 일에 필요한 만큼만 주면, 실수나 사고가 나도 그 계정이 할 수 있는 일까지만 망가집니다.

## 8. AI의 도움을 받은 부분

명령어 구성, 실행, 이 문서의 초안을 AI(Claude)와 함께 작성했고, 출력은 모두 실제로 실행해 얻은 원문입니다.
