

# Robotics Lab System

Este é um sistema de controle desenvolvido de forma didática, com foco no gerenciamento de um laboratório de robótica. Ele visa simplificar o controle de equipamentos, atividades e fluxos administrativos, sendo também uma entrega de portfólio acadêmico para a formação em Engenharia de Software.



Documentação do projeto : 


## Repositórios

- **Frontend:** [robotics-lab-system-frontend-Two](https://github.com/fernandacorreasz/robotics-lab-system-frontend-Two)
- **Backend:** [robotics-lab-system-backend](https://github.com/fernandacorreasz/robotics-lab-system-backend)



---

Arquitetura do Sistema
O sistema segue uma arquitetura em camadas:

* Frontend: Desenvolvido em React com TypeScript.

* Backend: API RESTful em Spring Boot com autenticação JWT.

* Banco de Dados: PostgreSQL gerenciado com Flyway para versionamento.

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

## Tecnologias Utilizadas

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

Monitoramento
****Ferramentas: 
* Datadog 
![image](https://github.com/user-attachments/assets/182e5511-b577-460f-8496-d48881a8167a)

* SonarQube
![image](https://github.com/user-attachments/assets/d28427e1-5892-456b-baf0-5f17366f81c0)

*Azure

## Documentação

## 1. Descrição do projeto no link a baixo 
https://github.com/fernandacorreasz/robotics-lab-system-backend/wiki/Descri%C3%A7%C3%A3o-do-projeto 

## 2. Documentação detalhada da aplicação pode ser acessada logo a baixo em pdf
[Portfolio academico (3).pdf](https://github.com/user-attachments/files/17836769/Portfolio.academico.3.pdf)

## 3. Como roda localmente o back-end: 

https://github.com/fernandacorreasz/robotics-lab-system-backend/wiki/Configura%C3%A7%C3%A3o-e-Uso-do-Back%E2%80%90end-Localmente 

## Modelagem dos dados:
https://github.com/fernandacorreasz/robotics-lab-system-backend/wiki/Modelagem-de-Dados 

***
![image](https://github.com/user-attachments/assets/29535e71-fed3-49d4-8f2c-b89fd33f322c)




**Deploy**
* Azure Cloud, 
* Github action e Versel
* contêineres Docker.


***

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
