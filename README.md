# Desafio Técnico Backend: Gestão de Pessoas e Autenticação (.NET)

## 📌 Introdução
Este desafio tem como objetivo avaliar suas habilidades de arquitetura, modelagem de dados, segurança e organização de código utilizando o ecossistema **.NET (9.0 ou superior)**.

Buscamos entender como você transpõe conceitos de design de software (como DDD e Patterns) para uma implementação prática, além da sua capacidade de lidar com autenticação e o pipeline do ASP.NET Core.

---

## 📖 O Cenário
Você deve desenvolver uma API REST para um sistema de gestão. O domínio principal consiste em:
1.  **Pessoa:** Cadastro de dados básicos (Nome, CPF, Data de Nascimento).
2.  **Contatos:** Uma pessoa pode ter múltiplos meios de contato (E-mail, Telefone).
3.  **Usuário:** Algumas pessoas cadastradas podem ter acesso ao sistema. O Usuário deve estar vinculado a uma Pessoa e possuir credenciais (Login e Senha).

---

## 🛠 Requisitos Funcionais

### 1. Gestão de Pessoas e Contatos
*   CRUD completo de **Pessoas**.
*   Cada pessoa deve ter pelo menos um **Contato** vinculado.
*   Os contatos devem ser gerenciados (Adicionar/Remover) junto ao cadastro da pessoa ou em endpoints específicos.

### 2. Segurança e Usuários
*   Possibilidade de criar um **Usuário** vinculado a uma **Pessoa** existente.
*   O armazenamento de senhas deve utilizar algoritmos de **Hash** seguros. **Nunca salve senhas em texto plano.**
*   Implementar um endpoint de **Login** que receba credenciais e retorne um **Token JWT** válido.

### 3. Middleware Customizado
*   Implementar um **Middleware** que intercepte as requisições e realize um log no console contendo:
    *   O método HTTP e o Path da requisição.
    *   O ID do usuário autenticado (caso o token esteja presente).

---

## 🏗 Requisitos Técnicos e Arquitetura

Espera-se que o projeto siga boas práticas de mercado:

*   **Arquitetura:** Baseada em **DDD (Domain Driven Design)**, com separação clara de responsabilidades (Domain, Application, Infrastructure e WebApi).
*   **Padrões de Projeto:** Implementação obrigatória do fluxo **Controller > Service > Repository**.
*   **Persistência:** Uso do **Entity Framework Core**. Pode utilizar um banco de dados em memória (`InMemory`) ou `SQLite` para facilitar a execução do teste.
*   **Segurança:** Proteção de endpoints via atributo `[Authorize]`, exigindo o Bearer Token.
*   **Documentação:** Swagger configurado e funcional.

---

## 🌟 Diferenciais (Opcional)
*   Uso de **FluentValidation** para validação das entidades/DTOs.
*   Tratamento global de erros (Exception Middleware ou Filter).
*   Testes unitários (Domain e/ou Services).
*   Uso de **AutoMapper** ou similar para conversão de DTOs.

---

## 🚀 Instruções de Entrega

1.  **Não faça Fork deste repositório.**
2.  Crie um repositório **Privado** no seu GitHub pessoal.
3.  Desenvolva a solução no seu repositório.
4.  Ao finalizar, adicione o usuário `gf-nexwise` como colaborador do repositório.
5.  O repositório deve conter um `README.md` próprio com as instruções de como rodar o projeto.

---

## ⚖️ Critérios de Avaliação
*   **Organização do Código:** Clareza, nomes de métodos, variáveis e classes.
*   **Domínio:** Como as entidades e regras de negócio foram modeladas.
*   **Separação de Camadas:** Se a lógica de banco não está vazando para o controller, e vice-versa.
*   **Segurança:** Implementação correta do JWT e proteção de dados sensíveis.
*   **Resiliência:** Tratamento de cenários de erro e validações de input.

---
*Bom desafio! Estamos ansiosos para ver sua solução.*
