# Serviço de Pagamento — Pipeline CI com GitHub Actions

## Descrição

Este projeto implementa um serviço de pagamento em Node.js com testes automatizados
usando Mocha e relatório de execução gerado pelo Mochawesome, tudo integrado em uma
pipeline de CI/CD via GitHub Actions.

---

## Tecnologias Utilizadas

| Tecnologia | Função |
|---|---|
| Node.js 20 | Runtime JavaScript |
| Mocha | Framework de testes |
| Mochawesome | Gerador de relatório de testes em HTML |
| GitHub Actions | Plataforma de CI/CD |

---

## Como executar localmente

```bash
# Instalar dependências
npm install

# Rodar testes e gerar relatório
npm test

# O relatório HTML estará em:
# mochawesome-report/index.html
```

---

## Pipeline de CI/CD

Os arquivos de configuração estão em `.github/workflows/`.

### Gatilhos

A pipeline é disparada em **três situações**:

**1. Push (integração contínua)**
Toda vez que código é enviado para qualquer branch do repositório, a pipeline executa
automaticamente os testes. Isso garante que nenhuma alteração quebra o projeto sem
que a equipe saiba.

**2. Execução manual (`workflow_dispatch`)**
Na aba **Actions** do GitHub, existe o botão "Run workflow". Isso permite executar a
pipeline sob demanda, útil para validações pontuais sem necessidade de fazer um push.

**3. Schedule (agendamento)**
A pipeline também roda automaticamente **a cada 30 minutos**, via
expressão cron `*/30 * * * *`. Isso serve para detectar problemas causados por mudanças
externas (atualizações de dependências, por exemplo) mesmo sem alterações no código.

### Steps da pipeline

1. **Checkout**: clona o repositório no runner (Ubuntu).
2. **Setup Node.js**: configura a versão 20 do Node.js com cache de dependências.
3. **npm ci**: instala as dependências de forma determinística via `package-lock.json`.
4. **npm test**: executa os testes com Mocha e gera o relatório Mochawesome.
5. **Upload Artifact**: publica o relatório HTML como artifact da pipeline (retido por 30 dias).

### Como acessar o relatório

1. Acesse a aba **Actions** no GitHub.
2. Clique na execução desejada.
3. Na seção **Artifacts**, baixe o arquivo `relatorio-mochawesome`.
4. Extraia o `.zip` e abra `index.html` no navegador.

---

## Conceitos aplicados

**Integração Contínua (CI)**: prática de integrar e validar código automaticamente a cada
alteração, reduzindo o risco de conflitos e regressões.

**GitHub Actions**: plataforma nativa do GitHub para automação. Utiliza arquivos YAML em
`.github/workflows/` para definir workflows compostos por jobs e steps.

**Runners**: máquinas virtuais onde os jobs executam. Este projeto usa `ubuntu-latest`,
que é o runner Linux mais recente disponível no GitHub.

**Artifacts**: arquivos gerados durante a pipeline e armazenados para consulta posterior.
Aqui o relatório Mochawesome é publicado como artifact após cada execução.

**Expressão Cron**: sintaxe para agendamento periódico. `0 8 * * 1` significa:
minuto 0, hora 8, qualquer dia do mês, qualquer mês, apenas segunda-feira (dia 1).

**`npm ci` vs `npm install`**: o `npm ci` é recomendado em pipelines porque garante
instalação exatamente igual ao `package-lock.json`, sem surpresas de versão.

**`if: always()`**: condição especial que força um step a executar independentemente
do resultado dos steps anteriores. Essencial para garantir que o relatório de testes
seja salvo mesmo quando há falhas.