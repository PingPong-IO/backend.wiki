
분류 | 내용
-- | --
언어 | Java 11
프레임워크 | Spring Boot
데이터베이스 | PostgreSQL, Redis
IDE | IntelliJ IDEA, DataGrip
실시간 통신 | Stomp, WebSocket
메시징 큐 | RabbitMQ
클라우드 서비스 | AWS EC2
소스 코드 관리 | GitHub
지속적 통합(CI) | Jenkins
추가 도구 | IntelliJ Space
버전 | Spring Boot(최신), Java 11, Redis(최신), PostgreSQL(최신), RabbitMQ(최신)

<p>api swagger</p><p>빌드도구 gradle</p><p>라이브러리</p><pre><code>dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-data-jdbc'
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    implementation 'org.springframework.boot:spring-boot-starter-thymeleaf'
    implementation 'org.springframework.boot:spring-boot-starter-web'
    implementation 'org.springframework.session:spring-session-core'
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    compileOnly 'org.projectlombok:lombok'
    developmentOnly 'org.springframework.boot:spring-boot-devtools'
    runtimeOnly 'org.postgresql:postgresql'
    annotationProcessor 'org.projectlombok:lombok'
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
    testImplementation 'org.springframework.restdocs:spring-restdocs-mockmvc'
    implementation 'org.springdoc:springdoc-openapi-ui:1.6.15'
    implementation 'org.springframework.boot:spring-boot-starter-websocket'
    implementation 'org.springframework.boot:spring-boot-starter-web'

    implementation 'org.springframework.boot:spring-boot-starter-data-redis'
    implementation 'org.springframework.session:spring-session-data-redis'
}</code></pre>