# Robotics Lab System

  ## Sumário
* **1.0 Objetivo** 🎯
* **2.0 Contexto 🌍**
* **3.0 Motivação 📖**
* **4.0 Estrutura do Sistema 🛠️**
*   **_____4.1. Módulo Laboratorista**
*   **_____4.2. Módulo Estudante**

* **5.0 Funcionalidades por Perfil de Usuário 🧑‍💻**
*   **_____5.1. Estudantes**
*   **_____5.2. Laboratoristas**

* **6.0 Casos de Uso 📋**
*   **_____6.1. Caso de Uso: Laboratorista**
*   **_____6.2. Caso de Uso: Estudante**

* **7.0 Requisitos Funcionais e Não Funcionais**
*   **____7.1. Requisitos Funcionais (RF)**
*   **____7.2. Requisitos Não Funcionais (RNF)**

* **8.0 Arquitetura do Sistema**

* **9.0 Tecnologias Utilizadas**
*  **____9.1. Backend**
*  **____9.2. Frontend**

* **10.0 Monitoramento e Deploy**
* **11.0 Modelagem dos Dados**



##  1. Objetivo 🎯
Este é um sistema de controle desenvolvido de forma didática, com foco no gerenciamento de um laboratório de robótica. Ele visa simplificar o controle de equipamentos, atividades e fluxos administrativos, sendo também uma entrega de portfólio acadêmico para a formação em Engenharia de Software.

O principal objetivo deste projeto é o desenvolvimento de um sistema centralizado para a gestão do laboratório de robótica. Esse sistema busca otimizar a administração do espaço, oferecendo ferramentas inovadoras para suportar tanto os alunos quanto os laboratoristas.

##  2. Contexto 🌍
O projeto foi idealizado com base em análises de rotinas e dificuldades enfrentadas por acadêmicos e laboratoristas em um laboratório de robótica. Foram identificadas áreas de melhoria que podem transformar a experiência de todos os usuários, com destaque para:

* Apoio Autônomo aos Acadêmicos
Dificuldades enfrentadas pelos alunos, especialmente em momentos de menor fluxo, como a ausência de suporte imediato por parte de colegas ou orientadores.

* Facilidade no Acesso a Recursos
A ausência de uma ferramenta prática para consultar itens disponíveis e suas especificações compromete o planejamento eficiente de projetos e experimentos.

* Gestão de Inventário e Empréstimos
Para laboratoristas, o controle manual de recursos exige muito esforço, resultando em falhas no rastreamento ou perda de tempo durante as atividades diárias.

##  3. Motivação 📖
O projeto foi motivado por demandas práticas e acadêmicas observadas, buscando atender as seguintes necessidades:

* **Autonomia nos Estudos:** Proporcionar aos alunos maior independência no uso do laboratório, promovendo confiança em experimentos e estudos.
* **Redução da Dependência:** Implementar ferramentas que permitam aos estudantes avançar com seus projetos sem dependência constante de suporte externo.
* **Gestão Simplificada e Rastreável:**  Automatizar e otimizar o controle de inventário e empréstimos, reduzindo o trabalho manual e erros operacionais.

##  4. Estrutura do Sistema 🛠️
 **4.1 Módulo Laboratorista**
