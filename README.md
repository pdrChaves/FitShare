## 💪 FitShare: Protótipo de Assistência ao Exercício

**FitShare** é um projeto de prototipagem acadêmica desenvolvido com o objetivo de criar uma **plataforma de auxílio ao exercício físico e socialização**, com foco especial na **população idosa**. Nossa missão é fornecer uma ferramenta acessível e motivacional que ajude pessoas de todas as idades a se exercitarem regularmente, combatendo o sedentarismo e promovendo o bem-estar.

### 🎯 Objetivo Principal (Foco Social e Acadêmico)

O principal objetivo deste protótipo é testar e validar uma solução digital que promova a atividade física, com ênfase em:

* **Acessibilidade e Usabilidade:** Desenvolver uma interface simples e intuitiva, crucial para usuários idosos.
* **Motivação e Comunidade:** Utilizar funcionalidades sociais para promover a adesão e a consistência nos exercícios.
* **Segurança:** Oferecer um ambiente de monitoramento adaptado às necessidades de saúde de todas as idades.

## 🚀 Tecnologias e Restrições do Projeto

O desenvolvimento deste protótipo foi regido por **restrições acadêmicas rigorosas** que moldaram a arquitetura do aplicativo.

| Aspecto | Detalhe |
| :--- | :--- |
| **Linguagem Obrigatória** | O projeto foi **estritamente limitado** ao uso da linguagem de programação **C\#**. |
| **Framework de UI** | O desenvolvimento das interfaces e telas foi realizado utilizando o **.NET MAUI** (Multi-platform App UI). |
| **Armazenamento de Dados** | A dinâmica do projeto exigia que **todos os dados** do programa (usuários, treinos, histórico) fossem armazenados **unicamente na memória** do computador (RAM), sem persistência em disco ou banco de dados externo. |

## ✨ Funcionalidades do Protótipo

* **Compartilhamento de Treinos Adaptados:** Publique e descubra rotinas de exercício (incluindo opções de baixo impacto).
* **Monitoramento de Progresso Simplificado:** Ferramentas fáceis de usar para registrar sessões e visualizar o histórico.
* **Rede Social Intuitiva:** Siga amigos e familiares, interaja com comentários de forma acessível.
* **Busca de Companheiros:** Encontre outros usuários, como netos ou cuidadores, para motivar e acompanhar as atividades.

## ⚙️ Instalação e Execução

Siga os passos abaixo para configurar e rodar o projeto localmente.

### Pré-requisitos

* **[.NET SDK]:** Versão [Especifique a versão compatível com MAUI, ex: 8.0]
* **Cargas de Trabalho (Workloads):** Necessário ter a *workload* do .NET MAUI instalada (`dotnet workload install maui`).
* **IDE/Editor:** Visual Studio (com a carga de trabalho MAUI) ou VS Code.

### 1. Clonar o Repositório

```bash
git clone [https://github.com/pdrChaves/FitShare.git](https://github.com/pdrChaves/FitShare.git)
cd FitShare
```

### 2. Restauração e Compilação

```Bash
dotnet restore
```
# Compila o projeto
```Bash
dotnet build
```

### 3. Execução

```Bash
# Exemplo para rodar no Windows:
dotnet run -f net8.0-windows

# Exemplo para rodar no Android (se o ambiente estiver configurado):
dotnet run -f net8.0-android
```
## 🧑‍💻 Autores e Equipe de Desenvolvimento

* **Bruno Kenji** - [linkl do perfil do linkedin]((www.linkedin.com/in/bruno-kenji-okamoto1/))
* **Pedro Chaves** - [linkl do perfil do linkedin](www.linkedin.com/in/pdr-chaves)
