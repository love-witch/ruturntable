# 분양 투자수익률 계산기

분양상담사가 투자자에게 물건별 투자수익률과 대출가능액을 보여주는 계산기입니다.

- 수익률 분석: 아파트, 도시형생활주택, 오피스텔, 생활형숙박시설, 상가, 지식산업센터 / 신규 분양·미분양 할인
- 대출가능액: 연소득, 신용점수, 기존 대출, 스트레스 DSR(2026년 12월 기준), LTV
- 저장 목록: 제목, 닉네임, 저장일. 이 기기에만 저장되며 백업 내보내기·가져오기 지원

## 웹으로 쓰기
GitHub Pages 주소: https://love-witch.github.io/ruturntable/

휴대폰 브라우저에서 열고 "홈 화면에 추가"를 누르면 앱처럼 설치됩니다 (아이폰은 Safari 공유 버튼 → 홈 화면에 추가).

## 안드로이드 앱 (APK)
main에 올릴 때마다 Actions가 APK를 자동으로 빌드해 [Releases의 latest](../../releases/tag/latest)에 올립니다. 휴대폰에서 `bunyang-calc.apk`를 받아 설치하세요 (출처를 알 수 없는 앱 설치 허용 필요). 테스트용 서명이라 플레이스토어 출시에는 별도 서명 키가 필요합니다.

## 직접 빌드
```
npm install
npm run android:init   # 처음 한 번
npm run android:sync   # 웹 파일 수정 후
npm run android:open   # Android Studio에서 열기
```

계산 결과는 상담용 추정치이며, 실제 세금과 대출 한도는 세무사·금융회사 확인이 필요합니다.
