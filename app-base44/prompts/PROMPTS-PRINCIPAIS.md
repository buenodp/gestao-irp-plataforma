# Prompts principais - Gestão IRP (Base44)

Textos originais enviados ao chat do Base44, prontos para copiar e colar. Credenciais e dados pessoais foram removidos.

---

## 1. Prompt mestre (contexto, implementação e pendências)

PROJETO: GESTÃO IRP - INSTITUTO ROGÉRIO PENNA
PROMPT MESTRE DE CONTEXTO, IMPLEMENTAÇÃO E PENDÊNCIAS

### 1. VISÃO GERAL E DIRETRIZES PÉTREAS

Aplicação: Painel de gestão operacional e administrativo do Instituto Rogério Penna (IRP).
Stack técnica (versão original do prompt, escrita para o Lovable; no Base44 o app roda em React com funções Deno): TanStack Start v1 (React 19 + TypeScript strict), Tailwind CSS v4 com tokens semânticos, Lucide React, Lovable Cloud (PostgreSQL + Auth + Storage), jspdf / jspdf-autotable e Recharts.
Identidade visual: tons executivos Petróleo (#10303E), Bronze (#A8773A), fundo limpo, visual fintech/SaaS de alta densidade.
Regra de unidade única: apenas Alphaville está ativa em toda a plataforma. Goiânia e São Paulo foram eliminadas do banco, filtros e formulários.
Regra de privacidade do master: o usuário master (Desenvolvedor) deve permanecer 100% invisível para os demais usuários (fora de listagens de equipe, supervisão, responsáveis, filtros e tarefas). O nome do desenvolvedor não deve constar em dados públicos ou de exemplo.

### 2. NÍVEIS DE ACESSO E PERMISSÕES (INCLUINDO SUPERVISÃO - ANA PAULA)

Master (master):
- Acesso total, incluindo configurações de sistema e infraestrutura.
- Oculto de todas as listagens de equipe e telas dos outros usuários.

Supervisão (supervisao - perfil da Ana Paula e da Dra. Letícia):
- Acesso gerencial completo: visualiza, cria, edita e exclui tarefas, cotações, rotinas, manutenção e equipe.
- Gerencia a lista de pessoas/equipe (cadastra, edita e remove colaboradores).
- Envia convites e define papéis para novos acessos (sem visualizar nem alterar o master).
- Acompanha indicadores por pessoa e cobrança de prazos da equipe.

Clínica (clinica):
- Visualização geral dos módulos operacionais.
- Move e altera apenas as suas próprias tarefas e requisições.

### 3. O QUE JÁ FOI IMPLEMENTADO E ESTÁ FUNCIONAL (FASES 1 A 5 + BASE DA FASE 6)

A. Autenticação e infraestrutura
- Login por e-mail e senha.
- Fluxo de recuperação de senha e validação automática de links de convite por token/code.
- Papéis e políticas de acesso no banco (master, supervisao, clinica).
- Armazenamento de anexos e fotos com isolamento de pastas.

B. Módulo de Tarefas (Kanban operacional)
- Quadro Kanban com arrastar e soltar.
- Filtros por área, responsável, busca de texto, "Minhas tarefas" e "Apenas atrasadas".
- Criação e edição de tarefas com modal rápido, prazos e prioridades.
- Restrição para que o perfil clínica interaja apenas com suas próprias demandas.

C. Módulo de Cotações
- Painel com lista lateral expansível e visualização detalhada.
- Comparativo com suporte de até 5 fornecedores por item de compra.
- Identificação automática do menor valor cotado.
- Checklist de validação de entrega e garantia.
- Exportação do comparativo em PDF com cabeçalho timbrado oficial.
- Botão "Copiar mensagem ao BPO" para despacho rápido via WhatsApp/e-mail.

D. Módulo de Supervisão e Rotinas
- Acompanhamento de rotinas operacionais (diárias, semanais, mensais) com checklist.
- Histórico e streak de dias consecutivos de rotinas cumpridas.
- Indicadores de produtividade por colaborador (tarefas concluídas em 30 dias, taxa de entrega no prazo e atrasos).
- Ordenação dinâmica com foco em colaboradores com tarefas atrasadas no topo.

E. Módulo de Relatórios e Ajustes
- Filtros analíticos por período (7, 30 e 90 dias) e unidade (Alphaville).
- Relatório consolidado em PDF com papel timbrado oficial IRP.
- Gestão de acessos com convites por e-mail, explicação dos níveis e confirmação de troca de permissão.
- Personalização dos dados de rodapé e cabeçalho do timbrado.

F. Base do Módulo de Manutenção (Fase 6)
- Tabelas de cadastros e requisições de manutenção.
- Validações de domínio: cálculo automático de dias em aberto, lead time em 5 faixas, bloqueio de conclusão sem data e validação de unidade.
- Componentes: lista e kanban de requisições (cores por prioridade), formulário modal com upload de fotos, dashboard com gráficos, catálogos e importação de planilhas (.xlsx/.csv).

### 4. O QUE AINDA FALTA IMPLEMENTAR (PENDÊNCIAS DAS FASES 6 E 7)

A. Conclusão da Fase 6 (Manutenção - validação e ajustes finais)
- Validação operacional na tela: alternância Lista/Kanban; abertura e salvamento do formulário com fotos; bloqueio de status "Concluído" sem data de conclusão.
- Dashboard e gráficos: validar a interatividade dos 7 gráficos (clicar em barra/fatia aplica o filtro na aba de Requisições); validar os cartões "Mais antigas em aberto" e "Dias seguidos sem atraso".
- Alertas e notificações: exibir requisições de manutenção atrasadas no sino superior e no resumo de alertas, separadas das tarefas comuns.
- Exportação e importação: Ordem de Manutenção em PDF com campos em branco para assinatura/liberações em campo; importação de planilhas Excel/CSV com prévia de erros.

B. Fase 7 (ajustes gerais, ocultação do master e regras avançadas)
- Permissões e ocultação do master: ocultar o master de todas as listagens de usuários, responsáveis, equipe, filtros, tarefas, relatórios, rotinas e supervisão; o perfil do master só é visível para ele mesmo; a supervisão (Ana Paula e Dra. Letícia) tem autonomia plena para convidar pessoas e mudar papéis sem ver nem alterar o master.
- Tarefas (refinamento do Kanban): remover a coluna "Aguardando" (migrar existentes para "A fazer"); ficar com 3 colunas (A fazer, Em andamento, Concluído); dois checkboxes de movimentação rápida em cada cartão (A fazer: Em andamento / Concluído; Em andamento: A fazer / Concluído; Concluído: A fazer / Em andamento).
- Arquivamento automático: tarefas concluídas há mais de 30 dias saem do quadro e ficam no botão "Tarefas concluídas" (filtros por mês/ano, data específica e busca de texto).
- Painel "Hoje" e alertas diários: no topo do Kanban e no sino, tarefas do dia e atrasadas destacadas em vermelho.
- Cotações (formas de pagamento e nova mensagem ao BPO): pagamento por fornecedor (Dinheiro; Cartão de débito; Cartão de crédito de 1x a 24x; Faturado em 7, 14, 21, 28, 30, 45, 60 ou 90 dias ou campo aberto; A combinar com observação de até 300 caracteres). A mensagem copiada ao BPO ganha saudação dinâmica (Bom dia, Boa tarde, Boa noite) e inclui condições de pagamento e frete. O PDF do comparativo inclui essas informações.
- Supervisão (Gestão de Pessoas pela Ana Paula): aba dedicada para cadastrar, editar e remover membros da equipe (nome, função, unidade, e-mail), conectada como responsáveis de tarefas, manutenções e rotinas.
- Tipografia e densidade: fonte base global de 14px; tratar quebra de linha e truncamento para evitar overflow em cartões, modais e telas mobile (400px).

---

## 2. Fases 1 e 2 (dezembro/2026)

### FASE 1: correção e atualização

1.1 Zerar dados

CONTEXTO: app Gestão IRP, clínica Instituto Rogério Penna. Vou entregar a plataforma para uso real e preciso limpar os dados de teste.
TAREFA: apagar todos os registros das entidades de Tarefas, Cotações (e itens de fornecedores), Requisições de Manutenção e Alertas/Notificações. Faça isso por um botão temporário "Limpar dados de teste" na tela de Configurações, visível só para o master, com confirmação digitando LIMPAR.
NÃO ALTERAR: Catálogos de manutenção, Timbrado, Unidade Alphaville, usuários e Acessos, Rotinas e seus checklists.
PRONTO QUANDO: Tarefas, Cotações e Manutenção abrem com estado vazio; o sino mostra 0; o Painel mostra zeros sem erro. Depois, remova o botão.

1.2 Equipe e rotinas

CONTEXTO: app Gestão IRP.
TAREFA: (a) Em Supervisão > Gestão de pessoas, cadastre a equipe com nome, função e situação Ativo, sem e-mail por enquanto:
Dr. Rogério Penna: Cirurgião e proprietário
Dra. Letícia Penna: Gestora e administradora geral
Ana Paula: Supervisora Administrativa
Dr. Naue: Dentista
José: Estagiário Dentista
Cléo: Auxiliar de Saúde Bucal
Enedina: Recepcionista
Yasmin: Recepção Comercial
Heloisa: Marketing
André: Filmaker
(b) Nas Rotinas, troque os responsáveis inexistentes (Camila Ferreira, Rafael Lima, Juliana Prado, Bruno Tavares, Marina Costa): Abertura da clínica -> Enedina; Conferência de insumos -> Cléo; Fechamento financeiro semanal -> Ana Paula; Fechamento do dia -> Yasmin; Relatório mensal de convênios -> Yasmin.
(c) Padronize o nome "Ana Paula" em todo o app (hoje aparece "Ana", "Ana Paula Ribeiro" e "Ana Paula Freitas").
NÃO ALTERAR: itens dos checklists e periodicidade.
PRONTO QUANDO: nenhum dos 5 nomes antigos aparece em Rotinas, Manutenção, Cotações ou Relatórios; a lista de responsáveis mostra só os 10 nomes acima.

1.3 Desenvolvedor oculto e papéis

CONTEXTO: o usuário master é o programador e não pode aparecer para a equipe.
TAREFA: (a) Excluir o master de todas as listas e consultas voltadas à equipe: Gestão de pessoas, Acessos, responsáveis, Indicadores, Relatórios, PDFs, filtros e notificações. (b) A Ana Paula e a Dra. Letícia passam a ter papel Supervisão: acesso total para convidar pessoas, mudar papéis, criar/editar/excluir tarefas, cotações, manutenção e rotinas, sem ver nem alterar o master. Hoje a Ana Paula aparece como "Master": corrija. (c) Papel Clínica: vê tudo e move apenas as próprias tarefas. (d) Na saudação do Painel use o primeiro nome com só a inicial maiúscula ("Bom dia, Ana Paula").
NÃO ALTERAR: o acesso e o menu do master.
PRONTO QUANDO: logada como Supervisão, a pessoa não vê o master em lugar nenhum; como Clínica, não consegue editar tarefa de outra pessoa.

1.4 Bug de carregamento

Não altere o visual. Ao abrir diretamente uma URL (ex.: /manutencao, /relatorios, /configuracoes) com a sessão ativa, o cabeçalho mostra "Acesso Clínica", a página fica em "Carregando..." e Configurações mostra só a aba Conta. Pelo menu funciona. Explique a causa provável (papel do usuário carregado depois da rota) e corrija com a menor mudança: aguardar o carregamento do usuário e do papel antes de renderizar as páginas protegidas, com um indicador de carregamento. Pronto quando recarregar (F5) qualquer página mantiver o nome, o papel e os dados corretos.

### FASE 2: alterações da plataforma

2.1 Modelo de dados dos setores (rode no modo Plan)

CONTEXTO: o app vai organizar tarefas por setor.
TAREFA: na entidade Tarefa, substitua o campo "área" por "setor", obrigatório, com os valores: bpo_financeiro, juridico, contabilidade_rh_ponto, recepcao, dra_leticia, dentistas, administrativo. Rótulos: BPO-Financeiro; Jurídico; Contabilidade-RH-Ponto; Recepção; Dra. Letícia; Dentistas (Dr. Naue, José, Cléo); Administrativo. Mantenha status (a_fazer, em_andamento, concluido), responsável, prazo, prioridade e data de conclusão. Atualize formulários e filtros que usavam área.
NÃO ALTERAR: Cotações, Manutenção e Rotinas.
PRONTO QUANDO: não é possível salvar tarefa sem setor e nenhuma tela cita a antiga "área".

2.2 Tarefas: página central

CONTEXTO: página Tarefas.
TAREFA: reorganize a página nesta ordem, de cima para baixo: (1) título e botão "Nova tarefa" (o formulário pede setor); (2) 7 botões grandes, um por setor, cada um com nome, nº de abertas e nº de atrasadas (vermelho), levando a /tarefas/<setor>; (3) blocos "Hoje" e "Atrasadas", de todos os setores, com o setor em cada item; (4) calendário de tarefas (mensal/semanal/diário) no fim da página, com filtro por setor. REMOVA desta página o Kanban de 3 colunas e a busca "Buscar tarefa".
NÃO ALTERAR: o componente do calendário e o alerta diário do sino.
PRONTO QUANDO: a página não exibe colunas A fazer/Em andamento/Concluído; cada botão abre o setor certo; o calendário é o último bloco.

2.3 Página de cada setor

CONTEXTO: botões de setor da página Tarefas.
TAREFA: crie a página /tarefas/:setor, reutilizando o Kanban atual, com: voltar para Tarefas; título do setor; busca "Buscar tarefa" e filtros (responsável, prioridade, apenas atrasadas) acima do Kanban; "Hoje" e "Atrasadas" só do setor; Kanban com 3 colunas (A fazer, Em andamento, Concluído), arrastar e soltar, e os checkboxes de movimento rápido (em A fazer: Em andamento/Concluído; em Em andamento: A fazer/Concluído; em Concluído: A fazer/Em andamento); concluídas há mais de 1 mês saem do quadro e ficam no botão "Tarefas concluídas" com busca por mês, dia e texto. No setor Dentistas, mostre chips de filtro: Todos, Dr. Naue, José, Cléo. Mobile: colunas empilhadas.
Permissões: Supervisão cria, edita e exclui; Clínica move só as próprias.
NÃO ALTERAR: regras de arquivamento já existentes, cores dos cartões.
PRONTO QUANDO: uma tarefa criada no setor Recepção só aparece em Recepção, no Painel e no calendário; no setor Dentistas o chip "José" filtra corretamente.

2.4 Painel com dashboard

CONTEXTO: página Painel, usada pela Supervisora para acompanhar demandas e soluções.
TAREFA: transforme o Painel em dashboard com Recharts, gráficos de barras. Topo: filtro de período (7, 30, 90 dias) e setor. Cartões: Demandas abertas, Criadas no período, Resolvidas no período, % resolvidas no prazo, Atrasadas, Tempo médio de solução (dias). Gráficos: (1) Demandas por dia (barras agrupadas: criadas x resolvidas, últimos 14 dias); (2) por semana (8 semanas); (3) por mês (6 meses); (4) por setor (barras horizontais: abertas, atrasadas, resolvidas); (5) Resolvidas por responsável; (6) Manutenção por status e por natureza; (7) Cotações por status. Abaixo, listas "Atrasadas mais antigas" (top 5) e "Hoje". Cores: bronze #A8773A, petróleo #10303E, verde, âmbar, vermelho. Estado vazio amigável quando não há dados. Clicar numa barra de setor abre /tarefas/<setor>.
NÃO ALTERAR: menu, timbrado, cores gerais.
PRONTO QUANDO: com 3 tarefas de teste os gráficos mostram os números certos; sem dados, aparecem vazios sem erro; funciona no celular.

2.5 Supervisão

CONTEXTO: menu Supervisão.
TAREFA: (a) Gestão de pessoas: a Ana Paula e a Dra. Letícia adicionam, editam e inativam pessoas (nome, função, setor, e-mail opcional, acesso Supervisão ou Clínica); essas pessoas alimentam os responsáveis de tarefas, manutenção e rotinas. (b) Indicadores: por pessoa e por setor, com concluídas em 30 dias, % no prazo, em aberto e atrasadas, em barras. (c) Rotinas: responsável escolhido na lista de pessoas ativas.
NÃO ALTERAR: checklists existentes.
PRONTO QUANDO: uma pessoa nova aparece como opção de responsável e nos Indicadores; o master não aparece.

---

## 3. Correções: tela branca e limite de requisições

3.1 Diagnóstico da tela branca (modo "não altere nada")

Não altere nada ainda. A pré-visualização do app abre em tela branca. O console mostrou: TypeError: Cannot read properties of undefined (reading 'Hidráulica'). O esperado é o app abrir normalmente no Painel. Explique a causa provável, liste os arquivos envolvidos (procure usos de um objeto indexado por categoria de manutenção, ex.: cores/ícones/config[categoria]) e proponha a menor correção possível, que não mexa nos dados nem no visual.

3.2 Correção

Corrija a tela branca do Painel, mudando só o necessário. Em src/lib/painel.js, faça contarPor aceitar o mapa de rótulos como opcional (padrão objeto vazio) e usar rotulos?.[chave] ?? chave. Confira em src/pages/Painel.jsx e src/components/manutencao/DashboardManutencao.jsx se algum outro acesso indexado por categoria, status ou setor (cores, ícones, rótulos) também precisa de fallback, e proteja esses acessos. Não altere dados, layout nem cores. Pronto quando: o Painel abre sem tela branca, os gráficos de Manutenção por natureza mostram Hidráulica, Elétrica, Predial e Equipamentos, e uma categoria nova não derruba a página.

3.3 Limite de requisições (erro enviado pelo próprio editor)

Base44Error: Rate limit exceeded: entity_list allows 70 requests per 60s for each caller of this app. Retry after 5s. (Pedido: "please help me fix these errors"). Resultado: consultas com nova tentativa única após 5 s e cache de 30 s do timbrado.

---

## 4. Quadro "Analisar propostas com IA" em Cotações

Na página Cotações, adicione dentro do detalhe de cada cotação um quadro 'Analisar propostas com IA'. Objetivo: a Ana Paula cola o texto das propostas recebidas dos fornecedores (WhatsApp, e-mail, PDF em texto) e o sistema monta e lança os 5 menores preços na cotação. Faça assim: 1) Quadro com caixa de texto grande (máx. 8000 caracteres, com contador), botões 'Analisar com IA' e 'Limpar', e estados vazio, carregando e erro com mensagem clara. 2) Crie uma função de backend 'analisarPropostas' que valida o usuário logado e só aceita os perfis Supervisão e master, recebe o texto e o id da cotação, chama a IA integrada (InvokeLLM) com resposta em JSON e devolve uma lista com: fornecedor, item, quantidade, valor unitário, valor total, forma de pagamento, prazo de entrega e observação. A IA deve usar somente o que está no texto: nunca inventar valor, fornecedor ou prazo; campo ausente fica vazio e a linha é marcada 'revisar'. A chamada da IA não pode ser feita direto do navegador. 3) Mostre uma prévia em tabela editável, agrupada por item e ordenada do menor para o maior valor total, com os 5 mais baratos destacados e os demais em 'Fora do top 5'; fornecedor repetido no mesmo item fica só com a menor proposta. 4) O botão 'Lançar os 5 mais baratos' só habilita depois que a Ana confirmar a prévia e grava na cotação atual (até 5 fornecedores por item, com valor, forma de pagamento e prazo), perguntando antes de substituir propostas já lançadas manualmente. 5) Não altere: comparativo, mensagem ao BPO (saudação por horário e pagamento em caixa suspensa), PDF com timbrado, arquivo e as demais telas. 6) Visual no mesmo padrão do app e responsivo no celular. Pronto quando: colar 3 propostas de 2 itens gera prévia ordenada; o lançamento preenche a cotação com os 5 menores por item; texto sem valor gera aviso 'revisar' em vez de número inventado; e um usuário de perfil Clínica não consegue chamar a função.

