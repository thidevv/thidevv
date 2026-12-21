Meu nome é **Thiago Monteiro**, tenho 20 anos e sou desenvolvedor backend e estudante de Desenvolvimento de Software Multiplataforma na Fatec Praia Grande.

<div align="left">
  <img src="https://skillicons.dev/icons?i=java" alt="Java" />
  <img src="https://skillicons.dev/icons?i=python" alt="Python" />
  <img src="https://skillicons.dev/icons?i=spring" alt="Spring Boot" />
  <img src="https://skillicons.dev/icons?i=django" alt="Django" />
  <img src="https://skillicons.dev/icons?i=postgresql" alt="PostgreSQL" />
  <img src="https://skillicons.dev/icons?i=mongodb" alt="MongoDB" />
  <img src="https://skillicons.dev/icons?i=redis" alt="Redis" />
  <img src="https://skillicons.dev/icons?i=idea" alt="IntelliJ IDEA" />
  <img src="https://skillicons.dev/icons?i=pycharm" alt="PyCharm" />
  <img src="https://skillicons.dev/icons?i=linux" alt="Linux" />
  <img src="https://skillicons.dev/icons?i=git" alt="Git" />
  <img src="https://skillicons.dev/icons?i=docker" alt="Docker (ou Podman)" />
</div>

<br>

