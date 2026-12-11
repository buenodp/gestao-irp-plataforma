# Prompts da plataforma Gestão IRP (Base44)

Pasta com os prompts usados para construir e evoluir a plataforma de gestão do Instituto Rogério Penna (Penna Clinics, unidade Alphaville) no Base44. App publicado: https://irphub.base44.app

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| PROMPTS-PRINCIPAIS.md | Prompt mestre, Fases 1 e 2, correção da tela branca, quadro de IA em Cotações e o prompt pendente (Parte 2). Texto original, pronto para copiar e colar. |
| HISTORICO-DO-CHAT.md | Linha do tempo de todos os pedidos feitos no chat do Base44, em ordem, com o resultado de cada um. |

## Status da conexão Git (11/12/2026)

- O código-fonte do app NÃO está neste repositório. A sincronização do código (Workspace settings > Git) e a exportação em ZIP exigem o plano Builder ou superior do Base44. No plano atual a aba Código é somente leitura.
- O conector GitHub dentro do app (integração GitHub API, modo compartilhado, conta buenodp) está conectado, mas serve para o app ler dados do GitHub. Ele não envia o código do app para o repositório.
- Quando o plano for atualizado: Workspace settings > Git > conectar a conta buenodp > escolher o repositório gestao-irp-plataforma. O conteúdo exportado (pastas base44/ e src/) vai em app-base44/.

## O que foi omitido de propósito (repositório público)

- Senhas, logins e e-mails de usuários que apareciam no chat.
- Nomes de pacientes, valores de acordos e assuntos de RH individuais da lista de demandas da Dra. Letícia. Ficou só o formato do prompt.

## Ordem sugerida para recriar o app do zero

1. Prompt mestre (PROMPTS-PRINCIPAIS.md, seção 1).
2. Fase 1 e Fase 2 (seção 2), uma subseção por vez.
3. Quadro de IA em Cotações (seção 4).
4. Correções e ajustes (seções 3 e 5).
