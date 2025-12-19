<img alt="image" src="https://github.com/minjeongss/SofteerBootcamp6-Team5-HyFive/blob/dev/docs/architech-cicd.png" />

<h2>👀 도입 배경</h2>
<p>가치타 서비스를 데모데이에 제공하기 위해선 빌드 및 배포는 필수적이었습니다. 매번 필요한 순간에 검사를 빌드를 하고, 배포를 하는 과정이 비효율적이라고 생각해 자동화 파이프라인 도입을 고민하게 되었습니다.</p>
<h3>빌드 자동화 포인트: CI</h3>
<p>필요한 순간만 빌드를 진행하면 문제가 눈덩이처럼 불어날 수 있습니다.</p>
<ul>
<li>문제 누적되는 현상</li>
<li>정적 테스트의 영향이 축소되는 현상</li>
<li>빠른 피드백이 이루어지지 않는 현상</li>
</ul>
<p>특히 가치타 프로젝트의 경우, 정적 테스트(단위 테스트, 통합 테스트)를 진행하기에 초기에 문제를 잡지 못하면 개발자의 의도와 다르게 동작하는 코드를 고치기란 쉽지 않았습니다. 이 문제를 예방하기 위해 CI 단계에서  eslint, prettier, typescript, vitest 기반의 검증을 자동화해 dev 브랜치(백엔드와 공동으로 사용하는 병합용 브랜치)로 합쳐지기 전 품질 검증을 통과할 수 있게 파이프라인을 구축했습니다.</p>
<h3>배포 자동화 포인트: CD</h3>
<p>매번 커밋을 할 때마다 배포를 진행하게 된다면, 배포에 사용되는 비용이 상당히 커질 위험성이 존재했습니다. 이를 해결하기 위해 작업계와 운영계를 분리했습니다.</p>
<ul>
<li>작업 전용 브랜치(dev-fe): 테스트 검증만 수행</li>
<li>운영 전용 브랜치(dev, main): 배포만 수행</li>
</ul>
<h2>🚀 CI</h2>
<ul>
<li>정의: 지속적 통합</li>
<li>동작: 코드 변경 사항에 대해 빌드/테스트를 수행해 → 문제 조기에 발견+해결</li>
</ul>
<h3>종류</h3>
<ul>
<li>정적 테스트</li>
<li>사전 빌드 테스트</li>
</ul>
<h3>패키지 매니저: pnpm</h3>
<p>패키지매니저를 pnpm, yarn, npm 중에서 pnpm으로 결정하게 된 이유에는 설치 속도, 모듈 공유 및 중복 제거, 캐시 전략에서 모두 우수한 특성을 지녔기 때문이었습니다.</p>

항목 | pnpm ✅ | yarn | npm
-- | -- | -- | --
설치 속도 (cold start) | 매우 빠름 | 중간 | 느림
설치 속도 (warm + cache) | 가장 빠름 | 빠름 | 느림
디스크 사용량 | 최소 (하드링크 기반) | 중간 (압축 캐시) | 가장 큼 (복사본 저장)
모듈 공유 및 중복 제거 | 하드링크로 전역 저장소 사용 | 캐시 기반 (압축 해제 필요) | 각 프로젝트 별 node_modules
캐시 전략 | 전역 저장소 + 하드링크 | 압축된 zip 캐시 활용 | 로컬 캐시만 사용
CI 캐시 최적화 | .pnpm-store만 저장하면 됨 | .yarn/cache zip 저장 | node_modules 자체 저장
의존성 충돌 방지 | 엄격한 버전 고정 구조 | 허용 | 유연한(때로는 충돌 유발)

<h3>과정</h3>
<ul>
<li>
<p>pnpm 의존성 캐싱 및 복원</p>
</li>
<li>
<p>테스트(eslint, prettier, typescript, vitest)</p>
</li>
<li>
<p>프로덕션 빌드 테스트</p>
</li>
</ul>

