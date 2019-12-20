> 본 문서는 Spring Rest Docs + @SpringBootTest + WebTestClient 버전의 예제로 설명

### 참고자료

- [https://docs.spring.io/spring-restdocs/docs/2.0.4.RELEASE/reference/html5/](https://docs.spring.io/spring-restdocs/docs/2.0.4.RELEASE/reference/html5/) **★**
- [https://docs.spring.io/spring/docs/current/spring-framework-reference/pdf/testing-webtestclient.pdf](https://docs.spring.io/spring/docs/current/spring-framework-reference/pdf/testing-webtestclient.pdf) ★
- [http://woowabros.github.io/experience/2018/12/28/spring-rest-docs.html](http://woowabros.github.io/experience/2018/12/28/spring-rest-docs.html) ★
- [https://cheese10yun.github.io/spring-rest-docs/](https://cheese10yun.github.io/spring-rest-docs/)
- [https://jojoldu.tistory.com/294](https://jojoldu.tistory.com/294)

### Rest Docs 도입 배경

- [https://boorownie.github.io/2019-11-27/atdd_spring_boot](https://boorownie.github.io/2019-11-27/atdd_spring_boot)
- [https://boorownie.github.io/2019-11-27/agail_and_atdd](https://boorownie.github.io/2019-11-27/agail_and_atdd)
- 세부 기능 구현에 앞서, Rest Docs를 이용해 전체적인 API를 먼저 만듬으로써 큰 흐름을 이해하고, 프론트와 병행 개발도 가능하게 해보자.

# 과정

### `build.gradle`에 Configuration 추가
- Spring Boot라면 버전 생략 가능
- `testCompile 'org.springframework.restdocs:spring-restdocs-mockmvc:{project-version}'` 부분 사용하는 테스트 객체에 맞게 변경 (MockMvc, WebTestClient, REST Assured)
- 아래는 필요한 의존성. (test 디렉토리가 아닌, 별도로 생성한 acceptanceTest라는 디렉토리에서 구현중이라서 acceptanceTestImplementation으로 되어있음)

![Spring%20Rest%20Docs%20API/Untitled.png](https://i.imgur.com/Bo7wBnS.png)

![Spring%20Rest%20Docs%20API/Untitled%201.png](https://i.imgur.com/CQPUwiJ.png)

### `build.gradle`에 bootJar 추가

![Spring%20Rest%20Docs%20API/Untitled%202.png](https://i.imgur.com/KHJdER7.png)

#### JUnit 5 기준

![Spring%20Rest%20Docs%20API/Untitled%203.png](https://i.imgur.com/GmlWfTA.png)

![Spring%20Rest%20Docs%20API/Untitled%204.png](https://i.imgur.com/NnHbHIQ.png)

### API에 맞게 테스트 작성 (ArticeController 예제)
- docs처럼 `bindToApplicationContext()`가 아닌 `bindToServer()`를 이용해 webtestclient를 초기화해야 spring mvc의 bean 인식 가능
- `responseFields`안에 필드 명시하는 방법들
  - `fieldWithPath` : 기본적으로 필드 명시
  - `subsectionWithPath` : 깊이 들어가지않고 high-level로 표현가능. 보통 dto같은 직접만든 객체 표현할때 유용
  - `fieldWithPath("exampleField").description("Text").optional()` : 값이 null이거나 없을수도있으면 optional() 등..
  - 다양한 방법이 있다. [docs 해당 부분](https://docs.spring.io/spring-restdocs/docs/2.0.4.RELEASE/reference/html5/#documenting-your-api-request-response-payloads-subsections) 참고

![Spring%20Rest%20Docs%20API/Untitled%205.png](https://i.imgur.com/ItF68HR.png)

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@ExtendWith({RestDocumentationExtension.class, SpringExtension.class})
@AutoConfigureRestDocs(uriScheme = "https", uriHost = "docs.api.com")
public class ArticleControllerTest {

    private WebTestClient webTestClient;

//    @BeforeEach
//    public void setUp(ApplicationContext applicationContext, RestDocumentationContextProvider restDocumentation) {
//        this.webTestClient = WebTestClient.bindToApplicationContext(applicationContext)
//                .configureClient()
//                .filter(documentationConfiguration(restDocumentation))
//                .build();
//    }

    @BeforeEach
    public void setUp(RestDocumentationContextProvider restDocumentation) {
        webTestClient = WebTestClient.bindToServer()
                .baseUrl("http://localhost:8080")
                .filter(documentationConfiguration(restDocumentation))
                .build();
    }

    @Test
    void example() {
        this.webTestClient.get().uri("/").accept(MediaType.APPLICATION_JSON)
                .exchange().expectStatus().isOk().expectBody()
                .consumeWith(document("index",
                        responseFields(
                                fieldWithPath("title").description("this is title."),
                                fieldWithPath("contents").description("this is contents."))));
    }
}
```

```java
@RestController
public class ArticleController {
    @GetMapping("/")
    public ArticleDto test() {
        ArticleDto articleDto = new ArticleDto("ex-title", "ex-contents");
        return articleDto;
    }
}
```

```java
public class ArticleDto {
    private String title;
    private String contents;

    public ArticleDto() {
    }

    public ArticleDto(String title, String contents) {
        this.title = title;
        this.contents = contents;
    }

    // 생략
}
```

### `src/docs/asciidoc/api-docs.adoc` 위치로 문서 작성

![Spring%20Rest%20Docs%20API/Untitled%206.png](https://i.imgur.com/lBYFQpN.png)

### 테스트를 돌리면 `build/generated-snippets`에서 생성된 스니펫 확인 가능

![Spring%20Rest%20Docs%20API/Untitled%207.png](https://i.imgur.com/C8aBBNG.png)

### `build.gradle`의 bootJar을 실행시키면 `build/asciidoc/html5` (build.gradle에서 우리가 설정한 경로) 에서 생성된 HTML파일 확인가능

![Spring%20Rest%20Docs%20API/Untitled%208.png](https://i.imgur.com/NsqNn9N.png)

![Spring%20Rest%20Docs%20API/Untitled%209.png](https://i.imgur.com/W7t39H8.png)