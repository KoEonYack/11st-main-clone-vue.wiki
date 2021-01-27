
우선 Netlify CLI는 로컬 개발 환경에서 Netlify Functions라는 서버리스 함수를 사용하기 위한 모듈입니다.
다른 기능들도 포함되어 있어서 조금 무겁습니다.

작업을 하시게 되면 먼저,
```
npm install -D netlify-cli
```
로 Netlify CLI를 설치하시고 루트 경로에 netlify.toml 파일을 생성해서 구성 옵션을 추가하세요~
구성 옵션은 다음과 같습니다.
11번가 완성본에 있는 내용과 같아요~

```
[build]
 command = "npm run build"
 functions = "functions" # Netlify 서버리스 함수가 작성된 디렉토리를 지정합니다.
 publish = "dist" # 프로젝트 빌드 결과의 디렉토리를 지정합니다.
[dev]
 framework = "#custom" # 감지할 프로젝트 유형을 지정합니다. 앱 서버 및 `targetPort` 옵션을 실행하는 명령 옵션은 `#custom`입니다.
 command = "npm run dev:parcel" # 연결할 프로젝트의 개발 서버를 실행하는 명령(스크립트)을 지정합니다.
 targetPort = 1111 # 연결할 프로젝트 개발 서버의 포트를 지정합니다.
 port = 8080 # 출력할 Netlify 서버의 포트를 지정합니다.
 publish = "dist" # 프로젝트의 정적 콘텐츠 디렉토리를 지정합니다.
 autoLaunch = false # Netlify 서버가 준비되면 자동으로 브라우저를 오픈할 것인지 지정합니다.
```
현재 Parcel 번들러가 1234 포트에 개발 서버를 여는데, Parcel 번들러는 기본적으로 1234 포트를 사용하기 때문에 혹시나 다른 Parcel 번들러를 사용하는 프로젝트와 충돌이 발생하지 않도록 저는 1111로 설정했습니다.
package.json 파일의 scripts 부분에 다음과 같이 작성하시면 됩니다.
```json
"dev:parcel": "parcel index.html --port 1111",
"dev": "netlify dev",
"build": "parcel build index.html"
```
그리고 npm run dev를 실행하면 이제 8080 포트로 접근해야 합니다.
관련된 동작 개념은 다음 링크를 참고하세요.
https://cli.netlify.com/netlify-dev/#netlifytoml-dev-block
그리고 이제 루트 경로에 functions라는 폴더를 만들어서 원하는 이름으로 JS 파일을 생성하세요.
(예를 들어 heropy.js를 만들었다고 가정하겠습니다)

그리고 다음과 같이 시작하시면 됩니다.

async 키워드는 필수입니다.

```js
exports.handler = async function (event) {
 return {
  statusCode: 200,
  body: JSON.stringify({ message: 'Hello HEROPY!' })
 }
}
```
그러면 이제 http://localhost:8888/.netlify/functions/heropy 로 접근하시면 위에서 작성한 함수의 반환 값이 출력됩니다.
이제 로컬에서는 /.netlify/functions/heropy 로 데이터를 요청할 수 있어서 src/plugins/fetchData.js 를 다음과 같이 수정할 수 있습니다.

```js
import axios from 'axios'
export default {
 install (Vue) {
  Vue.prototype.$fetch = async payload => {
   const { requestName } = payload
   const res = await axios.get(`/.netlify/functions/main?apiKey=${process.env.API_KEY}&requestName=${requestName}`)
   return res.data
  }
 }
}
```