<h3>캐시 전략</h3>
<ul>
<li>
<p>캐시하는 것들의 종류</p>
<ul>
<li>.pnpm-store: Cache pnpm store 스텝에서 관리 → 패키지 설치 속도</li>
<li>pnpm의 internal 캐시: Use Node.js 스텝에서 관리 → 환경 세팅 및 보조적 캐시 관리</li>
</ul>
</li>
<li>
<p>pnpm-store 활용법: 의존성 캐싱</p>
<ul>
<li>pnpm 동작 방법: 전역 저장소인 pnpm store에 의존성을 설치한 후 하드링크로 연결</li>
<li>캐시하는 방법
<ul>
<li>path: 실제 대상 .pnpm-store</li>
<li>key: pnpm-lock.yaml을 기준으로 의존성이 바뀌면 자동으로 캐시 생성</li>
<li>restore-keys: 버전이 정확히 맞지 않아도 비슷한 캐시 사용 가능하게 함</li>
</ul>
</li>
</ul>
<pre><code class="language-jsx">- name: Cache pnpm store
  uses: actions/cache@v4
  with:
    path: ~/.pnpm-store
    key: ${{ runner.os }}-pnpm-store-${{ hashFiles('frontend/pnpm-lock.yaml') }}
    restore-keys: |
      ${{ runner.os }}-pnpm-store-
</code></pre>
<ul>
<li>저장하는 방법: s3 기반으로 압축하여 저장
<ul>
<li>CI 최초 실행: .pnpm-store가 없으니 처음 설치 및 캐시 저장</li>
<li>CI 최초 이후 실행: pnpm-lock.yaml이 변경되지 않는다면 캐시 복원 및 하드링크 연결</li>
</ul>
</li>
<li>확인 방법: github actions의 caches에 존재</li>
</ul>
</li>
</ul>


<h2>🚀  CD</h2>
<ul>
<li>정의: 지속적 배포</li>
<li>동작: ci 과정을 통해 테스트를 통과한 코드를 자동으로 배포</li>
</ul>
<h3>방법</h3>
<ul>
<li>프론트 독단 배포: <strong>S3 + CloudFront ✅</strong>
<ul>
<li>배포 대상: s3 버킷</li>
<li>캐시 처리: cloudfront로 빠르게 제공+무효화 가능 → 속도 빠름</li>
<li>롤백 지원: 없음</li>
<li>무중단 배포: 없음</li>
</ul>
</li>
<li>프론트+백엔드 함께 배포: <strong>S3 + CodeDeploy(ec2+nginix)</strong>
</li>
<li>프론트 독단 배포 VS 프론트+백엔드 함께 배포</li>
</ul>
<p>현재 가치타의 서비스의 경우, 빠른 속도와 언제든 터지지 않는 안정성을 고려하는 것이 필요했습니다. 가끔 알 수 없는 이유로 터지는 서버가 존재했기에, 다운된다면 클라이언트에서 제공하는 화면 자체를 보여주는 것이 불가능했습니다.</p>
<p>이러한 이유들로 프론트 독단 배포를 결심하게 되었습니다.</p>

  | 프론트 독단 배포 ✅ | 프론트+백엔드 함께 배포
-- | -- | --
통합 관리 | 어려움 | 쉬움
보안/내부망 설정 | 통일되지 않음 | 통일됨
배포 버전 관리(롤백) | 어려움 | 쉬움
속도 | 빠름 | 느림
서버 다운시 | API 통신에만 지장있으며, 서비스 접속 가능 | 전체 서비스 다운
캐시 무효화 | 편리함 | 빌드시 직접 파일명에 해시 붙이는 작업 필요

