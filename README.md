# 경력기술서

개발 경력과 프로젝트 경험을 정리하는 개인 경력기술서입니다. 프로젝트별 담당 역할과 기술, 문제 해결 과정 및 검증된 결과를 문서 형태로 소개할 예정입니다.

## 프로젝트 구성

```text
career-statement/
├── index.html      # 경력기술서 페이지
├── style.css       # 화면 및 인쇄 스타일
├── build.mjs       # 배포 대상 파일 생성
└── wrangler.jsonc  # Cloudflare Workers 정적 파일 설정
```

페이지는 HTML과 CSS로 구성되어 있으며, 별도의 프레임워크나 서버가 필요하지 않습니다.

## 로컬 확인

`index.html`을 브라우저에서 열면 페이지를 확인할 수 있습니다. 배포용 파일을 만들려면 Node.js가 필요합니다.

```bash
node build.mjs
```

빌드는 `dist/`를 새로 만들고 `index.html`과 `style.css`만 복사합니다. 기존 `dist/` 내용은 삭제되므로 직접 작성한 파일을 보관하지 마세요.

## 배포

Cloudflare Workers Static Assets와 Workers Builds를 이용한 자동 배포를 준비하고 있습니다. GitHub 저장소 연결 및 사용자 도메인 설정은 아직 완료되지 않았습니다.

| 설정 | 값 |
| --- | --- |
| 빌드 명령 | `node build.mjs` |
| 배포 명령 | `npx wrangler deploy` |
| 정적 파일 경로 | `dist/` |
| 운영 브랜치 | `main` 예정 |

도메인 `jslog.kr`은 Cloudflare에 연결되어 있으며, 경력기술서의 서브도메인은 배포 시 설정할 예정입니다.

## 콘텐츠 관리

공개할 수 있는 내용만 페이지에 반영합니다. 내부 조사 자료와 인증정보는 저장소 및 배포 결과물에 포함하지 않습니다.
