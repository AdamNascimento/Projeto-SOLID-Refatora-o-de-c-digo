# 📚 Projeto Biblioteca - Refatoração com Princípios SOLID

Este projeto tem como objetivo aplicar, na prática, os princípios de **SOLID** em um código legado, realizando sua refatoração para melhorar a organização, manutenção e escalabilidade do sistema.

---

## 🚀 Objetivo

Refatorar um código existente (legado), tornando-o mais limpo, modular e alinhado com boas práticas de desenvolvimento, utilizando os princípios de SOLID.

---

## 🧠 Princípios SOLID Aplicados

### 🔹 S - Single Responsibility Principle (SRP)

Cada classe passou a ter apenas uma responsabilidade, evitando acúmulo de funções e facilitando a manutenção.

### 🔹 O - Open/Closed Principle (OCP)

O código foi estruturado para permitir extensões sem necessidade de modificação direta nas classes existentes.

### 🔹 L - Liskov Substitution Principle (LSP)

As subclasses foram ajustadas para garantir que possam substituir suas classes base sem comprometer o funcionamento do sistema.

### 🔹 I - Interface Segregation Principle (ISP)

Interfaces foram divididas em partes menores e mais específicas, evitando que classes implementem métodos que não utilizam.

### 🔹 D - Dependency Inversion Principle (DIP)

Foram criadas interfaces para desacoplar dependências, permitindo maior flexibilidade e facilidade de testes.

---

## 🔧 Refatorações Realizadas

* Criação de interfaces para repositórios (aplicação do DIP)
* Separação de responsabilidades entre classes (SRP)
* Redução de acoplamento entre componentes
* Melhoria na legibilidade e organização do código
* Estruturação mais adequada para testes e manutenção

---

## 🛠️ Tecnologias Utilizadas

* Java
* Spring Boot
* Maven

---

## 📂 Estrutura do Projeto

* `controller` → Responsável pelas requisições
* `service` → Regras de negócio
* `repository` → Acesso a dados (com interfaces)
* `model` → Entidades do sistema

---

## 💡 Aprendizados

Durante o desenvolvimento deste projeto, foi possível aprofundar o entendimento sobre:

* Arquitetura de software
* Boas práticas de desenvolvimento
* Importância da refatoração em sistemas reais
* Aplicação prática dos princípios SOLID

---

## 📌 Considerações Finais

Este projeto representa um passo importante na evolução como desenvolvedor, focando não apenas em fazer o código funcionar, mas em **como ele é estruturado e mantido ao longo do tempo**.
