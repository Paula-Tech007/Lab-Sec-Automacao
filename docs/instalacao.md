# Instalação

## Pré-requisitos

- n8n compatível com os nodes presentes nos exports.
- Permissão para importar workflows.
- Permissão para criar e vincular credenciais no n8n.
- MISP, Elastic, Prometheus, Grafana e MCP disponíveis conforme o LAB testado.

## Instalação local

```bash
git clone <URL_DO_REPOSITORIO>
cd lab-sec-automacao
```

## Importação no n8n

1. Abra o n8n.
2. Importe os arquivos da pasta `workflows/`.
3. Abra cada node que usa credencial.
4. Selecione a credencial correta no cofre do n8n.
5. Configure endpoints reais no ambiente de laboratório.
6. Execute testes com os payloads da pasta `examples/`.

## Comandos Git usados no primeiro envio

```bash
git init
git branch -M main
git remote add origin <URL_DO_REPOSITORIO>
git add .
git commit -m "feat: publica estrutura inicial do Lab Sec Automacao"
git push -u origin main
```

Não use `git push --force`.
