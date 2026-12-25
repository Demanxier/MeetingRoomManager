# MeetingRoomManager — API de Salas de Reunião

![Java](https://img.shields.io/badge/Java-11+-007396?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.5-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![H2](https://img.shields.io/badge/Database-H2%20In--Memory-005571?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

API REST em **Spring Boot** com **Spring Data JPA** e banco em memória **H2** para cadastro, consulta, edição e remoção de salas de reunião, incluindo tratamento global de exceções (`GlobalExceptionHandler` e `ResourceNotFoundException`).

## Endpoints (`/api/v1/rooms`)

| Método | Rota | Descrição |
| :--- | :--- | :--- |
| `GET` | `/api/v1/rooms` | Lista todas as salas |
| `GET` | `/api/v1/rooms/{id}` | Busca sala por ID |
| `POST` | `/api/v1/rooms` | Cadastra nova sala |
| `PUT` | `/api/v1/rooms/{id}` | Atualiza dados de uma sala |
| `DELETE` | `/api/v1/rooms/{id}` | Remove uma sala |

## Como rodar localmente

```bash
git clone https://github.com/Demanxier/MeetingRoomManager.git
cd MeetingRoomManager

mvn spring-boot:run
```

A API sobe em `http://localhost:8087/api/v1/rooms` e o console do H2 em `http://localhost:8087/h2-console`.

## Licença

MIT — veja [LICENSE](LICENSE).
