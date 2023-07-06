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
## 파일 열기 옵션
- `StandardOpenOptions`

<img width="610" alt="image" src="https://github.com/mugon-jeong/practical-java/assets/68521263/484c3d39-d629-4647-860a-e0df4b705073">
<img width="610" alt="image" src="https://github.com/mugon-jeong/practical-java/assets/68521263/555ef307-705d-4094-a1bc-e12297818c80">

- `readAllBytes(Path)` 파일의 모든 데이터를 바이트 배열로 읽어서 리턴, 파일 전체 데이터를 한번에 처리할때 사용
- `readAllLines(Path, Charset)` 파일의 모든 라인을 한번에 읽어서 리턴
  - 하나의 라인은 하나의 String 객체로 읽어 들이고, 각각의 String 객체를 List 배열에 추가해서 리턴
  - 두번째 파라미터로 인코딩할 캐릭터셋을 지정
- `write(Path, byte[], OpenOption...)` 전달받은 바이트 배열을 파일에 저장
- `write(Path, Iterable<? extends CharSequence>, OpenOption...)`
  - List<String> 객체를 파라미터로 전달하면 String을 하나의 라인으로 조합해서 파일에 저장

## 버퍼 입출력 이용
> 바이트 배열이나 캐릭터 배열을 이용해서 해당 배열의 크기만큼 파일의 데이터를 읽고 쓰는데 사용
- `newBufferedReader(Path)` Path 경로에 있는 파일을 열어서 읽기 위한 BufferedReader 객체 리턴
- `newBufferedWriter(Path, OpenOption)` Path 경로에 있느 파일을 열거나 생성해서 저장하기 위한 객체 리턴
> Path -> Files -> BufferedReader

## 채널과 바이트 버퍼
- `newByteChannel(Path, OpenOption)` 주어진 경로를 따라 파일을 읽거나 쓸 수 있는 `SeekableByteChannel` 객체 리턴

<img width="611" alt="image" src="https://github.com/mugon-jeong/practical-java/assets/68521263/c772aa85-5981-4faf-807c-b0e4bb154a71">

## 일반 파일과 임시 파일 생성
- `createTempDirectory(Path, String, FileAttribute<?>)`
  - 운영체제의 임시 디렉터리 하위에 디렉터리 생성
  - FileAttribute attrs 파라미터는 생략 가능
  - String prefix 임시 디렉터리 생성할때 디렉터리 앞에 붙일 이름 (랜덤값은 null)
- `createTempFile(Path, String, String, FileAttribute<?>)`

# 디렉터리 처리
## 디렉터리 생성
- `createDirectory` 특정한 디렉터리 하위에 하나의 디렉터리 생성
- `createDirectories` 특정한 디렉터리 하위에 여러 단계의 디렉터리를 생성
### 생성 절차
1. 생성할 디렉터리의 경로 정보인 Path 객체 생성
2. Path객체의 경로 정보 중 상위 디렉터리 정보 조회하여 상위 디렉터리 존재 확인
3. 존재하지 않는다면 `createDirectories` 메서드로 생성
4. Path 객체 정보 기반으로 `createDirectory` 메서드로 생성

## 디렉터리 목록 조회
- `Files.newDirectoryStream(path)` 통해 `DirectoryStream<Path>` 컬렉션 리턴

## 목록 필터링
- `Files.newDirectoryStream(path, String glob)`
- 두번째 파라미터를 통해 필터링 가능
<img width="612" alt="image" src="https://github.com/mugon-jeong/practical-java/assets/68521263/9a28c795-d325-4e7e-97d0-830a2da0daba">
- `Files.newDirectoryStream(path, DirectoryStream.Filter<? super Path> filter)`

# 파일트리
## walkFileTree 메서드 
<img width="619" alt="image" src="https://github.com/mugon-jeong/practical-java/assets/68521263/194a7f32-9c53-4da4-a095-d0cd042602c1">

- `walk(Path start, FileVisitOption... options)`
  - 파일 트리에 대한 처리르 할 수 있는 스트림 객체 리턴
- `walt(Path start, int maxDepth, FileVisitOption... options)`
  - 처리할 파일 트리의 깊이를 제한
- `walkFileTree(Path start, FileVisitor<? super Path> visitor)`
  - 특정 경로를 기준으로 파일 트리 작업 호출
- `walkFileTree(Path start, Set<FileVisitOption> options, int maxDepth, FileVisitor<? super Path> visitor)`
  - 방문할 파일 트리에 대한 옵션과 트리의 깊이를 지정

- 파일 트리 작업 제어
<img width="625" alt="image" src="https://github.com/mugon-jeong/practical-java/assets/68521263/54ddd874-13ee-4805-9700-00487fd83f5f">

# 디렉터리 변경 감지
## 작업 순서
1. 파일 시스템의 변경을 모니터링할 `WatchService` 객체 생성
2. 생성한 `WatchService` 객체에 모니터링하고자 하는 디렉터리 경로를 등록 (여러개의 경로 등록 가능)
3. 디렉터리를 등록할 때 어떤 변경을 감지할 것인지 명시
4. 변경된 이벤트를 받을 수 있는 프로그램을 작성
5. `Watcher` 큐에서 받은 키를 읽고 이 키에 해당하는 파일 명을 확인
6. 파일 관련 처리를 수행

<img width="611" alt="image" src="https://github.com/mugon-jeong/practical-java/assets/68521263/ad9891c2-d0be-4275-bce2-d8da8e94ce68">

