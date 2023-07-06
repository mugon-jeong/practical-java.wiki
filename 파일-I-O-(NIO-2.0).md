# `java.nio`
<img width="625" alt="image" src="https://github.com/mugon-jeong/practical-java/assets/68521263/b091c873-4101-4dd9-ba98-8fda42651ba5">

- 심볼릭 링크 지원
- 상호 운영성
- 가시성
- 파일 동기화 기능
- 예외 처리 명확화

## java.noi.file 핵심 인터페이스와 클래스

<img width="615" alt="image" src="https://github.com/mugon-jeong/practical-java/assets/68521263/74c2f314-13c8-461e-92a1-87f3f9fae966">
<img width="615" alt="image" src="https://github.com/mugon-jeong/practical-java/assets/68521263/da6e8615-e954-499b-8f59-96f5a72eab7f">

<img width="615" alt="image" src="https://github.com/mugon-jeong/practical-java/assets/68521263/b095acff-2274-4a71-a47d-404182cb3d4f">

- NIO는 경로 처리와 파일 처리가 별도로 분리
- NIO는 블로킹 없이 데이터를 처리할 수 있는 기능 제공

# Path를 이용한 경로 관리
- Path는 플랫폼 독립적이지 않다.
- Path 정보가 반드시 해당 위치에 파일 혹은 디렉터리가 있다는 것을 의미하지 않는다.