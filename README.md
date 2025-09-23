#  Sistema de Gerenciamento de Projetos

Este projeto foi desenvolvido em **Java 17**, utilizando **JavaFX** para a interface gráfica e **MySQL** como banco de dados.  
O objetivo é aplicar conceitos de **Gestão de Projetos**, simulando o controle de projetos, tarefas e usuários em um sistema desktop.  

---

##  Funcionalidades
- Cadastro de usuários   
- Cadastro e gerenciamento de projetos  
- Definição e acompanhamento de tarefas  
- Integração com banco de dados MySQL 
- Interface gráfica construída com JavaFX 

---

## 🗂️ Estrutura do Projeto
```
📦 sistema-gerenciamento
 ┣ 📂 src/main/java/com/anhembimorumbiprojetos
 ┃ ┣ MainApp.java        # Classe principal (ponto de entrada)
 ┃ ┣ controllers/        # Controladores JavaFX
 ┃ ┣ models/             # Classes de modelo (Projeto, Usuário, Tarefa, etc.)
 ┃ ┣ dao/                # Acesso a dados (DAO)
 ┃ ┗ utils/              # Utilitários gerais
 ┣ 📂 src/main/resources # Arquivos .fxml e configurações
 ┣ pom.xml               # Configuração do Maven
 ┗ README.md             # Documentação do projeto
```

---

## 🛠️ Tecnologias Utilizadas
- **Java 17**
- **JavaFX 17.0.2**
- **MySQL 8.0.33**
- **Maven** para gerenciamento de dependências

---

## ⚙️ Como Executar

### 1. Pré-requisitos
- Ter o **Java 17** instalado
- Ter o **MySQL** instalado e configurado
- Ter o **Maven** instalado

### 2. Clonar o repositório
```bash
git clone https://github.com/SEU_USUARIO/sistema-gerenciamento.git
cd sistema-gerenciamento
```

### 3. Configurar o banco de dados
- Crie um schema no MySQL.
- Configure as credenciais de conexão no código (ex: `DBConnection.java`).
- Execute os scripts SQL para criar as tabelas.

### 4. Rodar o sistema
```bash
mvn clean javafx:run
```

---
- 
