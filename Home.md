# 📌 GitHub Wiki  

Bem-vindo à **Wiki do GitHub**, um guia introdutório para entender e usar essa poderosa plataforma de versionamento de código e colaboração.  

---

## 📖 O que é o GitHub?  
O **GitHub** é uma plataforma baseada no **Git**, que permite gerenciar projetos, colaborar em código e armazenar repositórios de forma remota. Ele é amplamente utilizado por desenvolvedores, empresas e comunidades open-source.  

### 🔹 Principais funcionalidades:  
- Hospedagem de repositórios Git  
- Controle de versões  
- Colaboração entre desenvolvedores  
- Issues e Pull Requests para revisão de código  
- GitHub Actions para automação  

---

## 🛠️ Como Criar um Repositório?  
Para criar um repositório no GitHub, siga estes passos:  

1. Acesse [GitHub](https://github.com/) e faça login.  
2. Clique no botão **New Repository**.  
3. Dê um nome ao repositório e escolha se ele será **público** ou **privado**.  
4. Opcionalmente, adicione um arquivo `README.md` e uma licença.  
5. Clique em **Create Repository**.  

Agora, você pode clonar o repositório localmente usando:  

```bash
git clone https://github.com/seu-usuario/nome-do-repositorio.git
🔄 Comandos Git Essenciais
Comando	Descrição
git init	Inicializa um repositório Git local.
git clone <url>	Clona um repositório remoto.
git status	Exibe o status dos arquivos no repositório.
git add <arquivo>	Adiciona arquivos para o próximo commit.
git commit -m "mensagem"	Salva mudanças no repositório local.
git push	Envia alterações para o repositório remoto.
git pull	Atualiza o repositório local com as mudanças remotas.
🤝 Como Contribuir em Projetos Open Source?
Para contribuir com um projeto open-source no GitHub:

Fork o repositório desejado.
Clone o fork no seu computador:
bash
Copiar
Editar
git clone https://github.com/seu-usuario/nome-do-repositorio.git
Crie uma nova branch para suas alterações:
bash
Copiar
Editar
git checkout -b minha-feature
Faça as mudanças e commit:
bash
Copiar
Editar
git add .
git commit -m "Adicionando nova funcionalidade"
Envie para o seu fork:
bash
Copiar
Editar
git push origin minha-feature
Abra um Pull Request no repositório original.
📌 GitHub Actions: Automação de Tarefas
O GitHub Actions permite automatizar fluxos de trabalho no seu projeto. Um exemplo de arquivo de CI/CD (.github/workflows/main.yml):

yaml
Copiar
Editar
name: Deploy  

on: push  

jobs:  
  build:  
    runs-on: ubuntu-latest  
    steps:  
      - uses: actions/checkout@v2  
      - name: Rodando Testes  
        run: echo "Testes rodando com sucesso!"  
📚 Recursos Úteis
🔗 Documentação Oficial do GitHub
🔗 Curso de Git e GitHub - Alura
🔗 Pro Git (Livro Gratuito)

🚀 Agora que você conhece os fundamentos do GitHub, comece a versionar seus projetos e colaborar com o mundo!

css
Copiar
Editar

Esse formato de **Wiki em Markdown** é ideal para documentação em repositórios do **GitHub**, pois fornece uma estrutura organizada e fácil de entender. 🚀