<h3>과정</h3>
<ul>
<li>프로덕션 빌드 → 해시 강제 할당</li>
<li>s3에 빌드 파일 업로드 → index.html 제외 1년 캐시 할당</li>
</ul>
<h3>💬 최적화 고민 포인트: 캐시 무효화 적용 여부</h3>
<p><strong>1차 시도 방식: 모든 파일을 한 번에 S3에 업로드한 후, Cloudfront에서 index.html만 캐싱 무효화</strong></p>
<ul>
<li><strong>목적</strong>: Cloudfront의 기본 캐시 전략을 활용하자!</li>
<li><strong>문제점</strong></li>
</ul>
<p>index.html의 경우, 캐시를 적용하게 된다면 무효화해주어야 하는 목록이 상당히 많습니다. 해당 목록엔 앱 자체 웹뷰 캐싱, 브라우저 캐싱, Cloudfront 캐싱, s3 만료 정책이 존재합니다.</p>
<p>위의 모든 캐싱을 올바르게 무효화했는지 확인하는 방법이 모호했으며, Cloudfront 캐시 무효화에는 요금이 부여되었습니다.</p>
<p>추가로 index.html을 제외한 나머지가 내용이 바뀌되 이름이 동일한 경우 무효화를 해주어야 한다는 추가적인 문제점이 발견되었습니다. 이 경우 전체를 무효화하는 로직이 필요했는데, CDN 캐시의 장점의 전혀 활용하지 못하는 전략이었습니다.</p>
<p>효율적인 방법 도입이 절대적으로 필요해졌습니다.</p>
<p><strong>2차 시도 방식: 빌드시 해시를 강제로 할당하며, index.html은 캐시하지 않고 assets의 경우 1년의 캐시를 부여</strong></p>
<ul>
<li><strong>목적:</strong> 빌드단에서 매번 새로운 해시를 생성해 캐시의 전략을 명확히 수립하자!</li>
</ul>
<p>빌드에서 값이 변경되었다면 새로운 해시를 생성하고, 값이 변경되지 않았다면 기존 해시를 유지하는 전략을 도입했습니다.</p>

변경 전 | 변경 후
-- | --
<img alt="image" src="https://github.com/minjeongss/SofteerBootcamp6-Team5-HyFive/blob/dev/docs/ex-cicd1.png" />  |  <img alt="image" src="https://github.com/minjeongss/SofteerBootcamp6-Team5-HyFive/blob/dev/docs/ex-cicd2.png" /> 


- **도입 효과**

해당 방법을 도입하자, assets의 내부는 늘 새로운 요소로 구성됨이 보장되었고 assets은 캐시 무효화가 필요하지 않다고 확정할 수 있었습니다. 그러자 캐시의 범위를 크게 확장시킬 수 있었고, 1년이라는 캐시 기간을 부여하게 되었습니다.

index.html도 해당 기간 부여 방식과 통일되게, S3에 업로드할 때 캐시 자체를 적용하지 않는 방법을 도입했습니다. 이 방법을 도입하자 Cloudfront의 무효화가 무의미해졌고, 자동으로 제거할 수 있었습니다.

- 빌드시 해시 강제 할당 방법

vite.config.ts에서 build시 rollup option으로 각 build 산출물의 특성에 맞게 해시를 부여했습니다.


```ts
build: {
    rollupOptions: {
      output: {
        // JS entry 리소스
        entryFileNames: "assets/[name]-[hash].js",
        // Lazy-loaded chunk (dynamic import)
        chunkFileNames: "assets/[name]-[hash].js",
        // CSS, 이미지, 폰트 등 정적 리소스
        assetFileNames: "assets/[name]-[hash].[ext]",
      },
    },
  },
```

**3차 시도 방식: 빌드시 해시를 강제로 할당하며, index.html 단기 캐싱, assets 장기 캐싱 진행**

- 목적: index.html도 캐시를 최대한 활용하기 위한 단기 캐싱 도입

index.html을 캐시하자 매번 새로운 값을 캐시 서버에서 가져오게 되며, 333ms의 시간이 소요되었습니다. 새로고침을 할 때마다 새롭게 가져오는 것이 느리다고 판단하였고 index.html에도 캐싱을 다시 도입하게 되었습니다.

단, index.html의 경우 assets와 다르게 값 변경 가능성이 높아 장기 캐싱을 할 수 없어 단기 캐싱을 적용했습니다. 이때 단기 캐시의 기간은 하루로 설정했는데, 배차 알고리즘의 결과물이 하루마다 변경되기에 서비스의 특성에 맞춘 것입니다.

- 결과: index.html 호출 속도 333ms > 27ms로 단축 👍

