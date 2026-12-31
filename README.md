# DayDayPlanner

**Personal schedule management web application**

`Java 17` · `Spring Boot 2.7.9` · `JPA` · `MySQL` · `Thymeleaf`

일정과 메모를 쉽게 관리할 수 있는 반응형 웹 서비스입니다. REST 기반 데이터 관리와 AJAX 요청을 활용해 페이지 전체 새로고침 없이 변경 사항을 반영하는 것을 목표로 구현했습니다.

![DayDayPlanner 서비스 화면](https://github.com/dpfmaptm1534/DayDayPlanner/assets/75537734/3ffd45d5-5076-4dba-8fae-426fc9242b1a)

## Key features

- 회원가입, 로그인·로그아웃, 아이디 기억, 비밀번호 변경
- 카카오 간편 로그인 연동(기존 프로젝트의 OAuth2 기반 인증 기능)
- 프로필 이미지 설정 및 일정 CRUD
- AJAX 기반 서버 통신과 반응형 웹 UI

## Architecture

```mermaid
flowchart LR
  UI["Browser · Thymeleaf / JavaScript"] --> API["Spring Boot · Web layer"]
  API --> Data["JPA data access"]
  Data --> DB[("MySQL")]
  UI --> Auth["Kakao login integration"]
```


## Engineering focus

- REST 기반 웹 서비스의 요청·응답 및 데이터 저장 흐름을 구현했습니다.
- JPA와 관계형 데이터베이스를 사용하는 화면·서버 기능을 연결했습니다.
- 사용자 프로필과 일정 관리를 하나의 서비스에서 제공했습니다.

## Local development

이 프로젝트는 Java 17과 Gradle을 사용합니다. 실행하기 전에 로컬 MySQL 데이터베이스와 프로젝트의 Spring 설정을 확인하고, 카카오 연동 기능에 필요한 값을 구성하세요. 실제 접근 토큰이나 비밀번호를 커밋하지 마세요.

```bash
./gradlew bootRun
```

Windows에서는 `gradlew.bat bootRun`을 사용합니다. 외부 서비스 설정 및 DB 초기화는 사용 환경에 맞게 구성해야 합니다. 현재 환경에서 실행 검증은 수행하지 않았습니다.

## Data model

![ERD](https://github.com/dpfmaptm1534/DayDayPlanner/assets/75537734/7791bbdc-2c0f-46ee-8e4d-815f4ce8afea)

## Technology

Java 17 · Spring Boot 2.7.9 · Gradle · JPA · MySQL · Thymeleaf · HTML/CSS · JavaScript/jQuery · OAuth2 integration · AWS EC2(기존 배포 환경)
