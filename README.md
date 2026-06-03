# Relatório de Práticas: Fundamentos de Git e GitHub

**Estudante:** Mateus Augusto[cite: 1]  
**Curso:** Engenharia de Computação - UFG[cite: 1]  
**Repositório:** Matxxxz/POO  

---

## 1. Criação e Clonagem de Repositórios
O repositório foi criado inicialmente na interface web do GitHub sob o namespace pessoal. Em seguida, utilizando o PowerShell, o repositório foi clonado localmente para a Área de Trabalho do computador pelo comando:
`git clone https://github.com/Matxxxz/POO "$HOME\Desktop\POO"`

Abaixo está a comprovação da clonagem e da criação da estrutura de pastas:
![Demonstração do Git Clone](img/clone.png)


## 2. Criação e Alteração de Ramo (Branch)
Para aplicar as boas práticas de desenvolvimento e não afetar diretamente o código principal (`main`), foi criado um ramo específico para o desenvolvimento dessa tarefa utilizando o comando:
`git checkout -b documentacao`

Abaixo está a comprovação da criação e alternância de branch no terminal:
![Demonstração de Branch](img/branch.png)


## 3. Edição de Conteúdo e Versionamento
Este documento foi estruturado utilizando a sintaxe nativa do Markdown (`.md`), aplicando tags de títulos, textos em negrito, blocos de códigos para comandos de terminal e hiperlinks para renderização de imagens locais. 

Abaixo está a comprovação da edição do código-fonte do relatório no editor de texto:
![Demonstração da Edição de Conteúdo](img/edicao.png)