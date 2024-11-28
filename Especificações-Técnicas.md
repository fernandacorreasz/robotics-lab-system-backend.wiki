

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