[![LinkedIn](https://img.shields.io/badge/in/thimont-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/thimont)

### Projetos em destaque

Clique em um dos projetos abaixo para abrir a descrição:

<details>
  <summary><b>📦 Sabú - Sistema de Gestão Comercial</b></summary>

  O Sabú foi desenvolvido para atender às demandas de uma empreendedora que está iniciando seu primeiro negócio de sabonetes artesanais. A plataforma conta com gerenciamento de vendas integrado diretamente ao controle de estoque, adaptado minuciosamente às particularidades da operação. O sistema está em conformidade com a Resolução da Diretoria Colegiada (RDC) nº 1.045/2026 da Anvisa.

  Atuei no desenvolvimento do backend desde a concepção, incluindo a modelagem do banco de dados, ficando de fora apenas a implementação de Machine Learning.

  🔐 **Segurança e boas práticas:**
  - Hashing de senhas com Argon2id (recomendado pela OWASP)
  - Autenticação e autorização com JWT via rotação de tokens *access* e *refresh*
  - Tratamento global e customizado de exceções

  ⚙️ **Arquitetura e robustez:**
  - Pilares do sistema modularizados em *apps* do Django, garantindo baixo acoplamento
  - Documentação da API com Swagger
  - Validação de dados tanto na camada da API quanto no banco de dados por meio de *constraints*
  - Uso exclusivo de *soft-delete* em recursos vinculados para evitar inconsistências no estoque
  - Transações atômicas em operações com múltiplos registros, com prevenção de *deadlocks* por meio da ordenação dos itens por ID
  - Containerização com Docker e Docker Compose para facilitar o deploy
  - Caching com Redis para otimizar o carregamento das informações do dashboard

✨ **Principais funcionalidades:**
  - Vitrine virtual com quiz de recomendações
  - Cadastro e gerenciamento de administradores via Django Admin personalizado
  - Dashboard com indicadores essenciais (pedidos pendentes, além de alerta e bloqueio automático de lotes vencidos de matérias-primas e produtos)
  - CRUD de produtos e matérias-primas com cálculo automático da quantidade disponível com base nos lotes ativos e não vencidos
  - CRUD de fornecedores e registro de compras de matéria-prima referenciando os preços dos fornecedores cadastrados, com geração de novos lotes e validade
  - Fabricação de produtos orientada por ficha técnica (BOM), consumindo matérias-primas via **FEFO** (*First Expired, First Out*), bloqueando lotes vencidos e gerando automaticamente novos lotes de produto acabado
  - Ficha Kardex imutável (*append-only*) registrando todas as movimentações de estoque (entrada, saída por produção, venda, devolução e ajuste/perda como novos lançamentos)
  - CRUD de clientes e gestão completa do fluxo de vendas (cadastro, compra, cancelamento, conclusão e devolução), alocando e baixando lotes válidos via **FEFO** (*First Expired, First Out*)

  🤖 **Integração com IA:**
  - Modelo pré-treinado para sugestão de preços (com evolução planejada para um modelo dinâmico)
  - Quiz que recomenda o sabonete ideal para as necessidades de cada usuário

  🔧 **Stack:**
  
  **Backend:** Python, Django (Django REST Framework), PostgreSQL, Redis<br>
  **Frontend:** React Native, TypeScript

  [![Minhas contribuições](https://img.shields.io/badge/Commits-thidevv-181717.svg?style=for-the-badge&logo=github&logoColor=white)](https://github.com/thidevv/sabu-backend/commits/main/?author=thidevv)
  [![Acessar repositório do Sabú (backend)](https://img.shields.io/badge/Sab%C3%BA%20(backend)-52a447.svg?style=for-the-badge&logo=github&logoColor=white)](https://github.com/thidevv/sabu-backend)
  [![Acessar repositório do Sabú (frontend)](https://img.shields.io/badge/Sab%C3%BA%20(frontend)-52a447.svg?style=for-the-badge&logo=github&logoColor=white)](https://github.com/isabelamarchesoni/Sabu)
</details>

<details>
  <summary><b>📊 Soldi - Gerenciador de Finanças Pessoais</b></summary>

  Aplicação desenvolvida em equipe (4 integrantes) para a disciplina de Técnicas de Programação II na Fatec Praia Grande. Soldi, que significa "dinheiro" em italiano, é um sistema completo de gestão financeira com dashboard interativo, análise por IA e controle total de receitas e despesas.

  Atuei no desenvolvimento do backend, com foco principal em segurança da aplicação, além da implementação de funcionalidades gerais.

  🔐 **Principais responsabilidades e decisões técnicas:**
  - Configuração do Spring Security
  - Uso de UUIDs expostos na API, mantendo IDs sequenciais apenas internamente para mitigar enumeração de recursos
  - Implementação de hashing de senhas com Argon2id (recomendado pela OWASP)
  - Autenticação e autorização baseada em JWT
  - Estruturação de camadas seguindo boas práticas de arquitetura

  🤖 **Integração com IA:**
  - Implementação de integração com ChatGPT via Spring AI
  - Geração de insights financeiros automáticos a partir dos dados do usuário com um único clique

  🔧 **Stack:**
  
  **Backend:** Java, Spring Boot, PostgreSQL<br>
  **Frontend:** React, TypeScript, Vite

  [![Minhas contribuições](https://img.shields.io/badge/Commits-thidevv-181717.svg?style=for-the-badge&logo=github&logoColor=white)](https://github.com/thidevv/Soldi/commits/main/?author=thidevv)
  [![Acessar repositório do Soldi](https://img.shields.io/badge/Soldi-52a447.svg?style=for-the-badge&logo=github&logoColor=white)](https://github.com/thidevv/Soldi)
</details>

<details>
  <summary><b>🔗 EncurtaUrl - API REST para encurtamento de URLs</b></summary>

  API REST desenvolvida para consolidar meus estudos em Java e Spring Boot, aplicando boas práticas de arquitetura, segurança e design de APIs. URLs muito longas podem ser difíceis de compartilhar e pouco práticas em algumas situações. O EncurtaURL resolve esse problema ao armazenar o link original e gerar uma versão curta, facilitando o compartilhamento e o uso.

  🔐 **Segurança e boas práticas:**
  - Exposição de UUIDs na API para evitar enumeração de recursos
  - Hashing de senhas com Argon2id (recomendado pela OWASP)
  - Autenticação e autorização com JWT
  - Tratamento global e customizado de exceções
  - Validação rigorosa de URL/URIs para evitar entradas inválidas

  ⚙️ **Arquitetura e robustez:**
  - Documentação da API com Swagger
  - Geração de códigos únicos utilizando SecureRandom com estratégia para minimizar colisões
  - Paginação de endpoints para otimização de performance
  - Versionamento do banco de dados com Flyway
  - Containerização com Docker e Docker Compose para facilitar deploy

  🔧 **Stack:**
  Java, Spring Boot, PostgreSQL, Flyway, Docker

  [![Acessar repositório do EncurtaUrl](https://img.shields.io/badge/EncurtaUrl-52a447.svg?style=for-the-badge&logo=github&logoColor=white)](https://github.com/thidevv/EncurtaUrl)
</details>

### Mais informações

🇧🇷 **Português**: nativo | 🇺🇸 **Inglês**: avançado
