# asaju.com 대표 사이트

asaju.com 도메인의 메인 랜딩 페이지를 위한 저장소입니다.

## 아키텍처
빠른 로딩 속도와 간편한 관리를 위해 프레임워크 없이 순수 정적 HTML과 CSS로만 구성되었습니다.

## 배포 가이드 (Cloudflare Pages)

1. GitHub에 `asaju-main` 저장소 생성 및 코드 Push
2. Cloudflare Pages에서 새 프로젝트 생성
3. GitHub `asaju-main` 저장소 연결 (빌드 설정: 없음, 출력 디렉토리: `/`)
4. 배포 완료 후 `asaju-main.pages.dev` 주소에서 정상 동작 확인
5. Custom Domains 설정에서 다음 도메인 추가:
   - `asaju.com`
   - `www.asaju.com`
6. (주의) 기존 DNS 레코드 변경은 Synology DDNS가 `home.asaju.com`으로 완전히 이전된 후 진행해야 합니다.

## 파일 구성
- `index.html`: 메인 페이지 마크업
- `style.css`: 전역 스타일시트
- `GEMINI.md`: AI 에이전트를 위한 컨텍스트 및 규칙

## 로컬에서 확인하기
개발 환경(Linux Desktop)에서 페이지를 바로 확인하려면 터미널에서 다음 명령어를 실행하세요:
```bash
xdg-open index.html
```
(또는 브라우저 주소창에 `file:///전체경로/index.html`을 입력하여 열 수 있습니다.)
