# MyRadio

개인 청취용 팟캐스트 RSS 피드 모음입니다.

## 채널

| 채널 | RSS 피드 | 홈 |
| --- | --- | --- |
| 📻 아침 뉴스 라디오 (평일 06:00) | https://ysgr93.github.io/MyRadio/news/feed.xml | https://ysgr93.github.io/MyRadio/news/ |
| 🎷 재즈 라디오 (평일 15:00) | https://ysgr93.github.io/MyRadio/jazz/feed.xml | https://ysgr93.github.io/MyRadio/jazz/ |

- 포털: https://ysgr93.github.io/MyRadio/
- 두 채널 모두 팟캐스트 검색 노출 차단(`<itunes:block>Yes</itunes:block>`)이 설정되어 있습니다.
- 아이폰 팟캐스트 앱에서 `보관함 → … → URL로 프로그램 추가`에 위 피드 주소를 붙여넣으면 구독할 수 있습니다.
- **기존 `https://ysgr93.github.io/MyRadio/feed.xml`로 아침 뉴스 라디오를 등록하셨다면 `https://ysgr93.github.io/MyRadio/news/feed.xml`로 다시 등록해 주세요.**

## 폴더 구조

```
.
├── index.html          # 포털 (news/ · jazz/ 이동)
├── README.md
├── robots.txt
├── .nojekyll
├── news/               # 아침 뉴스 라디오
│   ├── index.html
│   ├── feed.xml
│   ├── cover.png
│   └── episodes/YYYY-MM-DD.mp3
└── jazz/               # 재즈 라디오
    ├── index.html
    ├── feed.xml
    ├── cover.png
    └── episodes/YYYY-MM-DD-epNN.mp3
```

빌드 스크립트는 `../work_morning_news_radio_build/`에 있습니다 (`gen_feed.py` → `news/`, `gen_jazz_feed.py` → `jazz/`).
