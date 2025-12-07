## 실습 결과 스크린샷
* `sqlite3.exe` 실행 화면
 * ![실행 화면](https://github.com/user-attachments/assets/96f73021-a73d-4ecd-9dd4-16eafea7a18d)
***

* `CREATE TABLE` 실행 및 `.table` 확인 화면
 * ![create](https://github.com/user-attachments/assets/bcb5891a-682b-42e7-8f8e-dd5378fabf2e)
***

* `INSERT` 실행 및 `SELECT` 조회 결과 화면 (오류 메시지 포함)
 * ![insert select](https://github.com/user-attachments/assets/3b8f5f9b-312b-4f38-b39b-ec24d4aa8418)
***

* `.save` 및 `.open` 실행 화면
 * ![save open](https://github.com/user-attachments/assets/e0a072ba-5fe9-40f2-a4b9-404a26f4494f)

## 실습 소감
* 이번 SQLite 실습을 하면서 처음으로 SQL 명령어를 직접 써봤는데, 생각보다 어렵지 않아서 신기했다. 테이블을 만들고(CREATE TABLE), 데이터를 넣고(INSERT), 다시 조회하는(SELECT) 과정이 실제로 어떻게 돌아가는지 조금은 감이 잡힌 것 같다.

* 특히 기본키가 겹치면 오류가 나는 걸 직접 보니까, 데이터베이스가 왜 규칙을 중요하게 챙기는지 이해할 수 있었다. 또 메모리 DB를 파일로 저장했다가 다시 여는 것도 해보면서, 데이터베이스가 실제 프로그램에서 어떻게 사용되는지 상상하는 데 도움이 됐다.

* 전체적으로 기초적인 내용이었지만, “데이터베이스가 이런 식으로 작동하는구나” 하고 처음 맛본 느낌이라 나름 재미있었다.