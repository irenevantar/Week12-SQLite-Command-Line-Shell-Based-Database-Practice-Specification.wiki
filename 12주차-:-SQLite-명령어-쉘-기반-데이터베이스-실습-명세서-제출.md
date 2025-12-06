
<img width="" height="" alt="스크린샷 2025-12-06 173711" src="https://github.com/user-attachments/assets/b0323d87-24b0-4061-8e8b-c1f0b90e5060" />
<img width="" height="" alt="스크린샷 2025-12-06 173748" src="https://github.com/user-attachments/assets/d48f9695-cbfa-472a-bf0d-2b4459bf4aeb" />
<img width="" height="" alt="스크린샷 2025-12-06 173841" src="https://github.com/user-attachments/assets/c3dc4540-4e97-4a24-80e9-3ba9801b21e1" />
<img width="" height="" alt="스크린샷 2025-12-06 173913" src="https://github.com/user-attachments/assets/6c13fb13-3919-4791-8d14-1b39beff241c" />
<img width="" height="" alt="스크린샷 2025-12-06 173955" src="https://github.com/user-attachments/assets/d8752642-35ac-498f-89cc-8306aab849bd" />

# 실습 소감
이번 SQLite 명령행 쉘 기반 데이터베이스 실습을 통해 데이터베이스의 기본적인 동작 원리를 직접 경험하고 이해할 수 있었습니다. 특히 초심자 입장에서 느낀 점은 다음과 같습니다.

SQL 명령어의 직관성 체감: CREATE TABLE, INSERT, SELECT와 같은 SQL 명령어들이 실제 데이터베이스를 만들고, 데이터를 넣고, 조회하는 과정을 얼마나 직관적으로 처리하는지 알 수 있었습니다. 몇 줄의 명령만으로도 데이터 구조를 만들고 데이터를 관리할 수 있다는 점이 인상적이었습니다.

데이터 무결성의 중요성 학습: departid를 PRIMARY KEY로 지정한 후, 동일한 ID로 데이터를 재차 삽입했을 때 오류 메시지(UNIQUE constraint failed)가 출력되는 것을 직접 확인했습니다. 이를 통해 데이터베이스에서 중복이 없는 고유한 값의 중요성(데이터 무결성)을 명확하게 이해할 수 있었습니다.

영속적인 데이터 관리 이해: 명령어 쉘에서 작업한 내용이 메모리에만 남아있다가, .save univ.db 명령을 통해 파일 형태로 영구적으로 저장되는 과정을 실습했습니다. 이는 데이터베이스가 데이터를 안전하게 보존하고 다시 불러와 사용할 수 있도록 하는 핵심적인 역할임을 깨닫게 해 주었습니다.

결론적으로, SQLite 쉘 환경에서 핵심적인 SQL 명령을 직접 입력하고 결과를 확인함으로써 데이터베이스의 기본 원리와 데이터 관리의 중요성을 쉽게 배울 수 있는 유익한 실습이었습니다.
