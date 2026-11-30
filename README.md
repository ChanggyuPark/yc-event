# YC 통합 교육센터 — SIXSHOP 배포 파일

- 적용 URL: https://www.ycgroup.co.kr/event
- SIXSHOP Page ID: `page2768855`
- GitHub 저장소: https://github.com/ChanggyuPark/yc-event
- CSS / JS: Shadow DOM으로 격리되며 SIXSHOP Header / Footer는 수정하지 않습니다.

## SIXSHOP HEAD 삽입 코드

```html
<link rel="stylesheet" href="https://changgyupark.github.io/yc-event/yc-event.css?v=20261130-01">
<script defer src="https://changgyupark.github.io/yc-event/yc-event.js?v=20261130-01"></script>
```

## 주의
- 현재 원본 HTML의 `sessions` 배열과 `yc-education-data` 값은 비어 있습니다. 따라서 랜딩페이지 레이아웃과 교육 프로그램 안내는 표시되지만, 실제 일정 리스트와 캘린더는 일정 데이터가 연결되기 전까지 비어 있습니다.
- 기존 통합 캘린더는 별도 데이터 연동 단계에서 연결합니다. 교육 일정은 임의로 생성하지 않습니다.
- UTM 5종은 sessionStorage에 저장하고 Monday 폼 도메인(`forms.monday.com`, `wkf.ms`) 링크에만 전달합니다. 일반 교육 안내 링크는 변경하지 않습니다.
