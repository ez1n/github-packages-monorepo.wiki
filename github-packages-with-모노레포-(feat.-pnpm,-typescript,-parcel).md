# practice-github-packages

> yarn berry → pnpm으로 마이그레이션 예정

### 사용 기술

- pnpm
- parcel
- typescript

## 세팅 과정

### 초기 세팅

1. **pnpm 설치 & init**

```bash
# root directory에서 실행
npm install -g pnpm
pnpm init
```

- pnpm으로 모노레포를 관리하기 때문에 pnpm 이외의 package manager를 사용하면 안됩니다.
- `"preinstall": "npx only-allow pnpm"` 을 설정하여 스크립트 실행전 pnpm 사용여부 체크

<br/>

2. **root directory > package.json 세팅**

<br/>

```json
{
  ...
  "name": "REPOSITORY_NAME",
  "version": "1.0.0",
  "main": "index.js",
  "license": "ISC",
  "packageManager": "pnpm@8.15.7",
  "repository": {
    "type": "git",
    "url": "https://github.com/imasdev/fms-fe-core-modules.git"
  },
  "publishConfig": {
    "@scope:registry": "https://npm.pkg.github.com"
  },
  "workspaces": [
    "packages/**"
  ],
  "devDependencies": {
    "pnpm": "^8.15.7"
  }
}

```

<br/>

3. **필요한 라이브러리 설치**

- 해당 프로젝트에서는 typescript와 parcel 사용

```bash
pnpm add -D parcel
pnpm add -D typescript
```

- .gitignore 파일 수정
```
dist
.parcel-cache
```

<br/>

4. **pnpm-workspace.yaml 설정 (패키지 워크스페이스)**

```yaml
# pnpm-workspace.yaml
packages:
  - "packages/**"
```

<br/>

5. **레지스트리 및 토큰 설정**

   > 자동으로 publish되는 부분까지 확인을 못해서 일단 로컬에서 돌아가도록 설정해놨습니다.
   > 가능한 방법을 알게되면 수정할 예정입니다!

   - ~/.zshrc에 토큰 설정

   ```shell
   open ~/.zshrc
   # export npmAuthToken=PERSONAL_TOKEN (zshrc 파일에 내용 입력 & 저장 후 닫기)
   source ~/.zshrc
   ```

   - .yarnrc 파일 설정

   ```
   # .yarnrc
   npmRegistries:
     "https://npm.pkg.github.com/":
       npmAlwaysAuth: true
       npmAuthToken: ${GITHUB_NPM_AUTH_TOKEN-''}
   ```

<br/>

6. **모듈 생성 및 package.json 설정**

- 배포할 패키지 이름에 따라 packages 하위에 폴더 생성
- 각 모듈별 package.json 작성
  ```json
  {
    "name": "@scope/MODULE_NAME",
    "version": "VERSION",
    "source": "src/index.ts",
    "main": "dist/index.js",
    "module": "dist/index.module.js",
    "types": "dist/index.d.ts",
    "files": ["dist"],
    "sideEffects": false,
    "keywords": [],
    "author": "imasdev",
    "license": "ISC",
    "script": {
      "build": "parcel build 'packages/*' --no-cache"
    },
    "repository": {
      "type": "git",
      "url": "repository_url"
    },
    "publishConfig": {
      "@scope:registry": "https://npm.pkg.github.com"
    }
  }
  ```
- src 폴더 하위에 원하는 함수 / 컴포넌트 등을 정의하고 src > index.ts 파일에서 import 및 export
  - `"source": "src/index.ts"` 로 설정했기 때문!

<br/>

7. **버전 수정**
   배포 전 package.json에서 변경된 모듈의 버전을 수정
   버전 규칙은 상의해서 정하면 될 듯
   현재는 0.0.2로 배포되어 있습니다.

<br/>

8. **빌드 & 배포**
   > pnpm은 자체적으로 workspace를 이용하기 때문에 repository 별로 배포를 진행하는 별도의 명령어 (yarn workspaces ~ foreach ...)를 실행할 필요가 없습니다.

- recursive publish
  - 현재 디렉토리에 있는 모든 패키지를 재귀적으로 찾아 배포 워크스페이스에 있는 모든 패키지를 배포
  - 하위 패키지에 있는 종속성도 함께 배포됨
- 현재 작업중인 모든 변경 사항을 commit 또는 push해야 배포가 가능합니다.

  ```bash
  pnpm build
  pnpm recursive publish
  ```

<br/>

```json
# parcel을 이용하여 build 명령어 실행
{
    ...
    "build": "parcel build 'packages/*' --no-cache"
}
```

<br/>

## 기술 선택 이유

1. typescript

- typescript를 이용하여 패키지를 배포하는 경우 해당 함수/컴포넌트의 parameter 타입이 추론되기 때문에 더욱 편리하게 이용할 수 있습니다.

2. [pnpm](https://pnpm.io/ko/installation)

- npm과 사용법이 유사함
- 디스크 공간 사용 최소화, 중복 패키지 설치 방지
- 빠른 설치 / 실행 → 병렬 다운로드를 통한 빠른 패키지 설치, 파일 복사 최소화
- yarn은 버전 충돌에 대한 이슈/사례가 많이 보임
- ~~한번쯤 사용해보고 싶었음~~

```
# .zshrc에서 단축키 설정도 가능
alias pn=pnpm
```

3. [parcel](https://ko.parceljs.org/getting_started.html)
   > 웹 애플리케이션의 번들러

- zero-configuration (설정이 따로 필요 없음) → 러닝커브가 낮아 도입하기 편리하다고 판단했어요
- 캐싱을 이용하여 빌드 속도가 빠름 (최초 빌드보다 두 번째 빌드부터 속도가 빨라진다고 함)
- webpack을 사용할 만큼 규모가 크지 않아 가벼운 번들러를 사용하는 것도 괜찮을 것 같음
