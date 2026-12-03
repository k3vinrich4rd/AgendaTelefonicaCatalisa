# Agenda Telefônica (Catalisa)
> 📘 Repositório de estudo · programa Catalisa · parte do meu caderno: [github.com/k3vinrich4rd](https://github.com/k3vinrich4rd)

## O que pratiquei aqui
- API REST de contatos em camadas: `ContatosController` → `ContatosService` → repositório JPA (`IContatosRepository`)
- Projeto Maven multimódulo: `core` (modelo, DTOs `ContatosRequest`/`ContatosResponse`, repositório) e `course` (a aplicação Spring)
- Validação com `@NotBlank`/`@Valid` e tratamento de erros em `ExceptionHandlerContatosAgenda`

## Stack
- Java 11 · Spring Boot 2.7.2 · Spring Data JPA · PostgreSQL · Lombok · Maven

## Como rodar
Suba o PostgreSQL pelo `docker-compose.yml` (a aplicação aponta para `localhost:5441`, banco `agenda_telefonica`; ver `course/src/main/resources/application.properties`) e rode na raiz (instala o módulo `core` e depois sobe o `course`):
```bash
./mvnw install -DskipTests
./mvnw -f course/pom.xml spring-boot:run
```

## Por onde começar a ler
- [`course/src/main/java/Agenda/Telef/nica/contatosAgenda/controller/ContatosController.java`](course/src/main/java/Agenda/Telef/nica/contatosAgenda/controller/ContatosController.java) — endpoints REST
- [`course/src/main/java/Agenda/Telef/nica/contatosAgenda/service/ContatosService.java`](course/src/main/java/Agenda/Telef/nica/contatosAgenda/service/ContatosService.java) — regras e persistência
- [`course/src/main/java/Agenda/Telef/nica/contatosAgenda/exception/ExceptionHandlerContatosAgenda.java`](course/src/main/java/Agenda/Telef/nica/contatosAgenda/exception/ExceptionHandlerContatosAgenda.java) — tratamento de exceções

## O que eu faria diferente hoje
- Separar melhor os módulos (domínio sem dependência de Spring) e cobrir o `service` com Mockito; hoje há só um teste de contexto.
- Usar DTOs com `record` e não expor a entidade JPA direto na API.
