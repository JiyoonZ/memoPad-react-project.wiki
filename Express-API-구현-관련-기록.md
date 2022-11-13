## express 설계 , server 폴더 구조 이해하기
- db 폴더 
  - schema : 데이터의 스키마 구조(어떤 데이터들이 들어간것인지, 세부적인 타입과 필수여부 등)
  - model : mongoose 를 사용하여 데이터 CRUD (그외 1가지 데이터만 찾기 등 여러 함수활용 가능)
- controller 폴더
  - 사용자의 액션을 처리 -> 추가/수정/삭제/조회 등 사용자의 액션을 처리하고 응답값을 전달
  - 모든비지니스 로직 (찾아보니 service 라는 폴더로도 사용하지만 내 프로젝트에는 대단한 로직이 필요치 않아서 여기에 다 작성) 
- router 폴더
  - 다룰 데이터마다 라우터 설정 (api 엔드포인트)
- app.js 파일
  - router 폴더에서 설정한 라우터를 불러와 최종적인 라우터 설정 ( api start 포인트 부분이 여기서 나뉘는거같다...)


## 모든 에러와 오류 기록하기
- postman 으로 POST api 요청시 계속 에러
  - 에러메세지에 계속 필수 데이터인 제목, 내용이 없다고 뜬다.
  - postman post 요청시 raw > json 선택 되어있나 확인 했지만 계속 오류 
  - console 찍어보니 req.body에 아무것도 안뜸 
  - 🚩 해결
    - src > app.js 폴더에서 json parser 을 해줘야한다는 사실을 발견
    -
```
import bodyParser from "body-parser";

app.use(bodyParser.json());
app.use(bodyParser.urlencoded({extended: true}));

```