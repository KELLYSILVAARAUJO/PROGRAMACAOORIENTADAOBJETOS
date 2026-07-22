
# Sistema de Gerenciamento de Biblioteca Digital — Orientação a Objetos em Java

[![Java](https://img.shields.io/badge/Java-JDK%2017%2B-007396?style=flat&logo=java&logoColor=white)](https://www.oracle.com/java/)
[![Eclipse](https://img.shields.io/badge/IDE-Eclipse-2C2255?style=flat&logo=eclipse-ide&logoColor=white)](https://www.eclipse.org/)
[![Database](https://img.shields.io/badge/Database-MySQL-4479A1?style=flat&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Architecture](https://img.shields.io/badge/Architecture-MVC%20%2F%20DAO-orange?style=flat)](#arquitetura-e-padroes-de-projeto)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## 📋 Visão Geral

Este projeto consiste em um **Sistema de Gerenciamento de Biblioteca**, desenvolvido em linguagem **Java**, com o objetivo de demonstrar a aplicação prática e a consolidação dos paradigmas da **Programação Orientada a Objetos (POO)** e a integração com banco de dados relacional via padrão **DAO (Data Access Object)**.

O sistema permite a gestão eficiente do acervo bibliográfico, o cadastro e diferenciação das categorias de usuários (Alunos e Professores), o controle de empréstimos e a movimentação contínua de exemplares com persistência de dados.

---

## 🏛️ Arquitetura e Padrões de Projeto

A estrutura da aplicação foi projetada seguindo boas práticas de engenharia de software e separação clara de responsabilidades:

projetofinaljava/
├── src/
│   └── oo/
│       ├── Aluno.java               # Especialização da classe Usuario (Herança)
│       ├── Professor.java           # Especialização da classe Usuario (Herança)
│       ├── Usuario.java             # Classe abstrata/base para atores do sistema
│       ├── Livro.java               # Entidade representando a obra bibliográfica
│       ├── Emprestimo.java          # Entidade de domínio / Regra de associação
│       ├── Biblioteca.java          # Centralizadora de serviços e regras de negócio
│       ├── TesteOO.java             # Classe principal para execução e testes (CLI)
│       └── database/
│           ├── ConnectionFactory.java # Padrão Factory Method para conexões JDBC
│           └── LivroDAO.java          # Data Access Object para isolamento do CRUD
├── .classpath
├── .project
└── README.md

### Padrões Aplicados:
* **DAO (Data Access Object):** Encapsula o acesso à camada de persistência ('LivroDAO'), isolando a regra de negócio da lógica de manipulação SQL.
* **Factory Method:** Abstrai a criação e gestão de conexões com o banco de dados na classe `ConnectionFactory`.

---

## 🎯 Conceitos de POO Demonstrados

1. **Abstração & Encapsulamento:**
   * Atributos das classes são protegidos por modificadores de acesso ('private'/'protected'), garantindo a integridade do estado do objeto.
   * Acesso e modificações são controlados estritamente via métodos seletores e modificadores (*getters* e *setters*).

2. **Herança & Polimorfismo:**
   * A classe base 'Usuario' define o comportamento genérico dos membros da biblioteca.
   * As subclasses 'Aluno' e 'Professor' herdam os atributos e comportamentos comuns, especializando regras específicas (como prazos e limites de empréstimo distintos).

3. **Associação e Agregação:**
   * 'Emprestimo' vincula um objeto do tipo `Usuario` a um objeto do tipo 'Livro', registrando datas, status de devolução e regras de renovação.
   * 'Biblioteca' gerencia coleções de livros e usuários como um agregado do sistema.

4. **Persistência Relacional (JDBC & DAO):**
   * Mapeamento objeto-relacional básico (DAO) garantindo operações de CRUD (*Create, Read, Update, Delete*) de forma desacoplada.

---

## 📄 Documentação Técnica e Diagramas

O projeto conta com documentação completa em modelos UML e relatórios de especificação técnica disponíveis no diretório do repositório:

* 📐 **Diagrama de Casos de Uso:** Mapeamento dos atores (`Aluno`, `Professor`) e das funcionalidades do sistema.
* 🧩 **Diagrama de Classes UML:** Estrutura das entidades, relacionamentos e hierarquia de herança.
* 📝 **Relatório Técnico do Projeto:** Detalhamento arquitetural, decisões de design e especificações técnicas.

---

## 🛠️ Tecnologias e Ferramentas

* **Linguagem:** Java (JDK 17+)
* **Ambiente de Desenvolvimento:** Eclipse IDE
* **Banco de Dados:** MySQL
* **Driver JDBC:** MySQL Connector/J
* **Modelagem:** UML (Diagramas de Caso de Uso e de Classes)

---

## 🚀 Como Executar o Projeto

### Pré-requisitos
* **Java Development Kit (JDK 17+)** instalado.
* **MySQL Server** ativo.
* IDE de sua preferência (Eclipse, IntelliJ IDEA, VS Code).

### Passos para Execução

1. **Clonar o Repositório:**
   ```bash
   git clone [https://github.com/seu-usuario/projetofinaljava.git](https://github.com/seu-usuario/projetofinaljava.git)
   cd projetofinaljava
Configurar o Banco de Dados:

Crie o banco de dados MySQL e execute as instruções de tabela necessárias.

Atualize os parâmetros de conexão (URL, Usuário e Senha) no arquivo src/oo/database/ConnectionFactory.java.

Importar e Executar no Eclipse:

Abra o Eclipse IDE.

Vá em File > Import... > General > Existing Projects into Workspace.

Selecione a pasta do projeto e clique em Finish.

Execute a classe src/oo/TesteOO.java para iniciar a aplicação.

# 🎓 Contexto Acadêmico
Este projeto foi desenvolvido como Trabalho Conclusivo / Projeto Integrador na disciplina de Programação Orientada a Objetos (POO) do curso de Ciência da Computação, visando aplicar os fundamentos teóricos em um cenário real de modelagem e desenvolvimento de software.

# 📝 Licença
Este projeto está sob a licença MIT - sinta-se à vontade para utilizar para fins acadêmicos e de aprendizado.
