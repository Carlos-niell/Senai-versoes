# Atividade Prática: Versionamento e Resolução de Conflitos com Git

## 🎯 Objetivo
Esta atividade teve como objetivo praticar o fluxo de trabalho essencial do Git, simulando um cenário real de desenvolvimento colaborativo. O foco principal foi o gerenciamento de repositórios remotos e locais, ramificação (branching), alterações paralelas e a resolução de conflitos de merge.

## 🚀 Resumo das Etapas Realizadas

1. **Simulação de Alterações Remotas:** 
   - Criação de um arquivo `index.txt` diretamente no repositório remoto (simulando o push de outro programador) listando os comandos fundamentais do Git: `git status`, `git add`, `git commit`, `git push`, `git checkout`, `git merge`, `git pull` e `git remote`.

2. **Configuração do Repositório Local:**
   - Criação de um arquivo `index.txt` no ambiente local contendo uma estrutura TXT básica.
   - Versionamento e publicação (push) deste arquivo inicial na branch `main`.

3. **Gerenciamento de Branches:**
   - Criação de uma nova branch chamada `feature1`.
   - Publicação da base do arquivo HTML também nesta nova branch.

4. **Simulação de Trabalho Concorrente (Geração de Conflito):**
   - Na branch `main`, a tag HTML foi modificada para: `<H1> VERSIONAMENTO </H1>`.
   - Na branch `feature1`, a mesma tag foi modificada paralelamente para: `<H1> GIT </H1>`.

5. **Merge e Resolução de Conflitos:**
   - Execução do comando de merge da branch `feature1` para a branch `main`.
   - Identificação do conflito gerado pelas alterações simultâneas na mesma linha de código.
   - Resolução manual do conflito no arquivo, definindo a versão final do código e concluindo a integração (commit de merge).
