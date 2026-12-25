# 권한 관련 실패 3종의 재현과 복구 기록 (산출물 2)

모두 `/srv/practice` 안에서 일반 계정 `learner`로 했습니다. root나 sudo로 하면 읽기와 진입은 거부되지 않아 실험이 되지 않습니다.

## 1. 읽기 거부

```text
learner$ cd /srv/practice
learner$ echo "이번 달 정산표" > report.txt
learner$ chmod 000 report.txt
learner$ cat report.txt
cat: report.txt: Permission denied
learner$ echo "종료 코드 $?"
종료 코드 1
```

원인 확인 → 복구

```text
learner$ ls -l report.txt
---------- 1 learner learner 21 Dec 25 07:30 report.txt
learner$ chmod u+r report.txt
learner$ cat report.txt
이번 달 정산표
learner$ ls -l report.txt
-r-------- 1 learner learner 21 Dec 25 07:30 report.txt
```

소유자 자리에 `r`이 없어서 거부됐습니다. **내가 만든 파일이라도 소유자 자리에 r이 없으면 읽지 못합니다.** 다만 소유자는 언제든 `chmod`로 되돌릴 수 있습니다.

## 2. 실행 거부

```text
learner$ printf '#!/bin/bash\nwhoami\n' > run.sh
learner$ cat run.sh
#!/bin/bash
whoami
learner$ chmod 755 run.sh
learner$ ./run.sh
learner
learner$ echo "종료 코드 $?"
종료 코드 0
learner$ chmod a-x run.sh
learner$ ./run.sh
-bash: ./run.sh: Permission denied
learner$ echo "종료 코드 $?"
종료 코드 126
```

원인 확인 → 복구

```text
learner$ ls -l run.sh
-rw-r--r-- 1 learner learner 19 Dec 25 07:30 run.sh
learner$ chmod u+x run.sh
learner$ ./run.sh
learner
learner$ echo "종료 코드 $?"
종료 코드 0
learner$ ls -l run.sh
-rwxr--r-- 1 learner learner 19 Dec 25 07:30 run.sh
```

읽기 권한은 남아 있는데(`-rw-r--r--`) `x`가 어디에도 없어서 거부됐습니다. 종료 코드 **126**은 "파일은 찾았지만 실행할 수 없다"는 뜻입니다. 파일을 아예 못 찾으면 127이므로, 이 숫자만으로도 오타와 권한 문제를 구분할 수 있습니다.

## 3. 디렉토리 진입 거부

```text
learner$ mkdir vault
learner$ echo "열려라" > vault/key.txt
learner$ chmod 644 vault
learner$ cd vault
-bash: cd: vault: Permission denied
learner$ echo "종료 코드 $?"
종료 코드 1
learner$ cat vault/key.txt
cat: vault/key.txt: Permission denied
```

원인 확인 → 복구

```text
learner$ ls -ld vault
drw-r--r-- 2 learner learner 4096 Dec 25 07:30 vault
learner$ chmod u+x vault
learner$ ls -ld vault
drwxr--r-- 2 learner learner 4096 Dec 25 07:30 vault
learner$ cat vault/key.txt
열려라
learner$ cd vault && pwd
/srv/practice/vault
learner$ cd /srv/practice
```

`r`과 `w`가 있어도 `x`가 없으면 들어갈 수 없고, 안에 있는 파일을 읽을 수도 없습니다. **안의 `key.txt`는 읽기 권한이 멀쩡했습니다.** 막은 것은 파일이 아니라 지나가는 길입니다.

## 4. 같은 `Permission denied`, 다른 원인 구분하기

세 번 모두 `Permission denied`가 나왔습니다. 문구만으로는 원인을 알 수 없어 아래 순서로 확인했습니다.

| 순서 | 확인할 것 | 명령어 | 알 수 있는 것 |
|---|---|---|---|
| 1 | 나는 누구이고 어느 그룹인가 | `id` | 소유자·그룹·기타 중 어느 자리로 판정될지 |
| 2 | 길이 막혔나 | `namei -l 경로` | 경로의 디렉토리마다 `x`가 있는지 한 번에 보임 |
| 3 | 파일이 막혔나 | `ls -l 파일` | 읽기면 `r`, 고치기면 `w`, 실행이면 `x` |
| 4 | 만들기·지우기가 막혔나 | `ls -ld 디렉토리` | 디렉토리의 `w`와 `x` |

읽기 거부(`report.txt`)와 진입 거부(`vault/key.txt`)를 같은 `cat`으로 다시 만들어 비교했습니다.

```text
learner$ id
uid=30033(learner) gid=30033(learner) groups=30033(learner)
learner$ chmod 000 report.txt
learner$ chmod 644 vault
learner$ cat report.txt
cat: report.txt: Permission denied
learner$ cat vault/key.txt
cat: vault/key.txt: Permission denied
learner$ namei -l /srv/practice/report.txt
f: /srv/practice/report.txt
drwxr-xr-x root    root    /
drwxr-xr-x root    root    srv
drwxr-xr-x learner learner practice
---------- learner learner report.txt
learner$ namei -l /srv/practice/vault/key.txt
f: /srv/practice/vault/key.txt
drwxr-xr-x root    root    /
drwxr-xr-x root    root    srv
drwxr-xr-x learner learner practice
drw-r--r-- learner learner vault
                            key.txt - Permission denied
```

- `report.txt`는 길이 모두 열려 있고 **마지막 줄의 파일**에 `r`이 없습니다.
- `vault/key.txt`는 **중간의 `vault`** 에 `x`가 없어서 그 아래 정보조차 읽지 못했습니다(`namei`도 그 줄에서 거부됨). 이때 `key.txt`의 권한을 고쳐 봐야 소용이 없습니다.

```text
learner$ chmod 644 report.txt
learner$ chmod 755 vault
learner$ cat report.txt vault/key.txt
이번 달 정산표
열려라
```

## 5. 판정은 처음 맞는 자리 하나에서 끝난다

소유자 자리에는 권한이 없고 기타 자리에는 있는 파일을 만들어 봤습니다.

```text
learner$ echo "누가 읽을 수 있을까" > odd.txt
learner$ chmod 004 odd.txt
learner$ ls -l odd.txt
-------r-- 1 learner learner 28 Dec 25 07:30 odd.txt
learner$ cat odd.txt
cat: odd.txt: Permission denied
learner$ sudo -u guestuser cat /srv/practice/odd.txt
누가 읽을 수 있을까
learner$ rm -f odd.txt
```

주인인 `learner`는 거부되고 남인 `guestuser`는 읽었습니다. 시스템은 "소유자인가 → 그룹인가 → 기타인가" 순서로 **처음 맞는 자리 하나만** 보고 끝냅니다. 소유자로 판정된 뒤에는 기타 자리에 `r`이 있어도 보지 않습니다.

## 6. sudo -u로 실행하면 메시지가 다르다

```text
learner$ chmod a-x run.sh
learner$ ./run.sh
-bash: ./run.sh: Permission denied
learner$ echo "종료 코드 $?"
종료 코드 126
learner$ sudo -u devuser /srv/practice/run.sh
sudo: /srv/practice/run.sh: command not found
learner$ echo "종료 코드 $?"
종료 코드 1
learner$ chmod 755 run.sh
```

같은 원인인데 `sudo`는 `command not found`와 종료 코드 1을 냅니다. 파일이 없다는 뜻이 아니라, `sudo`가 실행할 수 있는 파일을 찾지 못했다는 뜻입니다. 메시지를 그대로 믿지 말고 `ls -l`로 확인해야 합니다.
