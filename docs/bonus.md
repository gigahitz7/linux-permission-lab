# 보너스: 계정별 접근 범위

계정 세 개로 `/srv/practice`와 `/srv/practice/shared`에 목록 읽기, 파일 만들기, 진입을 각각 해 봤습니다.

```text
learner$ ls -ld /srv/practice /srv/practice/shared
drwxr-xr-x 4 learner learner 4096 Dec 25 06:33 /srv/practice
drwxrws--- 2 root    devteam 4096 Dec 25 06:33 /srv/practice/shared
learner$ id learner; id devuser; id guestuser
uid=30033(learner) gid=30033(learner) groups=30033(learner)
uid=30034(devuser) gid=30035(devuser) groups=30035(devuser),30034(devteam)
uid=30035(guestuser) gid=30036(guestuser) groups=30036(guestuser)
```

자기 계정 `learner`

```text
learner$ ls /srv/practice
report.txt  run.sh  shared  vault
learner$ touch /srv/practice/a.txt && echo 됨
됨
learner$ cd /srv/practice && pwd
/srv/practice
learner$ ls /srv/practice/shared
ls: cannot open directory '/srv/practice/shared': Permission denied
learner$ touch /srv/practice/shared/a.txt && echo 됨
touch: cannot touch '/srv/practice/shared/a.txt': Permission denied
learner$ cd /srv/practice/shared && pwd
-bash: cd: /srv/practice/shared: Permission denied
learner$ cd ~
```

`devuser`

```text
learner$ su - devuser
Password: 
devuser$ ls /srv/practice
a.txt  report.txt  run.sh  shared  vault
devuser$ touch /srv/practice/b.txt && echo 됨
touch: cannot touch '/srv/practice/b.txt': Permission denied
devuser$ cd /srv/practice && pwd
/srv/practice
devuser$ ls /srv/practice/shared
memo.txt
devuser$ touch /srv/practice/shared/b.txt && echo 됨
됨
devuser$ cd /srv/practice/shared && pwd
/srv/practice/shared
devuser$ exit
logout
```

`guestuser`

```text
learner$ su - guestuser
Password: 
guestuser$ ls /srv/practice
a.txt  report.txt  run.sh  shared  vault
guestuser$ touch /srv/practice/c.txt && echo 됨
touch: cannot touch '/srv/practice/c.txt': Permission denied
guestuser$ cd /srv/practice && pwd
/srv/practice
guestuser$ ls /srv/practice/shared
ls: cannot open directory '/srv/practice/shared': Permission denied
guestuser$ touch /srv/practice/shared/c.txt && echo 됨
touch: cannot touch '/srv/practice/shared/c.txt': Permission denied
guestuser$ cd /srv/practice/shared && pwd
-bash: cd: /srv/practice/shared: Permission denied
guestuser$ exit
logout
```

| 계정 | 디렉토리 | 목록 읽기 | 파일 만들기 | 진입 |
|---|---|---|---|---|
| 자기 계정(`learner`) | `/srv/practice` | 됨 | 됨 | 됨 |
| 자기 계정(`learner`) | `/srv/practice/shared` | `ls: cannot open directory '/srv/practice/shared': Permission denied` | `touch: cannot touch '/srv/practice/shared/a.txt': Permission denied` | `-bash: cd: /srv/practice/shared: Permission denied` |
| `devuser` | `/srv/practice` | 됨 | `touch: cannot touch '/srv/practice/b.txt': Permission denied` | 됨 |
| `devuser` | `/srv/practice/shared` | 됨 | 됨 | 됨 |
| `guestuser` | `/srv/practice` | 됨 | `touch: cannot touch '/srv/practice/c.txt': Permission denied` | 됨 |
| `guestuser` | `/srv/practice/shared` | `ls: cannot open directory '/srv/practice/shared': Permission denied` | `touch: cannot touch '/srv/practice/shared/c.txt': Permission denied` | `-bash: cd: /srv/practice/shared: Permission denied` |

- `learner`는 `/srv/practice`의 **소유자**라 모두 되지만, `shared`에서는 소유자도 그룹도 아니어서 막힙니다. 바깥 디렉토리의 주인이라고 안쪽까지 들어갈 수 있는 것은 아닙니다.
- `devuser`는 `/srv/practice`에서는 기타(`r-x`)라 만들지 못하고, `shared`에서는 그룹(`rws`)이라 만들 수 있습니다. 같은 사람이라도 디렉토리마다 판정되는 자리가 다릅니다.
- `guestuser`는 두 곳 모두 기타입니다. `/srv/practice`의 `x` 덕분에 `shared` 앞까지는 가지만 안으로 들어가지 못합니다.
