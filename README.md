# 실구매가 — 홈쇼핑 실구매가 계산기

방송가에서 시작해 **실제 카드 청구금액**과 **적립까지 반영한 체감 실구매가**를 3초에 계산하는 정적 웹 도구입니다.
서버·DB·쿠키·저장이 없고, 모든 계산은 브라우저 안에서 끝납니다.

- 라이브: https://hjj33776-lgtm.github.io/homeshop-calc/ (도메인 연결 후 `https://homeshop.pickteller.com/`)
- 만든 곳: Pickteller (https://pickteller.com)

## 기능

| 단계 | 입력 | 출력 |
| --- | --- | --- |
| 1 | 방송가(정가), 앱·방송 할인(%/원), 즉시할인, 쿠폰, 배송비 | 결제금액 |
| 2 | 카드 청구할인 %, 상한, 최소 결제금액 | 카드 청구금액 |
| 3 | 적립금 + 실가치(100/80/60/0%) | 체감 실구매가 |
| 4 | 무이자 할부 개월 | 월 납부액, 카드 혜택 제외 반영 |
| 5 | 인터넷 최저가(쿠팡·네이버) | 홈쇼핑이 더 싼지/비싼지 판정 + 검색 링크 |

- 할인 합계가 방송가를 넘으면 0원으로 클램프하고 경고합니다.
- 카드 청구할인은 원 단위 버림, 상한·최소 결제금액 조건을 반영합니다.
- 무이자 할부는 카드사 약관상 청구할인·적립이 제외되는 경우가 많아 기본값을 ‘제외’로 두고, 사용자가 끌 수 있습니다.
- 결과 복사 / 인쇄(PDF) / 320·390px 모바일 대응 / 키보드 접근성.

## 파일

```
index.html          화면 (인라인 SVG 브랜드 마크·파비콘 포함)
assets/app.css      디자인 시스템 (외부 폰트·이미지 요청 없음)
assets/app.js       순수 계산 함수 + DOM 바인딩 (window.__calc 노출)
robots.txt, sitemap.xml
```

## 검증

```bash
python3 work/venture/homeshop_check.py
```

- 계산 단위 테스트 16종(할인 순서·상한·최소 결제금액·무이자 제외·적립 실가치·0원 클램프·비교 판정)
- 화면: 콘솔/페이지 오류 0, 외부 요청 0, 320/390/768/1024/1440px 가로 넘침 0
- 스크린샷: `work/venture/screenshots/homeshop_desktop_2026-12-15.png`, `homeshop_mobile_2026-12-15.png`

## 계산 기준

- 카드 청구할인·무이자 할부·적립금 조건은 카드사·판매처 약관이 기준입니다. 이 도구는 사용자가 입력한 조건을 산술적으로 합산할 뿐, 특정 상품의 구매를 권유하지 않습니다.
- 쿠팡·네이버 링크는 일반 검색 링크이며 **제휴(파트너스) 링크가 아닙니다.** 이 페이지는 수수료를 받지 않습니다.
- 개인정보: 입력값은 브라우저 탭 안에서만 사용되고 전송·저장되지 않습니다.

## 도메인 연결 (homeshop.pickteller.com)

DNS(CNAME)는 카페24에서 2단계 인증이 필요해 별도로 진행합니다. 준비된 스크립트:

```bash
python3 work/venture/site_domain_swap.py --site homeshop --domain homeshop.pickteller.com           # 미리보기
python3 work/venture/site_domain_swap.py --site homeshop --domain homeshop.pickteller.com --apply   # CNAME·URL 치환
```
