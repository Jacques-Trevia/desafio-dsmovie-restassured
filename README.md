# Desafio DevSuperior - DSMovie com RestAssured

[![Java](https://img.shields.io/badge/Java-17-blue.svg)](https://openjdk.org/projects/jdk/17/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.7.x-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![JUnit](https://img.shields.io/badge/JUnit-5-green.svg)](https://junit.org/junit5/)
[![MockMvc](https://img.shields.io/badge/MockMvc-Spring%20Test-red.svg)](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/test/web/servlet/MockMvc.html)
[![RestAssured](https://img.shields.io/badge/RestAssured-5.x-blue.svg)](https://rest-assured.io/)
[![NPM](https://img.shields.io/npm/l/react)](https://github.com/Jacques-Trevia/desafio-dsmovie-restassured/blob/main/LICENSE)

## 📖 Sobre o Projeto

Este repositório contém a resolução de um **desafio avançado** do curso **Java Spring Expert** da DevSuperior, focado em **testes de API** (Application Programming Interface) utilizando duas abordagens complementares:

- **MockMvc (Spring Test Framework)**: Testes de camada web que simulam requisições HTTP sem levantar o servidor
- **RestAssured**: Biblioteca para testes end-to-end de APIs REST, validando requisições e respostas reais

O projeto **DSMovie** (mesma base do desafio anterior) serve como plataforma para implementar uma suíte de testes completa, garantindo que os endpoints estejam funcionando conforme esperado, com validação de status HTTP, headers, corpo da resposta e schemas JSON.

## 🎯 Objetivo do Desafio

Aprender na prática como:
- Implementar **testes de controller** com `MockMvc` (testes integrados sem servidor)
- Implementar **testes de API** com `RestAssured` (testes end-to-end com servidor real)
- Validar **status codes**, **headers**, **corpo da resposta** e **schemas JSON**
- Organizar testes em camadas: controllers, serviços, repositórios
- Configurar **perfis de teste** para isolar o ambiente de desenvolvimento
- Gerar **relatórios de testes** e integrar ao pipeline de CI/CD

## ✨ Funcionalidades Testadas

### Endpoints da API DSMovie

| Método | Endpoint | Descrição | Testes Implementados |
|--------|----------|-----------|---------------------|
| GET | `/movies` | Listagem paginada de filmes | ✅ Paginação, ordenação, parâmetros |
| GET | `/movies/{id}` | Buscar filme por ID | ✅ Sucesso, ID inexistente |
| POST | `/scores` | Avaliar um filme | ✅ Sucesso, validações, filme inexistente |

## 🚀 Tecnologias Utilizadas

- **Java 17**: Linguagem de programação.
- **Spring Boot 2.7.x**: Framework principal.
- **Spring Test**: Framework de testes do Spring.
- **MockMvc**: Testes de camada web (servidor simulado).
- **RestAssured**: Testes de API end-to-end (servidor real).
- **JUnit 5**: Framework de testes unitários.
- **Hamcrest**: Matchers para assertions fluentes.
- **JsonPath**: Validação de respostas JSON.
- **Maven**: Gerenciador de dependências e build.
- **H2 Database**: Banco de dados em memória para testes.

## 📁 Estrutura do Projeto
```
dsmovie-restassured/
├── dsmovie-projeto-base/ # Projeto base DSMovie
│ ├── src/
│ │ ├── main/ # Código fonte da API
│ │ └── test/ # Testes com MockMvc
│ └── pom.xml
└── dsmovie-restassured/ # Testes com RestAssured
├── src/
│ └── test/ # Testes end-to-end
│ ├── java/.../ra/ # Classes de teste RestAssured
│ └── resources/
└── pom.xml
```

## 🧪 Abordagens de Teste Comparadas

### 1. MockMvc (Teste de Controller Integrado)

**Características:**
- Não levanta o servidor (mais rápido)
- Simula requisições HTTP
- Ideal para testar controllers isoladamente
- Permite mockar serviços inferiores

**Exemplo de Teste com MockMvc:**

```
@SpringBootTest
@AutoConfigureMockMvc
public class MovieControllerMockMvcTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @Test
    void findMovieById_ShouldReturnMovie_WhenIdExists() throws Exception {
        mockMvc.perform(get("/movies/1"))
               .andExpect(status().isOk())
               .andExpect(jsonPath("$.id").value(1))
               .andExpect(jsonPath("$.title").value("The Witcher"));
    }
    
    @Test
    void findMovieById_ShouldReturnNotFound_WhenIdDoesNotExist() throws Exception {
        mockMvc.perform(get("/movies/999"))
               .andExpect(status().isNotFound());
    }
}
```

2. RestAssured (Teste End-to-End)
Características:
```
Levanta o servidor real (mais lento)

Testa a API completamente (rede, serialização, etc.)

Ideal para testes de integração e contrato

Suporte nativo a validação de JSON/XML
```

Exemplo de Teste com RestAssured:

```
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
public class MovieControllerRATest {
    
    @LocalServerPort
    private int port;
    
    @BeforeEach
    void setUp() {
        RestAssured.port = port;
        RestAssured.basePath = "/movies";
    }
    
    @Test
    void findMovieById_ShouldReturnMovie_WhenIdExists() {
        given()
            .accept(ContentType.JSON)
        .when()
            .get("/1")
        .then()
            .statusCode(HttpStatus.OK.value())
            .body("id", equalTo(1))
            .body("title", equalTo("The Witcher"));
    }
    
    @Test
    void saveScore_ShouldUpdateMovieScore_WhenValidData() {
        ScoreInsertDTO dto = new ScoreInsertDTO("user@email.com", 1L, 4.0);
        
        given()
            .contentType(ContentType.JSON)
            .body(dto)
        .when()
            .post("/scores")
        .then()
            .statusCode(HttpStatus.OK.value())
            .body("score", equalTo(4.0f));
    }
}
```

## 📊 Comparação MockMvc vs RestAssured

| Aspecto | MockMvc | RestAssured |
|---------|---------|-------------|
| **Servidor** | Simulado (não levanta) | Real (levanta na porta random) |
| **Velocidade** | Muito rápido | Mais lento |
| **Cobertura** | Controller + Service + Repository (parcial) | API completa (incluindo serialização, rede) |
| **Configuração** | Simples com `@AutoConfigureMockMvc` | Requer `@LocalServerPort` |
| **Validação JSON** | `jsonPath()` (Hamcrest) | `body()` + JsonPath |
| **Melhor para** | Testes rápidos de controller | Testes de integração e contrato |


## ▶️ Como Executar os Testes
Pré-requisitos
JDK 17 ou superior

Maven (ou utilizar o wrapper ./mvnw)

Passos
Clone o repositório:

bash
```
git clone https://github.com/Jacques-Trevia/desafio-dsmovie-restassured.git
cd desafio-dsmovie-restassured
```
Execute os testes do projeto base (MockMvc):

bash
```
cd dsmovie-projeto-base
./mvnw clean test
```
Execute os testes RestAssured:

bash
```
cd ../dsmovie-restassured
./mvnw clean test
```

## 📈 Gerando Relatórios de Testes
Ambos os projetos geram relatórios de testes no diretório target/surefire-reports/:

Formato XML: TEST-*.xml (para integração com CI/CD)

Formato TXT: *.txt (para leitura humana)

Formato HTML (com plugin maven-surefire-report):

bash
./mvnw surefire-report:report

## 📚 Aprendizados sobre Testes de API
Este desafio permitiu praticar:

✅ Testes de controller com MockMvc (Spring Test)

✅ Testes end-to-end com RestAssured

✅ Validação de status codes (200, 201, 400, 404, 422)

✅ Validação de corpo de resposta (JSON, campos, valores)

✅ Validação de schemas JSON (estrutura e tipos)

✅ Testes parametrizados (vários cenários)

✅ Organização de testes por camada e por funcionalidade

✅ Uso de perfis (application-test.properties) para isolar ambiente

✅ Integração com Maven para execução e relatórios

## 🎯 Por que Testes de API são Essenciais?

| Benefício | Descrição |
|-----------|-----------|
| **Confiança** | Garantia de que os endpoints funcionam como esperado |
| **Regressão** | Detecta quebras antes de ir para produção |
| **Documentação** | Testes documentam o comportamento esperado |
| **Contrato** | Valida que a API respeita o contrato definido |
| **Automação** | Permite CI/CD e deploys mais seguros |


---

## 📜 Licença

Este projeto é parte do curso da **DevSuperior** e tem propósito educacional.

---

## 👨‍💻 Autor

**Jacques Araujo Trevia Filho**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jacques-trevia)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Jacques-Trevia)
