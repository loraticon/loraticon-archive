# 색인 점검 및 배포 확인 (2026-09-21)

## 확인된 사실

- 기존 GitHub Pages의 홈페이지·상품 상세·블로그 상세를 자동 이동 없이 확인했다. 모두 새 도메인의 대응 URL로 HTTP 301을 반환한다. 이전 검사의 200은 자동 리디렉션 후의 응답이었다. 중복 호스팅을 해결하기 위한 추가 리디렉션이나 호스팅 이전은 필요하지 않다.
- 현재 canonical, robots.txt와 사용자 지정 도메인은 유지한다. `/index.html`은 `/` canonical로 통합한다. GitHub Pages에 지원되지 않는 서버 리디렉션 설정을 추가하지 않는다.
- 실제 사이트맵은 `/sitemap-v2.xml`이다. `/sitemap.xml`의 부재 자체가 색인 장애는 아니므로 파일을 중복 생성하지 않는다.

## 이번 변경

- 홈페이지에 14개 상품의 실제 HTML 링크·이미지·설명을 포함했다. JavaScript가 없어도 전체 목록을 볼 수 있으며, JavaScript는 카테고리 표시만 필터링한다. 이미지 크기는 로컬 WebP 헤더에서 읽었다.
- 블로그 목록의 46개 카드는 각 기존 소개 페이지에 기록된 네이버 원문으로 직접 연결한다. 새 창 이동을 화면에 안내한다.
- 기존 소개 페이지 46개는 URL과 내용을 보존하면서 `noindex, follow`를 적용하고 사이트맵에서 제외했다. 이는 네이버 원문 색인 보장이나 순위 이전 수단이 아니다.
- 사이트맵에는 홈페이지·소개·블로그 목록·상품 상세 14개, 총 17개 URL이 남는다. 수정한 홈페이지와 블로그 목록의 lastmod만 갱신했다.

## 배포 후 할 일

1. 변경을 검토한 뒤 커밋·push하고 GitHub Pages 배포가 완료되는지 확인한다.
2. 홈페이지 원본 HTML에 14개 상품 링크가 있는지, 블로그 카드가 올바른 네이버 원문으로 열리는지 확인한다.
3. Search Console의 사이트맵에서 `https://archive.loraticon.com/sitemap-v2.xml`의 성공 여부를 확인한다. 기존에 성공한 같은 사이트맵을 매번 다시 제출할 필요는 없다.
4. 홈페이지·블로그 목록·주요 상품 상세의 URL 검사에서 마지막 크롤링, Google 선택 canonical 및 렌더링된 HTML을 확인한다. 수정된 중요 URL만 색인을 요청한다.
5. 소개 페이지는 재크롤링 후 'noindex에 의해 제외됨'으로 바뀔 수 있다. 의도한 결과이며, 미색인 건수를 0으로 만드는 것이 목표가 아니다.
6. 네이버 게시물이 공개이고 검색 허용 상태인지 작성자 설정에서 확인한다. 아카이브의 Search Console로 네이버 소유 URL의 색인을 직접 요청하거나 강제할 수 없다.

재크롤링·색인 결정에는 정해진 완료 기한이 없다. 구 GitHub URL이 검색 결과에 남는 것만으로 리디렉션 실패라고 판단하지 않는다. 글자 수나 구조화 데이터 유무만으로 미색인 원인을 확정하지 않는다.

참고: [Google 링크 가이드](https://developers.google.com/search/docs/crawling-indexing/links-crawlable), [noindex 안내](https://developers.google.com/search/docs/crawling-indexing/block-indexing), [사이트 이전 안내](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes).
