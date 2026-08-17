<html>
<body>
<!--StartFragment--><h1>기술 스택</h1>

구분 | 사용 기술
-- | --
Language | Java 21
Framework | Spring Boot 4.1.0
Build Tool / Execution | Gradle / Gradle Wrapper
Database | MySQL
Document | Spring REST Docs / Swagger
Test | JUnit 5 / AssertJ


<h2>1. Language</h2>
<p>Java 25 역시 LTS 버전이지만, 현재 팀의 사용 경험과 라이브러리 호환성 및 레퍼런스 축적 정도를 고려하여 Java 21을 선택한다.</p>
<p>단순히 가장 최신인 버전을 사용하는 것보다 다음 조건을 균형 있게 고려했다.</p>
<ul>
<li>팀원의 숙련도</li>
<li>라이브러리 호환성</li>
<li>문제 해결 자료의 양</li>
<li>개발환경 구성 비용</li>
<li>프로젝트 기간 내 활용 가능성</li>
</ul>
<p>따라서 Java 21은 안정성과 최신 기능, 팀 생산성 사이에서 가장 적절한 선택이라고 판단했다.</p>
<h2>2. Framework</h2>
<p>Spring Boot 4.1.0은 Java 21과 호환되는 정식 버전이며 Spring Framework 7을 기반으로 한다.</p>
<p>신규 프로젝트이므로 기존 버전과의 하위 호환성을 고려할 필요가 없고, 처음부터 최신 Spring 생태계를 적용하여 향후 메이저 버전 마이그레이션 비용을 줄일 수 있다.</p>
<p><strong>트레이드오프</strong></p>
<ul>
<li>Spring Boot 4.1.0은 Spring Boot 3.x보다 레퍼런스와 서드파티 라이브러리의 호환 사례가 적다.</li>
<li>이를 보완하기 위해 공식 문서를 우선 참고하고, 라이브러리 도입 전 Spring Boot 4 지원 여부를 확인한다. 또한 Gradle Wrapper와 Java Toolchain으로 환경을 고정하고 CI에서 전체 빌드와 테스트를 수행한다.</li>
</ul>
<h2>3. Build Tool</h2>
<p>Gradle은 Spring Boot와의 연동이 편리하고, 의존성 관리와 빌드 설정을 간결하게 구성할 수 있다.</p>
<p>Gradle Wrapper를 저장소에 포함하면 팀원이 Gradle을 별도로 설치하지 않아도 동일한 버전으로 빌드와 테스트를 실행할 수 있다. 이를 통해 IntelliJ와 개인 개발환경에 대한 의존성을 줄이고, 로컬과 CI 환경에서 일관된 빌드를 보장할 수 있다.</p>
<p>따라서 Spring Boot와의 호환성 및 빌드환경 재현성을 고려해 Gradle을 선택한다.</p>
<h2>4. Database</h2>
<h3>MySQL</h3>
<p>관계형 데이터베이스로 MySQL을 선택한다.</p>
<p>MySQL은 학습 자료와 Spring Data JPA 연동 사례가 풍부하여 프로젝트 경험이 적은 팀원도 비교적 쉽게 학습하고 문제를 해결할 수 있다. 또한 팀 내 사용 경험과 지식을 공유해 초기 학습 비용을 줄일 수 있다.</p>
<p>트랜잭션과 외래 키를 지원하여 데이터의 정합성을 관리할 수 있으며, AWS RDS 등 클라우드 환경에서도 쉽게 운영할 수 있다.</p>
<p>따라서 팀의 학습 난이도, 프로젝트 기간, 레퍼런스 접근성과 운영 편의성을 고려해 MySQL을 선택한다.</p>
<h2>5. Document</h2>
<h3>Spring REST Docs</h3>
<p>테스트를 통과한 요청과 응답을 기반으로 문서를 생성하므로 실제 API와 문서의 불일치를 줄일 수 있다.</p>
<ul>
<li>테스트 기반으로 문서의 신뢰성 보장</li>
<li>프로덕션 코드에 문서화 어노테이션이 침투하지 않음</li>
<li>주요 API의 상세 명세와 예외 상황 문서화에 적합</li>
</ul>
<h3>Swagger</h3>
<p>API 명세를 웹 화면에서 빠르게 확인하고 직접 호출할 수 있어 클라이언트와의 협업에 활용한다.</p>
<ul>
<li>API 목록을 자동으로 제공</li>
<li>요청과 응답 구조를 빠르게 확인</li>
<li>문서 화면에서 API 호출 가능</li>
<li>개발 중 변경사항을 공유하기 편리</li>
</ul>
<h3>활용 방식</h3>
<p>두 도구의 역할을 다음과 같이 구분한다.</p>
<ul>
<li>Swagger: 개발 중 API 탐색과 간단한 호출</li>
<li>Spring REST Docs: 검증된 공식 API 명세</li>
<li>테스트: 두 문서와 실제 API의 일치 여부 보장</li>
</ul>
<h2>6. Test</h2>
<p>테스트 도구로 JUnit 5와 AssertJ를 사용한다.</p>
<p>JUnit 5는 Spring Boot의 기본 테스트 프레임워크로 단위 테스트와 통합 테스트를 작성하고 실행하는 데 사용한다. 테스트 생명주기와 다양한 테스트 구성을 지원한다.</p>
<p>AssertJ는 메서드 체이닝 방식의 직관적인 검증문을 제공한다. 이를 통해 테스트의 의도와 실패 원인을 명확하게 표현할 수 있다.</p>
<p>따라서 Spring Boot와의 호환성, 테스트 코드의 가독성을 고려해 JUnit 5와 AssertJ를 선택한다.</p>
<!-- notionvc: d9b753ed-e7b4-4c2c-92e7-b681c0845330 --><!--EndFragment-->
</body>
</html>