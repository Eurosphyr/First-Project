# First-Project

Primeiro projeto Spring Boot: consome a API de **books** da
[Open Library](https://openlibrary.org) e imprime os dados de um livro.

## O que é

- Spring Boot 3.3 (Java 22) sem web — `FirstProjectApplication` implementa
  `CommandLineRunner` e roda uma única vez no console.
- Chama `https://openlibrary.org/api/books?bibkeys=ISBN:9780134685991...`
  com `java.net.http.HttpClient` (`ConsumirApi`), recorta o JSON do envelope
  da API com regex e converte em records (`DadosLivros`, `Author`, `Book`,
  `Publisher`, `Subject`, `Cover`) com Jackson (`ConverteDados`).
- Imprime título, autores, páginas, identificadores, classificações,
  editora, data de publicação e assuntos do livro.

## Como rodar

O projeto Maven está no subdiretório aninhado `First-Project/`:

```bash
cd First-Project
./mvnw spring-boot:run
```

## Estrutura

```
First-Project/
├── First-Project/              # o projeto Maven de fato
│   ├── pom.xml
│   └── src/main/java/br/com/cti/First/Project/
│       ├── FirstProjectApplication.java
│       ├── model/              # records de dados + ConverteDados
│       └── service/ConsumirApi.java
└── .idea/                      # configuração do IntelliJ
```

## Observações

- O repositório tem o projeto dentro de um subdiretório homônimo
  (`First-Project/First-Project/`) e o `.idea/` commitado na raiz.