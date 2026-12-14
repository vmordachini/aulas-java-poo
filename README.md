# Object-Oriented Programming in Java · Aulas de POO com Java

![Java](https://img.shields.io/badge/Java-23-blue.svg) ![Maven](https://img.shields.io/badge/Maven-red.svg)

[English](#english) · [Português](#português)

## English

Examples, exercises and small projects from my object-oriented programming classes in Java (SENAI). Each package is one class or one concept, so the repo works as study and reference material.

### Topics

| Package | Concepts | Examples |
| :--- | :--- | :--- |
| `aula01_introducaoPOO` | Classes, objects, attributes, methods, constructors | `concessionaria` (car objects), `gerenciamento_de_alunos` (register students and check if they passed) |
| `aula02_colecoes` | `ArrayList` and other collections | `gerenciador_de_tarefas` (interactive to-do list) |
| `aula03_encapsulamento` | Access modifiers, getters and setters | `conta_bancaria_com_operacoes_simples` (bank account with protected balance) |
| `aula04_heranca` | Inheritance | `sistema_de_funcionarios` (`Professor` extends `Funcionario`), `controle_de_estoque` (`Alimento` and `Eletronico` extend `Produto`) |
| `aula05_polimorfismo` | Overriding and overloading | `sistema_de_relatorios` (`PDF`, `CSV`, `JSON` reports), `calculadora` (overloaded `somar`) |
| `aula06_abstracao` | Abstract classes and interfaces | `classe_abstrata/animal`, `exemplo_interface/aparelho_eletronico` |
| `aula07_mvc` | Model-View-Controller | `crud_usuario` (users with DAO, controller and view layers) |
| `aula08_projeto_mqtt_mysql_websocket` | Integration project | Access control system: reads RFID data from an MQTT topic, notifies a teacher panel over WebSocket when a student is late, stores data in JSON files and MySQL |

### Libraries

Maven, Gson (JSON), MySQL Connector/J, Eclipse Paho (MQTT), Jetty (WebSocket).

### Usage

```bash
git clone https://github.com/vmordachini/aulas-java-poo.git
```

Open the project in your IDE (IntelliJ, Eclipse, etc.). Each `com.senai.aulaXX` package has one or more `Main.java` classes that run on their own. Most examples are interactive and run in the console.

## Português

Exemplos, exercícios e pequenos projetos das aulas de Programação Orientada a Objetos em Java (SENAI). Cada pacote é uma aula ou um conceito, então o repositório serve como material de estudo e consulta.

### Tópicos

| Pacote | Conceitos | Exemplos |
| :--- | :--- | :--- |
| `aula01_introducaoPOO` | Classes, objetos, atributos, métodos, construtores | `concessionaria` (objetos `Carro`), `gerenciamento_de_alunos` (cadastro de alunos e verificação de aprovação) |
| `aula02_colecoes` | `ArrayList` e outras coleções | `gerenciador_de_tarefas` (lista de tarefas interativa) |
| `aula03_encapsulamento` | Modificadores de acesso, getters e setters | `conta_bancaria_com_operacoes_simples` (conta com saldo protegido) |
| `aula04_heranca` | Herança | `sistema_de_funcionarios` (`Professor` herda de `Funcionario`), `controle_de_estoque` (`Alimento` e `Eletronico` herdam de `Produto`) |
| `aula05_polimorfismo` | Sobrescrita e sobrecarga | `sistema_de_relatorios` (relatórios `PDF`, `CSV`, `JSON`), `calculadora` (vários métodos `somar`) |
| `aula06_abstracao` | Classes abstratas e interfaces | `classe_abstrata/animal`, `exemplo_interface/aparelho_eletronico` |
| `aula07_mvc` | Model-View-Controller | `crud_usuario` (usuários com camadas DAO, controller e view) |
| `aula08_projeto_mqtt_mysql_websocket` | Projeto de integração | Sistema de controle de acesso: lê dados de RFID de um tópico MQTT, avisa o painel do professor via WebSocket quando um aluno se atrasa, guarda os dados em JSON e MySQL |

### Bibliotecas

Maven, Gson (JSON), MySQL Connector/J, Eclipse Paho (MQTT), Jetty (WebSocket).

### Como usar

```bash
git clone https://github.com/vmordachini/aulas-java-poo.git
```

Abra o projeto na sua IDE (IntelliJ, Eclipse etc.). Cada pacote `com.senai.aulaXX` tem uma ou mais classes `Main.java` que rodam sozinhas. A maioria dos exemplos é interativa e roda no console.
