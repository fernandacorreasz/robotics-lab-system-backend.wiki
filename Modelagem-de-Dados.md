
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