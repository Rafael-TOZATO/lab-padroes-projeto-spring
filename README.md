<div align="center">

<img src="./1795843283014.gif" alt="Explorando Padrões de Projetos na Prática com Java e Spring Boot" title="Explorando Padrões de Projetos na Prática com Java e Spring Boot" width="100%">

</div>

# ☕ Explorando Padrões de Projeto na Prática com Java & Spring Boot

<p align="center">
  <img src="[https://img.shields.io/badge/Java-17%2B-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white](https://img.shields.io/badge/Java-17%2B-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)" alt="Java 17+">
  <img src="[https://img.shields.io/badge/Spring%20Boot-3.x-6DB33F?style=for-the-badge&logo=spring&logoColor=white](https://img.shields.io/badge/Spring%20Boot-3.x-6DB33F?style=for-the-badge&logo=spring&logoColor=white)" alt="Spring Boot 3.x">
  <img src="[https://img.shields.io/badge/Apache%20Maven-Build-C71A36?style=for-the-badge&logo=apache-maven&logoColor=white](https://img.shields.io/badge/Apache%20Maven-Build-C71A36?style=for-the-badge&logo=apache-maven&logoColor=white)" alt="Apache Maven">
  <img src="[https://img.shields.io/badge/H2-Database-2563EB?style=for-the-badge](https://img.shields.io/badge/H2-Database-2563EB?style=for-the-badge)" alt="H2 Database">
  <img src="[https://img.shields.io/badge/License-MIT-0F172A?style=for-the-badge](https://img.shields.io/badge/License-MIT-0F172A?style=for-the-badge)" alt="Licença MIT">
</p>

</div>

## 📌 Sobre o Projeto

Este repositório contém a implementação prática de **Padrões de Projeto (Design Patterns)** consagrados pela **GoF (Gang of Four)**, abstraídos e otimizados com o ecossistema do **Spring Framework / Spring Boot**[cite: 6, 9].

O objetivo deste laboratório é demonstrar como substituir acoplamentos rígidos e estruturas verbosas por soluções elegantes, modularizadas e mantidas via Injeção de Dependência e Inversão de Controle (IoC/DI)[cite: 9].

## 🏛️ Padrões de Projeto Implementados

| Padrão | Categoria | Descrição / Aplicação |
| :--- | :--- | :--- |
| 🧩 **Singleton** | Criacional | Permite a criação de instâncias únicas gerenciadas diretamente pelo container do Spring (beans gerenciados pelo `@Component` / `@Service`)[cite: 6, 9]. |
| 🎯 **Strategy** | Comportamental | Simplifica variações de algoritmos e regras de negócio definindo interfaces coesas (`Repository`, `Service` interfaces)[cite: 6, 9]. |
| 🏛️ **Facade** | Estrutural | Prove uma interface unificada para um conjunto de interfaces num subsistema, encapsulando chamadas externas complexas (ex: integração com OpenFeign / ViaCEP)[cite: 6, 9]. |

## 🛠️ Tecno-Stack e Ferramentas

- **Linguagem:** Java 17+ / OpenJDK[cite: 6, 7]
- **Framework Principal:** Spring Boot 3.x / Spring Data JPA / OpenFeign
- **Gerenciador de Dependências:** Apache Maven[cite: 7, 9]
- **Banco de Dados (In-Memory):** H2 Database
- **Estilo Arquitetural:** REST API / MVC Layered Architecture

## 🔒 Selos de Qualidade e Segurança

- **Injeção de Dependência Segura:** Utilização preferencial de construtores imutáveis em vez de `@Autowired` em campos.
- **Análise Estática:** Projeto compatível com validações CodeQL e SonarCloud[cite: 9].
- **Gerenciamento de Segredos:** Sem credenciais hardcoded nos arquivos de configuração (`application.properties`).

## 🌿 Estrutura de Branches e Workflow (Git)

O projeto segue uma convenção de GitFlow simplificado e seguro para evolução contínua:

- **`main`:** Branch estável e em produção com código testado e aprovado[cite: 7, 9, 10].
- **`develop`:** Branch principal de integração técnica para novas funcionalidades.
- **`feature/nome-da-feature`:** Branches secundárias para implementação isolada de novos padrões e endpoints.
- **`fix/descricao-do-bug`:** Branches de correção pontual.

## 🚀 Como Executar o Projeto Localmente

1. **Clonar o repositório:**
   ```bash
   git clone [https://github.com/Rafael-TOZATO/lab-padroes-projeto-spring.git](https://github.com/Rafael-TOZATO/lab-padroes-projeto-spring.git)

**Rafael Ornelas Tozato**

Engenharia Química | Garantia da Qualidade | Governança 4.0

## 📬 CONTATOS E PERFIS

💻 **PROJECTS & PORTFOLIOS**
* **App Ecosystem / Dev Hub:**<br>https://tozato-ai-core.vercel.app
* **H-Folio Professional:**<br>https://h-folio-I0.vercel.app

🧩 **AGENSI.IO**
* **Creator:**<br>https://www.agensi.io/creators/rafael-ornelas-tozato

🐙 **CODES & REPOSITORIES**
* **GitHub:**<br>https://github.com/Rafael-TOZATO

✍️ **ARTICLES & PUBLICATIONS**
* **Medium:**<br>https://medium.com/@ornelas.tozato
* **DEV Community:**<br>https://dev.to/rafaeltozato

🪟 **MICROSOFT LEARN**
* **Perfil:**<br>https://learn.microsoft.com/pt-br/users/rafaelornelastozato-2209

💼 **LINKEDIN**
* **Perfil Profissional:**<br>https://www.linkedin.com/in/rafaeltozato81

📬 **CONTACT**
* **E-mail:**<br>ornelas.tozato@gmail.com
