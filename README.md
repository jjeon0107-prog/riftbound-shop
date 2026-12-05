# Riftbound Origins 온라인 카드샵 v1

- index.html: 공개 판매페이지
- admin.html: 관리자 로그인/재고/가격 수정
- config.js: Supabase URL / anon key / 기본 카카오 링크
- supabase.sql: DB 및 권한 설정
- import-helper.html: 기존 v22 CSV를 Supabase import CSV로 변환

## 설치
1. Supabase 무료 프로젝트 생성
2. SQL Editor에서 `supabase.sql` 실행
3. Authentication > Users에서 본인 관리자 이메일 계정 1개 생성
4. Project URL과 anon key를 `config.js`에 입력
5. 기존 v22에서 전체 또는 원하는 필터로 CSV 내보내기
6. `import-helper.html`로 변환 후 Supabase `cards` 테이블에 CSV import
7. `admin.html`에서 카카오 오픈채팅 URL 저장
8. 이 폴더를 GitHub Pages 또는 Cloudflare Pages에 올리면 공개 가능

## 구매자 화면
판매가능 수량/판매가만 표시 → 수량 선택 → 총액 자동 계산 → 구매목록 복사 → 카카오톡 문의

## 관리자 화면
판매수량, 판매가, 북미가, 바인더 보유 및 카카오 링크 관리

참고: 1인 운영 전제로 authenticated 사용자는 관리자입니다. Supabase Auth에는 본인 계정만 만들어 사용하세요.


## Spiritforged (SFD) 신규 세트 · 2026-12-06

- 오리진(OGN) 516개 + 프로모(PRM) 2개 데이터를 그대로 두고 스피릿포지드(SFD) 411개 관리 항목을 추가했습니다.
- 공식 카드 갤러리 원본 인쇄본 288개는 [sfd-catalog.json](sfd-catalog.json)에 보관했습니다. 공식 영문 카드명과 개별 이미지 주소, 레어도 등을 포함합니다.
- 221개 기본 번호, ALT 24개, 오버넘버 30개, 시그니처 12개, 골드 토큰 1개를 원본으로 합니다.
- 기본 번호 커먼 60종/언커먼 63종에는 NORMAL과 FOIL 판매 관리 레코드를 분리했습니다. 레어/에픽/쇼케이스는 기존 오리진 관리 로직에 맞춰 FOIL 단일 행으로 구성했습니다.
- 세트 구분은 카드 코드의 첫 접두어(OGN/SFD/PRM)로 하며, 관리/판매 양쪽 페이지에 세트 필터가 있습니다. 카드 페이징은 500개씩 로딩합니다.
- SFD는 초기 수량 및 가격 0, 판매 준비 상태로 시작합니다. 이름은 공식 영문명이며 일부 챔피언의 한국어 표기를 병기했습니다. 출시 후 공식 한국어 명칭으로 추후 교체하세요.
- 다른 카드 세트의 재고나 판매 이력은 변경하지 않습니다. 카드별 기존 바인더 1장 유보 로직은 리프트바운드 카드샵에 계속 적용됩니다.