---

## 5. Outros prompts de ajuste (resumo literal)

5.1 Logo, timbrado e calendário
- Incluir o logo original em todos os locais de logos.
- Corrigir o papel timbrado (usado no cabeçalho e rodapé dos PDFs de cotações e relatórios) com e-mail, WhatsApp, site e endereço da unidade Alphaville.
- Incluir calendário vivo mensal na página Tarefas, com todas as tarefas em cada dia e botão para visão mensal, semanal ou do dia.

5.2 Kanban compacto
- Colunas A fazer, Em andamento e Concluído menos extensas: A fazer e Em andamento só com título e data; Concluído só com o título.

5.3 Lote de ajustes (logo, senha, recorrência, PDF, acessos, orçamentos)
- Logo em branco, PNG com fundo transparente, também nos relatórios.
- Password Visibility Toggle e "Esqueci minha senha".
- Clicar em dia vazio do calendário abre nova tarefa.
- Tarefa recorrente: semanal, 15 dias, mensal, bimestral, trimestral, semestral ou anual.
- Incluir "Compras" nas áreas do Kanban.
- Cores: atrasadas em vermelho, a fazer em verde, concluídas em azul.
- PDF: cabeçalho conforme modelo anexo; rodapé apenas "Instituto Rogério Penna · Unidade Alphaville · Documento gerado pelo sistema de gestão - Página 1 de 2"; sem campos de assinatura; nome de quem está logado como autenticação de impressão; numeração de emissão a cada relatório, iniciando em 00001.
- Acessos: botão para bloquear acesso e arquivar bloqueados.
- Manutenção: dentro de cada item aberto, 5 opções de orçamento com valores e formas de pagamento.

