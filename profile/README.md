<div align="center">

<img src="https://raw.githubusercontent.com/delivery-junior/.github/main/profile/assets/banner-org.png" alt="딜리버리 막내 — 배달현황부터 정산 명세까지, 협력사 운영을 한 화면에서" width="100%">

**딜리버리 막내**는 배달대행 협력사 운영 대시보드입니다.<br>
배달현황 · 라이더 정산 · 미션 · 관리비를 한곳에서. 이 조직에서는 만들면서 쓰는 도구를 오픈소스로 공개합니다.

[jr.delivery](https://jr.delivery) · [서비스 상태](https://status.jr.delivery) · [업데이트 소식](https://changelog.jr.delivery)

</div>

### 오픈소스

카카오톡 봇을 만들고 돌리는 데 쓰는 도구들입니다. 아래 순서대로 서로 맞물립니다.

```
카카오톡 앱 ← Iris-EX 데몬 ← node-iris 봇

Iris-Box             : 카카오톡 앱과 Iris-EX 설치를 한 번에 묶음
create-node-iris-app : node-iris 봇 프로젝트를 만듦
```

| 프로젝트 | 설명 | 상태 |
| --- | --- | --- |
| [node-iris](https://github.com/delivery-junior/node-iris) | TypeScript 카카오톡 봇 라이브러리 — 컨트롤러·데코레이터·스케줄러 (npm `@delivery-junior/node-iris`) | [![npm](https://img.shields.io/npm/v/@delivery-junior/node-iris.svg)](https://www.npmjs.com/package/@delivery-junior/node-iris) [![CI](https://github.com/delivery-junior/node-iris/actions/workflows/ci.yml/badge.svg)](https://github.com/delivery-junior/node-iris/actions/workflows/ci.yml) [![license](https://img.shields.io/github/license/delivery-junior/node-iris)](https://github.com/delivery-junior/node-iris/blob/main/LICENSE) |
| [create-node-iris-app](https://github.com/delivery-junior/create-node-iris-app) | 명령 한 줄로 node-iris 봇 프로젝트를 만드는 생성기 (npm `@delivery-junior/create-node-iris-app`) | [![npm](https://img.shields.io/npm/v/@delivery-junior/create-node-iris-app.svg)](https://www.npmjs.com/package/@delivery-junior/create-node-iris-app) [![CI](https://github.com/delivery-junior/create-node-iris-app/actions/workflows/ci.yml/badge.svg)](https://github.com/delivery-junior/create-node-iris-app/actions/workflows/ci.yml) [![license](https://img.shields.io/github/license/delivery-junior/create-node-iris-app)](https://github.com/delivery-junior/create-node-iris-app/blob/main/LICENSE) |
| [Iris-EX](https://github.com/delivery-junior/Iris-EX) | [Iris](https://github.com/dolidolih/Iris) 데몬 fork — 실시간 감지·토큰 인증·TLS·새 대시보드 | pre-release · 기기 검증 전<br>[![build](https://github.com/delivery-junior/Iris-EX/actions/workflows/build.yml/badge.svg)](https://github.com/delivery-junior/Iris-EX/actions/workflows/build.yml) |
| [Iris-Box](https://github.com/delivery-junior/Iris-Box) | 카카오톡 봇 환경을 명령 하나로 묶는 도구 | 설계 단계<br>[![ci](https://github.com/delivery-junior/Iris-Box/actions/workflows/ci.yml/badge.svg)](https://github.com/delivery-junior/Iris-Box/actions/workflows/ci.yml) |

봇을 새로 시작한다면:

```bash
npm create @delivery-junior/node-iris-app@latest
```

Iris-EX 는 아직 실제 기기에서 검증하지 않은 pre-release 이고, Iris-Box 는 설계 단계입니다. 지금 바로 쓸 수 있는 것은 node-iris 와 create-node-iris-app 입니다.
