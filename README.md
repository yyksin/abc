# demo

Spring Boot 3.5.14 + Kotlin 2.1.21 + JDK 21 기반 REST API 스타터 프로젝트입니다.

## 기술 스택

| 항목 | 버전 |
|------|------|
| Spring Boot | 3.5.14 |
| Kotlin | 2.1.21 |
| JDK | 21 |

> Kotlin `2.1.12`는 Maven Central에 배포된 버전이 없어, 2.1.x 라인 최신 패치인 `2.1.21`을 사용했습니다.
| Gradle | 8.14.5 |

## 요구 사항

- JDK 21 이상

## 실행

```bash
./gradlew bootRun
```

## 빌드 및 테스트

```bash
./gradlew build
```

## 패키지 구조

```
src/
├── main/
│   ├── kotlin/com/example/demo/
│   └── resources/
└── test/
    └── kotlin/com/example/demo/
```

## 의존성

- `spring-boot-starter-web`
- `spring-boot-starter-validation`