5.4 Importação de planilhas
- "incluir esses dois orçamentos e cotação na página" (duas planilhas Excel: demandas de RH/Administrativo e orçamentos de um consultório). Resultado: 22 demandas viraram tarefas e o comparativo virou cotação com 5 fornecedores.

5.5 Cotações: lado a lado e PDF consolidado
- Colocar a cotação do robô de limpeza e a do RTU Peroxy lado a lado no dashboard de cotações, e exportar PDF que consolide todos os itens da cotação mantendo o layout oficial com cabeçalho e rodapé da IRP.

5.6 Automação de alertas
- Criar uma automação que envie notificação no painel sempre que uma nova cotação for cadastrada ou precisar de aprovação.

5.7 Pendências e homologação
- Atualizar zod para ^4.6.7 (vulnerabilidade apontada pela varredura de segurança); exigir data antes de concluir manutenção; mensagem ao BPO personalizada por status (aberta, em análise, aprovada, concluída); importação de planilhas com prévia editável de erros; gráficos e cartões de manutenção refletindo os filtros ativos.
- "VERIFICAR PENDÊNCIAS DO PROMPT QUE NÃO FORAM FINALIZADAS, VERIFICAR O CHAT".

5.8 Arquivar antes de excluir
- "CONFIRA SE AS INFORMAÇÕES ESTÃO SENDO EXCLUÍDAS OU ARQUIVADAS. PRETENDEMOS QUE ANTES DE EXCLUIR ELAS SEJAM ARQUIVADAS." Decisão: arquivar sem excluir; a exclusão definitiva é manual, dentro do Arquivo.

