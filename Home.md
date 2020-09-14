Welcome to the django_taxiapp wiki!

## 구현이 필요한 API 목록
* 회원가입
* 로그인
* 목록 조회
* 택시 배차 요청
* 기사 배차

## Model
### User
* type<passenger, driver>
* email

### Dispatch
* passenger_id
* driver_id
* address
* reserved_at
* accepted_at
