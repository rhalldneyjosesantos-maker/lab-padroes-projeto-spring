# Explorando Padrões de Projetos na Prática com Java


Repositório com as implementações dos padrões de projeto explorados no Lab "Explorando Padrões de Projetos na Prática com Java". Especificamente, este projeto explorou alguns padrões usando o Spring Framework, são eles:
- Singleton
- Strategy/Repository
- Facade

## Padrões de projeto aplicados

- **Singleton**: os beans gerenciados pelo Spring (`@RestController`, `@Service` e `@Repository`) são instâncias únicas no contexto da aplicação.
- **Strategy**: `ClienteService` define o contrato da regra de negócio e `ClienteServiceImpl` implementa a estratégia; o `ClienteRepository` (Spring Data JPA) abstrai a estratégia de persistência e o `ViaCepService` (Feign Client) abstrai a integração com a API do ViaCEP.
- **Facade**: o `ClienteRestController` expõe uma interface simples e coesa (a API REST) que abstrai a complexidade das integrações com o banco de dados H2 e com a API do ViaCEP.

## Como executar

Pré-requisitos: Java 11 e Maven (o projeto inclui o wrapper `mvnw`).

```bash
./mvnw spring-boot:run
```

A aplicação sobe em `http://localhost:8080`. A documentação interativa da API (Swagger UI) fica disponível em `http://localhost:8080/swagger-ui.html`.

## Endpoints

| Método | Endpoint | Descrição |
| ------ | -------- | ---------- |
| GET | `/clientes` | Lista todos os clientes |
| GET | `/clientes/{id}` | Busca um cliente por ID |
| POST | `/clientes` | Insere um novo cliente (o endereço é completado via ViaCEP a partir do CEP) |
| PUT | `/clientes/{id}` | Atualiza um cliente |
| DELETE | `/clientes/{id}` | Remove um cliente |

## Sobre este fork

Fork do laboratório oficial da DIO, realizado como entrega do Desafio de Projeto "Design Patterns com Java: Dos Clássicos (GoF) ao Spring Framework", do bootcamp Itaú - Java com Inteligência Artificial. A documentação acima foi ampliada para registrar os padrões estudados e como executar e testar a API.