Focado na administração prática do laboratório, este módulo contempla as seguintes funcionalidades:
* **Dashboard: ** Visão geral das demandas e recursos do laboratório.
* **Gerenciar Atividades:** Controle detalhado das tarefas realizadas no laboratório.
* **Gerenciar Estoque:** Registro e monitoramento de componentes e equipamentos.
* **Gerenciar Empréstimos:** Ferramentas para administrar o empréstimo e devolução de itens.
*** Fórum:** Canal de comunicação com estudantes e administradores.
![image](https://github.com/user-attachments/assets/17576bf2-b124-422e-a505-9842c81f832d)

## 4.2 Módulo Estudante
Voltado para o suporte educacional e técnico aos alunos, o módulo oferece:

* Dashboard: Exibição de notificações e progresso das atividades.
* **Atividades:** Gerenciamento e consulta das tarefas designadas.
* **Biblioteca de Componentes:** Consulta detalhada dos itens disponíveis no laboratório.
* **Fórum:** Espaço colaborativo para dúvidas e discussões técnicas.
![image](https://github.com/user-attachments/assets/d3c7964f-cf94-4dc9-9d90-1916850f850b)

##  5. Funcionalidades por Perfil de Usuário 🧑‍💻
**Estudantes**
* Consulta de tutoriais e especificações de componentes.
* Registro e acompanhamento das atividades realizadas no laboratório, com ferramentas como o método Pomodoro para auxiliar na concentração.
* Visualização de itens disponíveis para empréstimos.
* Participação ativa no fórum para troca de ideias e solução de problemas.

**Laboratoristas**
* Controle detalhado de empréstimos e devoluções.
* Atualização e monitoramento do inventário de recursos.
* Geração de relatórios sobre o uso e status dos itens.
* Acesso às mesmas ferramentas disponíveis para os estudantes.

##   6. Casos de Uso 📋
Os casos de uso a seguir ilustram as interações dos principais atores (estudantes e laboratoristas) com o sistema Robotics Lab System. Esses diagramas ajudam a compreender como o sistema atende às necessidades identificadas no contexto e na motivação.

### 6.1 Caso de Uso: Laboratorista
O laboratorista é responsável por gerenciar os recursos do laboratório, supervisionar atividades e oferecer suporte aos estudantes. 
Ele utiliza o sistema para a gestão de inventário, acompanhar empréstimos e interagir com alunos por meio do fórum.

**Principais Funcionalidades:**
* **Gerenciar Estoque:** Cadastrar, atualizar e monitorar o inventário de componentes.
* **Controlar Empréstimos:** Registrar, aprovar e acompanhar os empréstimos e devoluções.
* **Relatórios:** Gerar relatórios sobre o uso do laboratório e status de equipamentos.
* **Interação no Fórum:** Responder a dúvidas e interagir com os estudantes.
* **Gerenciar Usuários:** Adicionar novos usuários e ajustar permissões.
![image](https://github.com/user-attachments/assets/c720dd0d-b42f-488e-b4a3-e7d1bbc1f326)

***

** 6.2 Caso de Uso: Estudante**
O estudante utiliza o sistema para explorar os recursos do laboratório, gerenciar suas atividades e interagir com outros usuários. Ele tem acesso a ferramentas que o ajudam a planejar e executar seus projetos com maior autonomia.

**Principais Funcionalidades:**
* **Consultar Biblioteca de Componentes:** Acessar informações detalhadas sobre itens disponíveis no laboratório.
* **Registrar Atividades:** Gerenciar o progresso de suas tarefas e registrar o uso de recursos.
* **Solicitar Empréstimos:** Solicitar itens disponíveis e acompanhar o status dos pedidos.
* **Acessar Tutoriais:** Explorar recursos educacionais para suporte técnico e aprendizado.
* **Participar do Fórum:** Tirar dúvidas e colaborar com outros usuários.
![image](https://github.com/user-attachments/assets/f4d3e501-2ac4-49d0-8610-be84a81d4493)


## 7.0 Requisitos Funcionais e Não Funcionais do Sistema Robotics Lab System

### 7.1 Requisitos Funcionais (RF)
Os requisitos funcionais descrevem as funcionalidades específicas que o sistema deve oferecer para atender às necessidades dos usuários.

## Para o Laboratorista
* RF01: O sistema deve permitir o cadastro, edição e exclusão de componentes no inventário.
* RF02: O sistema deve possibilitar o registro de empréstimos de componentes e sua devolução.
* RF03: O sistema deve gerar relatórios detalhados sobre o status do inventário, empréstimos realizados e devoluções pendentes.
* RF04: O sistema deve permitir a interação do laboratorista com os estudantes por meio de um fórum, incluindo respostas a tópicos.
* RF05: O sistema deve permitir a adição, remoção e atualização de usuários vinculados ao laboratório.
* RF06: O sistema deve oferecer uma visão geral no dashboard, apresentando informações como itens mais utilizados e atividades recentes.

## Para o Estudante
* RF07: O sistema deve permitir a consulta detalhada dos componentes disponíveis, incluindo especificações técnicas e tutoriais associados.
* RF08: O sistema deve permitir o registro e acompanhamento de atividades, incluindo a definição de objetivos e monitoramento do progresso.
* RF09: O sistema deve oferecer a funcionalidade de solicitação de empréstimos de componentes.
* RF10: O sistema deve disponibilizar acesso a tutoriais e recursos educacionais para suporte técnico e aprendizado.
* RF11: O sistema deve permitir a participação no fórum para discussão e resolução de dúvidas técnicas.

 Gerais
* RF12: O sistema deve autenticar usuários com base em permissões definidas (estudante, laboratorista, administrador).
* RF13: O sistema deve permitir o gerenciamento de categorias e subcategorias de componentes.
* RF14: O sistema deve enviar notificações sobre atividades pendentes, empréstimos vencidos ou novos tópicos no fórum.

### 7.2 Requisitos Não Funcionais (RNF)
Os requisitos não funcionais definem restrições e qualidades que o sistema deve cumprir para garantir sua eficácia e usabilidade.

**Desempenho**
* RNF01: O sistema deve ser capaz de suportar até 500 usuários simultâneos sem degradação perceptível no desempenho.
* RNF02: As respostas do sistema devem ocorrer em um tempo médio inferior a 3 segundos para consultas e operações simples.
* Segurança
* RNF03: O sistema deve utilizar autenticação JWT para garantir a segurança no acesso aos recursos.
* RNF05: O sistema deve utilizar HTTPS para todas as comunicações.

**Escalabilidade**
* RNF08: O sistema deve ser projetado para permitir o aumento de usuários e itens no inventário sem a necessidade de grandes alterações arquiteturais.
* Compatibilidade
* RNF09: O sistema deve ser compatível com os navegadores mais populares, incluindo Google Chrome, Mozilla Firefox e Microsoft Edge.
* RNF10: O backend deve ser compatível com contêineres Docker para facilitar o deploy e manutenção.

**Confiabilidade**
* RNF11: O sistema deve garantir uma taxa de uptime de 99,9%.
* RNF12: O sistema deve realizar backups diários do banco de dados para minimizar a perda de dados em caso de falhas.

## **8.0. Arquitetura do Sistema**
O Robotics Lab System segue uma arquitetura MVC (Model-View-Controller) combinada com o padrão DDD (Domain-Driven Design). 
Essa escolha facilita a separação de responsabilidades e melhora a escalabilidade e manutenção do sistema.

**Componentes da Arquitetura:**

**Frontend (View):**
* Desenvolvido com React e TypeScript.
* Comunicação com o backend por meio de APIs RESTful.


**Backend (Controller e Model):**
* Implementado em Spring Boot, com autenticação via JWT.
* Camadas bem definidas: controladores, serviços e repositórios.
* Gerenciamento de banco de dados com PostgreSQL e versionamento com Flyway.

**Banco de Dados:**
* Estrutura relacional

-------------------
* Deploy: Contêineres Docker orquestrados em ambiente Azure


##  Fluxo de Interações
* Frontend: Faz requisições HTTP para o backend.
* Backend:
* Recebe as requisições no controller.
* Executa regras de negócio nos serviços.
* Persiste ou consulta dados no banco via repositórios.
* Banco de Dados: Armazena dados estruturados do sistema.

![](https://github.com/user-attachments/assets/28954237-e8cc-4a22-855e-9276ed1e236e)



---

## 9.0. Tecnologias Utilizadas

### Backend
- **Linguagem:** Java
- **Framework:** Spring Boot
- **Autenticação:** Spring Security com JWT
- **Gerenciamento de Banco de Dados:** Flyway e PostgreSQL
- **Containerização:** Docker e Docker Compose
- **Documentação:** Swagger
- **Testes:** JUnit e Mockito
<div>
  <span>
    <img src="https://img.shields.io/badge/spring%20boot-%236DB33F.svg?style=for-the-badge&logo=spring&logoColor=white" alt="Spring Boot" />
  </span>
  <span>
    <img src="https://img.shields.io/badge/java-%23F89820.svg?style=for-the-badge&logo=java&logoColor=white" alt="Java" />
  </span>
  <span>
    <img src="https://img.shields.io/badge/junit-%232D2A31.svg?style=for-the-badge&logo=junit5&logoColor=white" alt="JUnit" />
  </span>
  <span>
    <img src="https://img.shields.io/badge/mockito-%238A0A1D.svg?style=for-the-badge&logo=mockito&logoColor=white" alt="Mockito" />
  </span>
  <span>
    <img src="https://img.shields.io/badge/swagger-%23D9B600.svg?style=for-the-badge&logo=swagger&logoColor=white" alt="Swagger" />
  </span>
</div>

### Frontend
- **Linguagem:** TypeScript
- **Framework:** React
- **Gerenciamento de Pacotes:** npm
- **Ambiente de Desenvolvimento:** Node.js
- **Estado atual:** cypress
<div>
  <span>
    <img src="https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB" alt="React" />
  </span>
  <span>
    <img src="https://img.shields.io/badge/antdesign-%23017033.svg?style=for-the-badge&logo=antdesign&logoColor=white" alt="Ant Design" />
  </span>
  <span>
    <img src="https://img.shields.io/badge/reactrouter-%EA594B.svg?style=for-the-badge&logo=reactrouter&logoColor=white" alt="React Router" />
  </span>
  <span>
    <img src="https://img.shields.io/badge/axios-%23061DAFB.svg?style=for-the-badge&logo=axios&logoColor=white" alt="Axios" />
  </span>
  <span>
    <img src="https://img.shields.io/badge/lodash-%2349A878.svg?style=for-the-badge&logo=lodash&logoColor=white" alt="Lodash" />
  </span>
  <span>
    <img src="https://img.shields.io/badge/moment.js-%2348C9B0.svg?style=for-the-badge&logo=momentdotjs&logoColor=white" alt="Moment.js" />
  </span>
  </span>
</div>


***

**10.0 Monitoramento**
Ferramentas: 
* Datadog 
![image](https://github.com/user-attachments/assets/182e5511-b577-460f-8496-d48881a8167a)

* SonarQube
![image](https://github.com/user-attachments/assets/d28427e1-5892-456b-baf0-5f17366f81c0)

*Azure
![image](https://github.com/user-attachments/assets/29535e71-fed3-49d4-8f2c-b89fd33f322c)


**Deploy**
* Azure Cloud, 
* Github action e Versel
* contêineres Docker.


***

## 11.0 Modelagem dos Dados 

Esta documentação descreve a modelagem de dados do sistema, detalhando as entidades, seus atributos e os relacionamentos entre elas. O foco principal é ilustrar como os dados são organizados e vinculados para atender às funcionalidades do sistema.

![robotics_lab_system - public](https://github.com/user-attachments/assets/5dd5f517-1458-4861-b453-b23b65e11258)

**Diagrama Geral de Relacionamentos**

Descrição das Entidades

**1. Users**
Descrição: Representa os usuários do sistema (alunos, laboratoristas e administradores).

Atributos:
* id (UUID): Identificador único.
* userId (String): Identificador público do usuário.
* name (String): Nome do usuário.
* email (String): Email para autenticação.
* password (String): Senha criptografada.
* registrationDate (Date): Data de registro do usuário.
* phoneNumber (String): Telefone do usuário.
* address (String): Endereço do usuário.
Relacionamentos:
Muitos para Muitos com Role (definindo permissões).

**2. Role**
Descrição: Define os papéis e níveis de acesso dos usuários no sistema.

Atributos:
* id (UUID): Identificador único.
* roleId (String): Identificador público do papel.
* nameRole (String):
Relacionamentos:
Muitos para Muitos com Users.


**3. ActivityUser**
Descrição: Representa as atividades realizadas pelos usuários no laboratório.
Atributos:
* id (UUID): Identificador único.
* activityTitle (String): Título da atividade.
* activityDescription (String): Descrição da atividade.
* activityStatus (Enum): Status da atividade.
* timeSpent (Integer): Tempo gasto na atividade (em minutos).
* userCode (String): Código do usuário que iniciou a atividade.
* startDate (Date): Data de início da atividade.
* endDate (Date): Data de término da atividade.

Relacionamentos:
Muitos para Muitos com Component (componentes usados na atividade).
Muitos para Muitos com ActivityPhoto (fotos vinculadas à atividade).
Um para Muitos com Comment (comentários sobre a atividade).
Muitos para Um com Users (usuário responsável pela atividade).


**4. ActivityPhoto**
Descrição: Fotos relacionadas às atividades realizadas.
Atributos:
* id (UUID): Identificador único.
* imageFile (byte[]): Arquivo da imagem.
* filename (String): Nome do arquivo da imagem.

Relacionamentos:
Muitos para Muitos com ActivityUser.

**5. Comment**
Descrição: Comentários associados a atividades ou discussões.

Atributos:
* id (UUID): Identificador único.
* text (String): Texto do comentário.
* createdDate (Date): Data de criação do comentário.
Relacionamentos:
Muitos para Um com ActivityUser (atividade comentada).


**6. Component**
Descrição: Componentes disponíveis no laboratório.

Atributos:
* id (UUID): Identificador único.
* componentId (String): Identificador público do componente.
* name (String): Nome do componente.
* serialNumber (String): Número de série.
* description (String): Descrição do componente.
* quantity (Integer): Quantidade disponível.
* tutorialLink (String): Link para tutoriais do componente.
* projectIdeas (String): Ideias de projetos com o componente.
* librarySuggestions (String): Sugestões de bibliotecas associadas.
* defectiveQuantity (Integer): Quantidade de itens defeituosos.
* discardedQuantity (Integer): Quantidade de itens descartados.
* status (Enum): Status do componente (e.g., AVAILABLE, DEFECTIVE).
Relacionamentos:
Muitos para Um com ComponentSubCategory.

**7. ComponentSubCategory**
Descrição: Subcategorias para organizar os componentes.

Atributos:
* id (UUID): Identificador único.
* subCategoryId (String): Identificador público.
* totalQuantity (Integer): Quantidade total de componentes na subcategoria.
* subCategoryName (String): Nome da subcategoria.
Relacionamentos:
Muitos para Um com ComponentCategory (categoria principal).
Um para Muitos com Component.

**8. LoanComponent**
Descrição: Registro de empréstimos de componentes.
Atributos:
id (UUID): Identificador único.
loanId (String): Identificador público do empréstimo.
loanDate (Date): Data do empréstimo.
expectedReturnDate (Date): Data esperada de devolução.
actualReturnDate (Date): Data real de devolução.
status (Enum): Status do empréstimo (e.g., BORROWED, RETURNED).
quantity (Integer): Quantidade emprestada.

Relacionamentos:
Muitos para Um com Users (emprestador e autorizador).
Muitos para Um com Component.

**9. Forum**
Descrição: Fórum para discussões técnicas e dúvidas.

Atributos:
* id (UUID): Identificador único.
* title (String): Título do tópico.
* description (String): Descrição do tópico.
* codeSnippet (String): Trecho de código relacionado.
* status (Enum): Status do fórum (e.g., OPEN, CLOSED).
* voteCount (Integer): Número de votos.
* creationDate (Date): Data de criação.
* editDate (Date): Data de última edição.
* Relacionamentos:
* Muitos para Um com Users (autor do tópico).
* Um para Muitos com ForumComment.
* Muitos para Muitos com Tag.


**10. ForumComment**
Descrição: Comentários em tópicos do fórum.
* Atributos:
* id (UUID): Identificador único.
* content (String): Conteúdo do comentário.
* codeSnippet (String): Trecho de código relacionado.
* voteCount (Integer): Número de votos no comentário.
* creationDate (Date): Data de criação.
* editDate (Date): Data de última edição.
Relacionamentos:
Muitos para Um com Forum.
Muitos para Um com Users.

***


##Como roda localmente o back-end: 

https://github.com/fernandacorreasz/robotics-lab-system-backend/wiki/Configura%C3%A7%C3%A3o-e-Uso-do-Back%E2%80%90end-Localmente 

