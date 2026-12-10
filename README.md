# Padrões de projeto com Spring

Implementações dos padrões de projeto do lab "Explorando Padrões de Projetos na Prática com Java", da DIO. O projeto é uma API de clientes, com o endereço completado pela API do ViaCEP a partir do CEP.

Os padrões que o projeto usa são:

- Singleton
- Strategy / Repository
- Facade

## Padrões de projeto aplicados

- **Singleton**: os beans gerenciados pelo Spring (`@RestController`, `@Service` e `@Repository`) são instâncias únicas no contexto da aplicação.
- **Strategy**: `ClienteService` define o contrato da regra de negócio e `ClienteServiceImpl` implementa a estratégia. O `ClienteRepository` (Spring Data JPA) abstrai a estratégia de persistência, e o `ViaCepService` (Feign Client) abstrai a integração com a API do ViaCEP.
- **Facade**: o `ClienteRestController` expõe uma interface simples e coesa (a API REST) que abstrai a complexidade das integrações com o banco de dados H2 e com a API do ViaCEP.

## Como rodar

Precisa de Java 11 e Maven. O projeto já inclui o wrapper `mvnw`.

```bash
./mvnw spring-boot:run
```

A aplicação sobe em `http://localhost:8080`. A documentação interativa da API (Swagger UI) fica em `http://localhost:8080/swagger-ui.html`.

## Endpoints

- `GET /clientes` — lista todos os clientes
- `GET /clientes/{id}` — busca um cliente por ID
- `POST /clientes` — insere um novo cliente (o endereço é completado via ViaCEP a partir do CEP)
- `PUT /clientes/{id}` — atualiza um cliente
- `DELETE /clientes/{id}` — remove um cliente

## Sobre este fork

Fork do laboratório oficial da DIO, feito como entrega do Desafio de Projeto "Design Patterns com Java: Dos Clássicos (GoF) ao Spring Framework", do bootcamp Itaú — Java com Inteligência Artificial.

## O que eu aprendi

Estou aprendendo Java e Spring Boot. Neste lab, vi na prática como os padrões Singleton, Strategy e Facade aparecem em um projeto Spring, e como uma API REST se integra com banco de dados e com uma API externa.
