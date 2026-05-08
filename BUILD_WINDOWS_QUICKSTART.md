# OrcaSlicer Windows 빌드/실행 (Quick)

## 1) 준비물
- Visual Studio 2022 Build Tools (`Desktop development with C++`, MSVC v143, Windows SDK)
- CMake
- Strawberry Perl

## 2) 확인
프로젝트 루트에서:

```bat
cmake --version
where perl
```

`where perl` 첫 경로가 `C:\Strawberry\perl\bin\perl.exe`이면 OK.

## 3) 빌드

```bat
.\build_release_vs2022.bat
```

## 4) 실행

```bat
.\build\OrcaSlicer\orca-slicer.exe
```

## 5) 자주 나는 오류
- `Could NOT find OpenSSL` 또는 `perl` 관련 오류:
  - Strawberry Perl 설치/재설치
  - PATH에 `C:\Strawberry\perl\bin`이 잡히는지 확인
  - Cursor 재시작 후 다시 빌드
