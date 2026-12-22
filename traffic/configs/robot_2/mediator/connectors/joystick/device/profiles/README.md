# 조이스틱 키 매핑 프로파일

이 폴더의 `*.yaml` 하나가 컨트롤러 한 종류입니다. 드라이버가 시작할 때 모두 읽습니다 (파일 이름 순).
`_` 로 시작하는 파일(`_template.yaml`)과 다른 확장자는 읽지 않습니다.

| 작업 | 방법 |
|---|---|
| 새 컨트롤러 | `t_joystick_new_probe` 실행 → 출력된 뼈대를 `<이름>.yaml` 로 저장 → `?` 채우기 |
| 수정 | 파일 수정 후 드라이버 재시작 |
| 삭제 | 파일 삭제 (단, `joystick.yaml` 의 `profile` / `fallback_profile` 이 가리키면 시작 시 오류) |

## 등록된 프로파일

| 파일 | 컨트롤러 | 구분 기준 (USB ID / 이름) | 확인 |
|---|---|---|---|
| `xbox_wireless.yaml` | Xbox 무선 (블루투스) | 이름 `Xbox Wireless Controller` | 실제 장치 미확인 |
| `xbox_wire.yaml` | Xbox 360 / One 유선 (xpad) | `045e:028e`, 이름 `X-Box 360` 등 | 실제 장치 미확인 |
| `sn30pro.yaml` | 8BitDo SN30 Pro (D-input) | 이름 `SN30 Pro` | 실제 장치 미확인 |
| `ultimate2_bt.yaml` | 8BitDo Ultimate 2, 블루투스 | `2dc8:6012`, 이름 `8BitDo Ultimate 2 Wireless` | 버튼 0~11·축 확인 |
| `ultimate2_24g.yaml` | 8BitDo Ultimate 2, 2.4GHz 수신기 | `2dc8:310b`, 이름 `8BitDo Ultimate 2 Wireless Controller` | 이름·ID 확인, 키맵은 xbox_wire 와 같음 |

같은 컨트롤러라도 연결 방식에 따라 리눅스 드라이버가 달라지면 번호표도 달라집니다 (Ultimate 2 의 2.4GHz 는 xpad).
이럴 때는 **연결 방식마다 프로파일을 하나씩** 두고 USB ID 로 구분합니다. ID 일치가 이름 일치보다 먼저입니다.

## 새 컨트롤러 추가

1. 꽂고 `./t_joystick_new_probe` 실행 → 장치 이름, USB ID(`id=vvvv:pppp`), 축/버튼 수, 프로파일 뼈대가 나옴
2. 뼈대를 `<이름>.yaml` 로 저장하고 `match.ids` 에 USB ID 를 넣음
3. 버튼·스틱을 하나씩 움직이며 나오는 원시 번호로 `?` 를 채움
4. probe 를 다시 실행해 `profile=<이름>` 으로 잡히는지, 이벤트마다 이름이 맞게 나오는지 확인
5. 연결 방식이 여러 개면 (블루투스 / 수신기 / 유선) 방식마다 1~4 반복

코드 수정·재빌드는 필요 없습니다. 논리 이름 목록(아래)에 없는 버튼이 필요할 때만 `Types.h` 를 고쳐야 합니다.

## 형식

```yaml
profile:
  name: xbox_wire                 # 고유 이름 (없으면 파일 이름). 겹치면 시작 시 오류
  description: "..."              # 선택
  match:                          # profile: auto 일 때 장치 고르기 (선택)
    names: ["X-Box 360"]          #   장치 이름 부분 일치, 대소문자 무시
    ids: ["045e:028e"]            #   USB vendor:product, 이름보다 우선
  deadzone: 0.05                  # 축 기본 데드존 0..1 (선택, 기본 0.05)
  axes:                           # 원시 축 번호: 규칙
    0: left_x                     #   짧은 형식: 논리 축 이름
    1: { to: left_y, invert: true }
    2: { to: left_trigger, range: trigger, positive: lt }
    6: { to: dpad_x, negative: dpad_left, positive: dpad_right, threshold: 0.5 }
  buttons:                        # 원시 버튼 번호: 논리 버튼 이름
    0: a
    2: none                       #   일부러 쓰지 않음 (none / ignore / 빈 값)
```

### 축 규칙

| 키 | 기본 | 뜻 |
|---|---|---|
| `to` | (필수) | 논리 축 |
| `range` | `centered` | `centered`: -32767..32767 → -1..1 / `trigger`: -32767(놓음)..32767 → 0..1 |
| `invert` | `false` | 부호 반전. 스틱·방향키 y 는 원시값이 아래쪽 + 라서 보통 `true` (논리값은 위쪽 +) |
| `deadzone` | 프로파일 `deadzone` | 이 안쪽은 0, 바깥은 0..1 로 다시 늘림 |
| `negative` / `positive` | 없음 | 값이 `-threshold` 이하 / `+threshold` 이상이면 눌린 것으로 볼 논리 버튼 |
| `threshold` | `0.5` | 위 문턱 |

### 논리 이름

- 축: `left_x left_y right_x right_y left_trigger right_trigger dpad_x dpad_y`
- 버튼: `a b x y lb rb lt rt select start home left_stick right_stick dpad_up dpad_down dpad_left dpad_right l4 r4 pl pr`

버튼은 **위치 기준(Xbox 배치)** 입니다: `a` = 아래, `b` = 오른쪽, `x` = 왼쪽, `y` = 위.
닌텐도 배치 컨트롤러(8BitDo D-input)는 글자가 아니라 위치로 옮깁니다 (sn30pro.yaml 참고).
방향키는 축이든 버튼이든 `dpad_up` 등의 버튼으로 읽히게 만들어 두면 사용하는 쪽이 장치를 신경 쓰지 않아도 됩니다.

## 확인

```bash
./t_joystick_new_probe            # 이벤트마다 "axis 1 = -32767 -> left_y = +1.000" 처럼 변환 결과 표시
./t_joystick_new_sim              # 이 폴더의 모든 파일을 읽어 형식 검사 포함
```