5.9 Compatibilidade mobile (WebView)
- Modo escuro (.dark em src/index.css); barra inferior fixa abaixo do breakpoint md (Painel, Tarefas, Cotações, Manutenção); áreas seguras (env safe-area-inset); select-none nos controles; scrollbars ocultas no mobile e alvos de toque de 44px; seção "Excluir conta" em Configurações com confirmação dupla.

5.10 Logo dourado
- "colocar o logo da plataforma na cor dourada" e depois "não é para alterar o logo, é apenas para aplicar a cor dourada" (aplicado na tela de entrada e no menu, sem alterar o arquivo da logomarca).

5.11 Limpeza de dados de teste em duas etapas
- Etapa 1: levantamento por data de criação anterior a 13/10/2026, sem apagar nada; Etapa 2 somente após a resposta "CONFIRMO". Resultado: nenhum registro anterior à data de corte.

---

## 6. Pendente: Parte 2 (ainda não enviada ao Base44)

CONTEXTO: app Gestão IRP. Ajustes finais de mobile e manutenção.
TAREFA: (a) Ícone: o ícone do app no celular aparece em branco. Gerar favicon, apple-touch-icon e manifest com a logomarca PENNA sobre fundo sólido azul-petróleo (#10303E), em PNG 180, 192 e 512, usando o "Logo do aplicativo" das Configurações. (b) Manutenção: o status "Aguardando peça" passa a exigir a data prevista de chegada da peça (criar, editar e importar planilha). (c) Responsáveis: substituir "Rafael Lima" nas duas requisições de Manutenção por um membro real da equipe e restringir o campo responsável à lista de Gestão de pessoas (pessoas ativas).
NÃO ALTERAR: dados existentes, layout, cores e demais telas.
PRONTO QUANDO: o ícone aparece com a logo no celular; não é possível salvar "Aguardando peça" sem a data; nenhuma requisição cita "Rafael Lima".