<h2>💭 AWS에서의 보안: IAM</h2>
<p>CI/CD 환경에서 AWS 권한을 어떻게 부여할지는 보안의 핵심이었습니다.</p>
<p>초기에는 단순 Access Token을 이용하는 방식을 고려했으나, 이는 무기한으로 유효한 고정형 키이기 때문에 탈취될 경우 보안 사고로 이어질 수 있다는 리스크가 컸습니다.</p>
<p>이에 따라 <strong>OIDC(OpenID Connect)</strong> 기반 인증을 채택했습니다. GitHub Actions가 신뢰할 수 있는 주체임을 AWS IAM에 등록해두고, 실제 워크플로우 실행 시 마다 STS(Security Token Service)를 통해 <strong>임시 자격 증명</strong>을 발급받도록 했습니다.</p>
<p>결과적으로 CI/CD 과정에서 보안 키를 따로 관리하지 않아도 되는 자동화된 보안 체계를 구축할 수 있었습니다.</p>
<h3>보안에 취약한 방법: access token</h3>
<ul>
<li>발급 방법: IAM 콘솔에서 수동으로 발급</li>
<li>사용법: access key ID+secret access key</li>
<li>인증법: 발급받은 토큰을 secrets에 등록</li>
<li>만료: 무제한 및 수동 삭제</li>
<li>위험: 고정형 토큰이기에 탈취되면 위험성 존재</li>
</ul>
<h3>보안에 강한 방법: OIDC ✅</h3>
<ul>
<li>발급: CI/CD 시스템이 OIDC 토큰으로 assume</li>
<li>사용법: OIDC 토큰으로 STS(security token service)를 통해 임시 자격 증명 받음 → 만료 시간 짧으며, 사용 후 폐기</li>
<li>인증법: 외부 신뢰 주체가 인증된 주체임을 증명 → Github Actions, OIDC provider가 aws 역할을 assume</li>
<li>만료: 1시간 내외 및 자동 만료</li>
<li>위험: 역할 기반이고 키가 매 요청마다 새로 발급되기에, 코드 외부 노출될 확률 없음</li>
</ul>
<h3>프로젝트에서의 선택: OIDC</h3>
<ul>
<li>Github Actions 동작</li>
<li>aws 내부에서 자격 증명 발급
<ul>
<li>OIDC provider에 의해 signed token 발급</li>
<li>aws IAM 역할에서 해당 issuer를 신뢰하도록 설정</li>
<li>Github Actions은 토큰으로 AssumeRoleWithWebIdentity 요청</li>
<li>aws가 제한된 시간 동안 유효한 임시 자격 증명 발급</li>
</ul>
</li>
<li>해당 자격 증명으로 CD 작업 진행</li>
</ul>
<h2>🧺 AWS S3: 빌드 파일 저장소</h2>
<h3>bucket permission</h3>
<ul>
<li>
<p>종류</p>
<ul>
<li>Block public access(bucket settings)=BPA</li>
<li>Bucket Policy</li>
</ul>
</li>
<li>
<p>상황에 따른 ON/OFF 방법</p>
<ul>
<li>퍼블릭으로 이미지 접근 허용: BPA OFF+Buckey Policy에서 전체 접근 허용</li>
<li>안전하게 이미지 접근 허용(Presigned URL 사용): BPA ON</li>
<li>인증된 사용자만 접근 허용: BPA ON+IAM User 정책 또는 Buckey Policy에서 일부 접근 허용</li>
</ul>
</li>
<li>
<p>가치타 프로젝트의 상황</p>

리소스 | 퍼블릭 공개 | 접근 방법
-- | -- | --
frontend/ | ❌ 절대 안 됨 | CloudFront 전용
images/ | ✅ 가능 | Presigned URL로만 조회


</li>
<li>
<p>결정: BPA OFF+Bucket Policy로 frontend, backend의 비공개 접근 제한</p>
</li>
</ul>
<h3>Block public access(bucket settings)=BPA</h3>
<ul>
<li>역할: 퍼블릭 접근 차제를 물리적으로 차단하는 최상위 보안 장치</li>
<li>&quot;Principal&quot;: &quot;*&quot; → 차단</li>
</ul>
<h3>Bucket Policy</h3>
<ul>
<li>역할: 조건부로 접근 허용/거부하는 정책 JSON</li>
<li>BPA가 활성화된 상태에선 퍼블릭 URL 접근 불가능</li>
<li>BPA가 활성화된 상태에선 인증된 사용자 접근만 가능(Cloudfront, Presigned URL)</li>
<li>BPA가 비활성화된 상태에선 Policy로 인증된 사용자 접근만 가능하도록 설정 필요</li>
</ul>

### folder 생성: Server-side encryption

