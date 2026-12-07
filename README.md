 <div align="center">

<img src="./1795843283014.gif" alt="Explorando Padrões de Projetos na Prática com Java e Spring Boot" title="Explorando Padrões de Projetos na Prática com Java e Spring Boot" width="100%">

</div>

# ☕ Explorando Padrões de Projeto na Prática com Java & Spring Boot

<p align="center">
  <img src="https://img.shields.io/badge/Java-17%2B-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 17+">
  <img src="https://img.shields.io/badge/Spring%20Boot-3.x-6DB33F?style=for-the-badge&logo=spring&logoColor=white" alt="Spring Boot 3.x">
  <img src="https://img.shields.io/badge/Apache%20Maven-Build-C71A36?style=for-the-badge&logo=apache-maven&logoColor=white" alt="Apache Maven">
  <img src="https://img.shields.io/badge/H2-Database-2563EB?style=for-the-badge" alt="H2 Database">
  <img src="https://img.shields.io/badge/License-MIT-0F172A?style=for-the-badge" alt="Licença MIT">
</p>

## 📌 Sobre o Projeto

Este repositório contém a implementação prática de **Padrões de Projeto (Design Patterns)** consagrados pela **GoF (Gang of Four)**, abstraídos e otimizados com o ecossistema do **Spring Framework / Spring Boot**.

O objetivo deste laboratório é demonstrar como substituir acoplamentos rígidos e estruturas verbosas por soluções elegantes, modularizadas e mantidas via Injeção de Dependência e Inversão de Controle (IoC/DI).

## 🏛️ Padrões de Projeto Implementados

| Padrão | Categoria | Descrição / Aplicação |
| :--- | :--- | :--- |
| 🧩 **Singleton** | Criacional | Permite a criação de instâncias únicas gerenciadas diretamente pelo container do Spring (beans gerenciados pelo `@Component` / `@Service`). |
| 🎯 **Strategy** | Comportamental | Simplifica variações de algoritmos e regras de negócio definindo interfaces coesas (`Repository`, `Service` interfaces). |
| 🏛️ **Facade** | Estrutural | Prove uma interface unificada para um conjunto de interfaces num subsistema, encapsulando chamadas externas complexas (ex: integração com OpenFeign / ViaCEP). |

## 🛠️ Tecno-Stack e Ferramentas

- **Linguagem:** Java 17+ / OpenJDK
- **Framework Principal:** Spring Boot 3.x / Spring Data JPA / OpenFeign
- **Gerenciador de Dependências:** Apache Maven
- **Banco de Dados (In-Memory):** H2 Database
- **Estilo Arquitetural:** REST API / MVC Layered Architecture

## 🔒 Selos de Qualidade e Segurança

- **Injeção de Dependência Segura:** Utilização preferencial de construtores imutáveis em vez de `@Autowired` em campos.
- **Análise Estática:** Projeto compatível com validações CodeQL e SonarCloud.
- **Gerenciamento de Segredos:** Sem credenciais hardcoded nos arquivos de configuração (`application.properties`).

## 🌿 Estrutura de Branches e Workflow (Git)

O projeto segue uma convenção de GitFlow simplificado e seguro para evolução contínua:

- **`main`:** Branch estável e em produção com código testado e aprovado.
- **`develop`:** Branch principal de integração técnica para novas funcionalidades.
- **`feature/nome-da-feature`:** Branches secundárias para implementação isolada de novos padrões e endpoints.
- **`fix/descricao-do-bug`:** Branches de correção pontual.

## 🚀 Como Executar o Projeto Localmente

1. **Clonar o repositório:**
   ```bash
   git clone [https://github.com/Rafael-TOZATO/lab-padroes-projeto-spring.git](https://github.com/Rafael-TOZATO/lab-padroes-projeto-spring.git)
   
**Rafael Ornelas Tozato**

Engenharia Química | Garantia da Qualidade | Governança 4.0

<p align="center">
  <a href="https://rafael-tozato-hub.vercel.app/"><img src="https://img.shields.io/badge/Hub_Profissional-Acessar-BFDBFE?style=flat-square&logo=vercel&logoColor=1E3A8A&labelColor=EFF6FF" alt="Hub Profissional"></a>
  <a href="https://tozato-ai-core.vercel.app/"><img src="https://img.shields.io/badge/Tozato_AI_Core-Acessar-BFDBFE?style=flat-square&logo=vercel&logoColor=1E3A8A&labelColor=EFF6FF" alt="Tozato AI Core"></a>
  <a href="Curr%C3%ADculo_Executivo_Rafael_Ornelas_Tozato.pdf"><img src="https://img.shields.io/badge/Curr%C3%ADculo_Executivo-PDF-BBF7D0?style=flat-square&logo=adobeacrobatreader&logoColor=14532D&labelColor=F0FDF4" alt="Currículo Executivo"></a>
  <a href="https://www.linkedin.com/in/rafaeltozato81"><img src="https://img.shields.io/badge/LinkedIn-Perfil-BAE6FD?style=flat-square&logo=linkedin&logoColor=0C4A6E&labelColor=F0F9FF" alt="LinkedIn"></a>
  <a href="https://github.com/Rafael-TOZATO"><img src="https://img.shields.io/badge/GitHub-Reposit%C3%B3rios-CBD5E1?style=flat-square&logo=github&logoColor=0F172A&labelColor=F8FAFC" alt="GitHub"></a>
  <br>
  <a href="https://www.agensi.io/creators/rafael-ornelas-tozato"><img src="https://img.shields.io/badge/Agensi.io-Creator-BFDBFE?style=flat-square&logoColor=1E3A8A&labelColor=EFF6FF" alt="Agensi.io"></a>
  <a href="https://medium.com/@ornelas.tozato"><img src="https://img.shields.io/badge/Medium-Artigos-E9D5FF?style=flat-square&logo=medium&logoColor=581C87&labelColor=FAF5FF" alt="Medium"></a>
  <a href="https://dev.to/rafaeltozato"><img src="https://img.shields.io/badge/DEV-Community-E2E8F0?style=flat-square&logo=devdotto&logoColor=1E293B&labelColor=F8FAFC" alt="DEV Community"></a>
  <a href="https://learn.microsoft.com/pt-br/users/rafaelornelastozato-2209"><img src="https://img.shields.io/badge/Microsoft_Learn-Transcript-E0F2FE?style=flat-square&logo=microsoft&logoColor=0369A1&labelColor=F0F9FF" alt="Microsoft Learn"></a>
  <a href="mailto:ornelas.tozato@gmail.com"><img src="https://img.shields.io/badge/E--mail-Contato-FECDD3?style=flat-square&logo=gmail&logoColor=881337&labelColor=FFF1F2" alt="E-mail"></a>
</p>
