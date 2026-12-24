# 반도체 모닝 브리핑

출근길 6~7분으로 듣는 반도체 최신 동향, 8대공정, 현업 엔지니어링과 실전 면접 인사이트.

매일 아침 새 에피소드가 올라오는 한국어 팟캐스트입니다.

- 소개 페이지: https://oh183.github.io/semi-morning-brief/
- RSS 피드: https://oh183.github.io/semi-morning-brief/feed.xml

## Apple 팟캐스트에서 듣기

1. iPhone의 **Apple 팟캐스트** 앱을 엽니다.
2. 오른쪽 위 **…** 또는 **프로그램 보관함 → 추가**에서 **URL로 프로그램 팔로우**를 선택합니다.
3. 아래 주소를 붙여넣고 **팔로우**를 누릅니다.

   ```
   https://oh183.github.io/semi-morning-brief/feed.xml
   ```

4. 새 에피소드는 자동으로 받아집니다. 잠금화면 컨트롤, 배속 재생, 이어듣기, 오프라인 저장을 그대로 쓸 수 있습니다.

Pocket Casts, Overcast, Castro 같은 다른 팟캐스트 앱에서도 "URL로 추가"에 같은 주소를 넣으면 구독됩니다.

## 구성

| 경로 | 설명 |
| --- | --- |
| `feed.xml` | 팟캐스트 RSS 2.0 피드 (iTunes 네임스페이스 포함) |
| `episodes/` | 에피소드 MP3 파일 |
| `index.html` | 모바일 친화적 소개 페이지 |
| `.nojekyll` | GitHub Pages에서 Jekyll 처리 없이 정적 파일 그대로 서빙 |

## 피드 규격

- RSS 2.0 + `itunes` / `atom` / `content` 네임스페이스
- `itunes:type` episodic, `itunes:explicit` false
- 에피소드 항목은 고유 `guid`, `enclosure`(url / length / type=`audio/mpeg`), `pubDate`, `itunes:duration`을 포함합니다.
