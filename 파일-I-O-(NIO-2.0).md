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
- Paths 클래스는 Path처리를 위한 유틸리티 메서드들의 모음
```
// 동일
Paths.get("url")
FileSystems.getDefault().getPath("url")
```
<img width="610" alt="image" src="https://github.com/mugon-jeong/practical-java/assets/68521263/e3c7081a-748e-45af-89fa-97ce1273a3bd">
<img width="610" alt="image" src="https://github.com/mugon-jeong/practical-java/assets/68521263/2924aaaf-b6d8-4c0e-8df2-8dd35b485e45">

- Path 객체가 절대 경로인지 확인하는 법은 `getRoot`가 `null`인지 확인
- 상대 경로를 절대 경로로 변환시 `normalize()` 호출 필요
- `resolve()` 메서드는 CLI의 cd 명령어와 동일

### `toRealPath`
- 경로 정보에 심볼릭 링크가 포함되어 있고 파라미터로 true를 전달한다면 링크 정보가 아닌 실제 위치값을 해석해서 결과 경로를 리턴. 만일 파라미터로 true를 사용하지 않으면 심볼릭 링크 값 그대로 사용
- Path정보가 상대 경로라면 절대 경로로 변환
- Path 정보가 특수 경로(리던던시)를 포함하고 있다면 이를 일반화 해줌(`normalize()`)
- 실제 파일이 존재하지 않으면 `NoSuchFileException` 발생

# Files 클래스 개요
> 파일들, 디렉터리들 그리고 다른 종류의 파일들을 처리하기 위한 독점적인 static 메서드를 제공하는 클래스

## 파일과 디렉터리 검증
- `Files.exists` 존재시 true
- `Files.notExists` 존재시 false
> 존재 여부 확인 후 파일인지 디렉터리인지 확인
- `Files.isDirectory` 디렉터리이면 true
> 접근 권환
- `Files.isReadable` 일기 여부
- `Files.isWritable` 쓰기 여부
- `Files.isExecutable` 실행 여부
- 'Files.isReqularfile` 시스템적으로 특별하게 인식되는 자원 여부

## 파일과 디렉터리 복사
> `Files.copy` 메서드를 이용하여 소스 경로와 타깃 경로를 파라미터로 지정하고 옵션을 추가
- 파일 복사 옵션
  - `ATOMIC_MOVE` 파일을 다른 곳으로 이동할 때 정합성을 보장, 복사시 사용x
  - `COPY_ATTRIVUTES` 파일의 속성까지 함께 복사
  - `REPLACE_EXISTING` 대상 파일이 존재하면 덮어쓴다.
- 파일 이동시엔 복사 `copy()` 대신 `move()`를 사용하면 된다.

## 파일과 디렉터리 삭제
- `delete`
- `deleteIfExists`

## 파일 속성 정보 확인
- `Files.readAttributes`
- 두번째 파라미터로 `BasicFileAttributes`를 상속받아 구현한 클래스를 요구
- `DosFileAttributes` 마이크로소프트 운영체제에 특화된 파일 속성 정보
- `PosixFileAttributes` 유닉스/리눅스 계열 운영체제에 특화된 파일 속성 정보

# 파일 생성, 쓰기, 읽기