- 정의: 데이터를 저장할 때 암호화하고, 복호화해주는 기능
- 구성 방법
    - **Don’t specify an encryption key**: 버킷 기본 설정 사용(SSE-S3, SSE-KMS)
    - **Specify an encryption key**: 직접 지정한 KMS 키 또는 고객 키 사용(SSE-C) → 민감 데이터, 별도 보안 정책 존재할 때 사용
- 🔎 이미지를 조회할 때 도움이 되는 암호화 기능인가?
    - 접근 제어와 무관한 기능이기에 필요하지 않습니다.
    - 저장시에 암호화를 진행하여 파일 자체에 암호화를 거는 것이기에 민감 데이터가 아닌 이상 기본 설정을 사용하는 것이 오버엔지니어링을 하지 않는 방법입니다.
    - 만약 사용자가 이미지를 조회하는 경우에 보안을 강화하고 싶다면, IAM-S3 버킷 정책으로 열람자를 제한하고 사용자별로 Pre-signed URL을 발급하여 제어할 수 있습니다.

<img alt="image" src="https://github.com/minjeongss/SofteerBootcamp6-Team5-HyFive/blob/dev/docs/ex-cicd3.png" /> 

### folder 구조

- frontend: 프론트엔드의 프로덕션 빌드
- backend: 백엔드의 프로덕션 빌드
- images: 사용자가 업로드하는 차량의 정적 이미지 아카이빙

<img alt="image" src="https://github.com/minjeongss/SofteerBootcamp6-Team5-HyFive/blob/dev/docs/ex-cicd4.png" /> 
## 🌐 AWS Cloudfront: 배포의 시작점

### default origin 설정: SPA 초기진입 대응

- default root object: index.html 설정

Cloudfront는 / 요청을 받으면 루트 경로의 index.html을 찾지 못하는 경우 403을 리턴하게 됩니다. 현재 배포하고자 하는 프로젝트가 SPA이기에, 초기 진입점을 index.html로 명시해야 합니다.
<img alt="image" src="https://github.com/minjeongss/SofteerBootcamp6-Team5-HyFive/blob/dev/docs/ex-cicd5.png" /> 
### error page 설정: SPA 라우터 이동 대응

- Error pages의 403 에러: index.html 응답 및 HTTP response code 200 처리
- Error pages의 404 에러: index.html 응답 및 HTTP response code 200 처리

SPA의 경우, 서버 라우팅이 아닌 클라이언트 라우팅이기에 /book이라는 파일을 찾다가 404를 리턴하게 됩니다. Cloudfront에서 403, 404를 받아도 index.html 및 200을 리턴해주어야, SPA가 해당 url(/book)을 처리하고 정상 페이지를 렌더링할 수 있습니다.
<img alt="image" src="https://github.com/minjeongss/SofteerBootcamp6-Team5-HyFive/blob/dev/docs/ex-cicd6.png" /> 
## 트러블슈팅

### CI 워크플로우에서 사전 빌드 아티팩트를 CD 워크플로우에서 활용 불가능

- **초기 선택 방법**

CI 워크플로우에서 사전 빌드 테스트를 한 파일을 아티팩트로 저장하고, CD 워크플로우에서 해당 아티팩트를 불러와 빌드 과정을 최소화하려고 했습니다.

- 문제 상황

CI, CD가 동일하지 않은 다른 워크플로우에서 동작한다면 아티팩트를 찾을 수 없어 사용이 불가능함을 깨달았습니다.
<img alt="image" src="https://github.com/minjeongss/SofteerBootcamp6-Team5-HyFive/blob/dev/docs/ex-cicd7.png" /> 
- **해결법**

CI 워크플로우와 CD 워크플로우에서 모두 빌드를 진행하기로 했으며, 각 워크플로우에서의 빌드 목적에는 명확한 목적의 차이를 두었습니다.

- CI 워크플로우: 사전에 프로덕션 빌드를 테스트한다.
- CD 워크플로우: 검증된 파일을 프로덕션 빌드하여 배포에 활용한다.

<img alt="image" src="https://github.com/minjeongss/SofteerBootcamp6-Team5-HyFive/blob/dev/docs/ex-cicd8.png" /> 

<!-- notionvc: 2b9bb41d-c38d-41e7-92b3-848c372aff31 -->