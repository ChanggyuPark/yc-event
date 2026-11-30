# YC 통합 교육센터 — SIXSHOP 배포 파일

- 적용 URL: https://www.ycgroup.co.kr/event
- SIXSHOP Page ID: `page2768855`
- GitHub 저장소: https://github.com/ChanggyuPark/yc-event
- CSS / JS: Shadow DOM으로 격리되며 SIXSHOP Header / Footer는 수정하지 않습니다.

## SIXSHOP HEAD 삽입 코드

```html
<link rel="stylesheet" href="https://changgyupark.github.io/yc-event/yc-event.css?v=20261130-01">
<script defer src="https://changgyupark.github.io/yc-event/yc-event.js?v=20261130-02"></script>
```

## 최초 GitHub Pages 설정

GitHub 저장소의 **Settings → Pages → Build and deployment → Source**에서 **GitHub Actions**를 선택해 주세요. 현재 GitHub 연결의 Actions 토큰에는 Pages 사이트 생성 권한이 없어 최초 활성화는 저장소 설정 화면에서 한 번만 진행해야 합니다. 설정 후 다음 커밋부터 자동 배포됩니다.

## Google Calendar 일정 연동
- 일정 원본: YC 통합 일정 캘린더 (기존 ENCY 캘린더 ID 유지)
- 랜딩페이지는 Google Calendar API v3에서 최근 1년부터 향후 2년까지 일정을 읽습니다. 페이지를 열 때 최신 일정을 다시 불러옵니다.
- Google Calendar 일정 제목은 교육명으로 사용하고, 위치(Location)는 교육 장소로 표시합니다.
- 종일 일정의 종료일은 Google Calendar의 배타적 종료일에서 하루를 빼 실제 마지막 교육일로 표시합니다.
- 같은 교육명·솔루션·장소·신청 링크·설명으로 연속 등록된 날짜는 하나의 교육 회차로 합칩니다.
- 온라인 상시교육과 맞춤교육은 일정 리스트/캘린더에서 제외하고 별도 섹션의 기존 링크를 유지합니다.

### 일정 설명란 작성 형식
```text
솔루션: ENCY
산업: 부품가공
지역: 서울
유형: 정기교육
교육비: 유료
난이도: 초급
소개: 교육 과정에 대한 간단한 소개
신청: https://신청-폼-주소
상태: 마감
```
- 필수에 가까운 분류 항목은 `솔루션`, `산업`, `유형`입니다. 값이 없는 분류는 필터에 노출되지 않습니다.
- `지역`, `교육비`, `난이도`, `소개`, `신청`, `상태`는 필요에 따라 입력합니다. `상태`는 `마감` 또는 `취소`일 때만 수동으로 반영하고, 날짜가 지난 일정은 자동으로 종료 처리합니다.
- 신청 URL은 해당 회차에만 적용됩니다. Monday 폼뿐 아니라 설명란에 지정한 개별 신청 링크에도 UTM 5종을 전달하며, 기존 브랜드별 폼과 보드는 통합하지 않습니다.
- 캘린더 API 키는 브라우저에서 사용하는 키이므로 Google Cloud Console에서 HTTP referrer 제한과 Google Calendar API 제한을 유지해야 합니다. 허용 도메인은 `www.ycgroup.co.kr`, `ycgroup.co.kr`, `*.github.io`, `*.encycadcam.co.kr`입니다.

## 주의
- 일정이 표시되지 않으면 Google Calendar의 공개 범위, API 사용 설정, API 키의 HTTP referrer 제한을 확인해 주세요.
- 교육 일정은 Google Calendar에서 관리하며, 랜딩페이지에 별도 JSON 파일을 수동으로 업로드할 필요가 없습니다.
