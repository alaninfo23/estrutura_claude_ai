# Worklog — QA Squad Marte

Registro automático de atividades significativas realizadas pelo Claude Code neste workspace.

---

## 2026-12-14 — Cenários BDD US 1800278: Banner da Reforma Tributária no Portal 1.0

**Atividade:** BDD
**Escopo:** US 1800278 — [Portal 1.0] Exibir banner da Reforma Tributária com link para o FAQ (770 x 410 px), no mesmo espaço do banner da Recarga Certa
**Resultado:** Planilha `.xlsx` com 13 cenários em `.claude/docs/test_cases/us-1800278-banner-reforma-tributaria-portal-1-0.xlsx`, cobrindo os 13 CAs: dois banners alternando no período, só Recarga Certa fora do período (sem indicadores), Recarga Certa sem alteração, alternância de 5 s, troca manual pelos indicadores, clique na imagem abrindo o FAQ em nova aba, imagem com falha removida, extremos do período, fora do período, arte 770x410 sem corte, menu/rodapé inalterados, acessibilidade ("Banner 2 de 2" + alt) e datas por ambiente. Texto refeito para espelhar fielmente os 16 cenários de referência da US 1799290 (mesmo ritmo de frase e expressões), a pedido do usuário. Validação BDD OK
**Pendências:** Refinamento técnico no wiki (US-1800278 em `/Squad-Marte-🌕/...`) **não foi acessível** — a API devolve 404 por causa do emoji no nome da pasta; cenários montados só a partir da US. Pré-condição assumida como "a empresa é do portal 1.0", espelhando o "atributo de portal 2.0" da US 1799290 — confirmar se o portal 1.0 é o padrão (empresa sem o atributo de 2.0). **Lacuna levantada:** a US não define regra de elegibilidade do banner da Recarga Certa (só diz que permanece "como hoje", sem alteração) nem o caso "só o banner da Reforma" (empresa sem Recarga Certa, dentro do período) — o espelho do CA-11; confirmar com PO/dev, pois afeta os cenários 1, 3, 4, 5 e 7, que assumem os dois banners sempre presentes

---

## 2026-12-09 — Cenários BDD US 1799290: Carrossel de avisos na home (Reforma Tributária)

**Atividade:** BDD
**Escopo:** US 1799290 — [Portal 2.0] Modal único com carrossel na home (aviso de reajuste + slides da Reforma Tributária com link para o FAQ)
**Resultado:** Planilha `.xlsx` com 17 cenários em `.claude/docs/test_cases/us-1799290-carrossel-de-avisos-na-home.xlsx`, partindo da análise consolidada com o usuário. Cobertura: modal com 2 slides (reajuste no 1º), só Reforma, alternância automática de 5 s, troca manual, FAQ em nova aba, 1 slide sem controles, reabertura por login, troca de empresa na mesma aba, nenhum slide, reajuste sem conteúdo/erro, imagem quebrada, extremos de data, fora do período, arte 580x309 sem corte, só o botão Fechar fecha, acessibilidade e regressão do modal antigo. Validação BDD (Dado que/Quando/Então) OK. Caminho de teste padronizado após revisão com o QA: login no portal → abrir empresa com atributo Portal 2.0 → a home já abre, e é nela que o modal aparece; nos cenários de interação com o modal já aberto, esse caminho entra no "Dado" e o "Quando" fica com a ação testada
**Pendências:** Cenário 12 traz nota explícita de que as datas de SIT/HML serão alinhadas e ajustadas depois; suporte a 5 slides não é testável hoje (só 2 slides existem — reajuste e Reforma); gerador em `tmp/gen_bdd_us1799290.py` (o `docs/test_cases/gen_bdd.py` citado na regra não existe no repositório)

---

## 2026-12-09 — Análise da US 1799290: Carrossel de avisos na home com banner da Reforma Tributária

**Atividade:** Análise de US
**Escopo:** US 1799290 — [Portal 2.0] Modal único com carrossel na home (aviso de reajuste + slides da Reforma Tributária com link para o FAQ). Front Angular; `app-banner-home-modal`, `HomeComponent`, `login.service.logout()`, datas `BANNER_REFORMA_DATA_*` no `config.json`
**Resultado:** Resumo analítico cruzando US (rev. 32, 15 CAs), wiki de refinamento 74441 e os 2 comentários da US. Mapeados 20 cenários agrupados por risco (principal/alternativo/negativo/limite/regressão) e 11 dúvidas. Confirmado no comentário de 07/12 que a instrumentação GTM (§6.4) **sai desta US** (vai para a 1799291) e que o `tagId` foi retirado do modelo/config, tornando a §5.2 da wiki obsoleta
**Pendências:** Resolvidas pelo usuário — a **US é a fonte de verdade** sobre o refinamento. D1 rotação automática de 5 s confirmada (com retorno ao primeiro slide); D3 arte 580x309 sem distorção nem corte; D4 suporte a 5 slides, mas hoje só 2 (reajuste + Reforma); D6 PDF do FAQ em nova aba com o modal aberto; D9 volta ao primeiro após o último slide. Detalhes técnicos retirados dos cenários: GTM/`tagId` (dúvida 2), timeout de 5 s (7) e internos do `PUT` (8) — mantidos apenas os efeitos observáveis. D5 (datas de SIT/HML) permanece **explícita como nota dentro do cenário de datas**, a alinhar e ajustar depois. Escopo restrito a esta US (2.0); 1800278 e 1799291 fora

---

## 2026-12-08 — Validação com o dev sobre o arquivo SPED VT-RETENCOES-PUBLICAS

**Atividade:** Investigação
**Escopo:** US 1747962 — cenário do SPED VT-RETENCOES-PUBLICAS (posições 84-100 e 101-117)
**Resultado:** Dúvida sobre o arquivo conter PIS/COFINS esclarecida com o dev Matheus: abrindo a View, confirmou que os campos existem e carregam o **total** de PIS e COFINS retido — o nome do campo é "parcela", mas o conteúdo é o total. Bate com o layout documentado no wiki SPED (§6.5). Ele acrescentou que a rotina SPED lê **notas do mês anterior** à execução, que precisa do pedido + OPOPS (nota criada) e que a View não foi alterada nesta US — o arquivo muda por reflexo dos valores da `NOTA_FISCAL`
**Pendências:** Acrescentar no procedimento dos cenários do SPED a linha sobre o período lido (mês anterior por padrão); confirmar com o dev se a OPOPS basta ou se a nota precisa estar gerada; decidir entre rodar com período manual, alterar a data de emissão da nota ou usar massa do mês passado

---

## 2026-12-08 — Execução dos cenários de retenção da US 1747962 (pedidos 6215729 e 6215730)

**Atividade:** Investigação
**Escopo:** US 1747962 — cenário 4 (retenção do pedido sem PIS/COFINS), pedido 6215729
**Resultado:** Planilha de cálculo `.claude/docs/us-1747962-calculo-retencao-pedido-6215729.xlsx` (fórmulas vivas, base editável, conferência automática do valor lido) e validação em dois pedidos. Pedido 6215729: `VL_RETIMP_PED` = 1,9778 com base 34,10. Segundo pedido (6215730): base (`vl_vltaxa_ped`) 1.350,70 e `VL_RETIMP_PED` = 78,3406, batendo exatamente com CSLL 13,5070 + IR 64,8336 — confirma PIS (8,7796) e COFINS (40,5210) fora da retenção e CSLL/IR mantidos. A base é o campo Vlr. Taxa (`vl_vltaxa_ped`), confirmada pelo valor do banco nos dois casos
**Pendências:** Cenário 5 (RCRET) ainda sem execução — falta ler `VL_RETIMP_PED` antes e depois da rotina; planilha do Gemini precisa receber o valor lido (78,3406) e ter o Status do bloco de conferência recuperado; os valores informados não fecham (7.617,36 + 1.350,70 = 8.968,06 ≠ Vlr. Pedido 8.902,95, diferença de 65,11)

---

## 2026-12-08 — Cenários BDD US 1747962: Extinção de PIS/COFINS na NF (empresa mista)

**Atividade:** BDD
**Escopo:** US 1747962 — [RT-Emissão][VT] Parar de calcular PIS e COFINS a partir de 01/01/2027 (empresas ECONOMIA MISTA)
**Resultado:** Planilha `.xlsx` com 12 cenários em `.claude/docs/test_cases/us-1747962-parar-calculo-pis-cofins-nota-fiscal.xlsx`, cobrindo: nota (Reforma zera / Legado calcula), regime (AUTO antes e depois da data, virada de regime), retenção nos dois momentos (cálculo do pedido e RCRET) e SPED (VT-RETENCOES-PUBLICAS zerado, os 9 arquivos sem erro, regressão legado). Versão final enxugada pelo próprio usuário a partir dos 15 casos gerados — saíram rollback (CA-8), parâmetro ausente/inválido e taxa zerada
**Pendências:** Cenário 4 ajustado de AUTO (dataReforma 01/01/2027) para REFORMA_TRIBUTARIA, alinhado ao cenário 5 — com AUTO ele não rodava antes de 01/01/2027; CA-8 (rollback) ficou sem cenário próprio por decisão do usuário; obter o SQL de `V_ARQUIVO_EFD_RETENCOES` para o cenário 9

---

## 2026-12-08 — Análise da US 1747962: Extinção de PIS/COFINS na NF (empresa mista)

**Atividade:** Análise de US
**Escopo:** US 1747962 — [RT-Emissão][VT] Parar de calcular PIS e COFINS a partir de 01/01/2027 (empresas ECONOMIA MISTA) — `CRM_NFISCALPED`, retenção do pedido/RCRET e SPED VT-RETENCOES-PUBLICAS
**Resultado:** Resumo analítico com 9 CAs mapeados, 31 cenários agrupados por tema e 12 dúvidas. Levantados o código da função PL/SQL `crm_rt_modelo_vigente(p_dt_emissao)` e o `UPDATE` da nota (refinamento técnico no wiki), a fórmula da retenção `vl_vltaxa_ped × (PIS+COFINS+CSLL+IR)/100`, as posições 46-62/84-100/101-117 do VT-RETENCOES-PUBLICAS e a lista das 13 empresas ECONOMIA MISTA (EMGEPRON é a única com pedido, 18/07/2014)
**Pendências:** D1 (regime fixo ignora a data de emissão → risco de zerar nota de 2026 em retificação), D3 (SPED não é citado no refinamento; obter SQL da view), D4/D5 (vigência 31/01/2027 da US 1759328 × corte 01/01/2027 e comentário da PO de 12/11), D8 (cache 60 min só no resolver Java). US com `Bloqueado=true` (Ambiente - Homologação) e Devbox (1784672) em `To do`

---

## 2026-12-07 — Cenários BDD US 1748221: Log de inclusão e alteração de alíquotas

**Atividade:** BDD
**Escopo:** US 1748221 — [RT-Emissão][VT] Registrar log das ações da tela Tributário > Alíquotas (Consulta de logs)
**Resultado:** Planilha `.xlsx` com 3 cenários em `.claude/docs/test_cases/us-1748221-log-aliquotas-consulta-logs.xlsx`, partindo dos 2 cenários já aprovados e incorporando os 2 complementos pedidos pela PO: (1) inclusão com Vigência Final preenchida exibindo-a no detalhe do log; (2) alteração em evidência única de Descrição, Crédito, Débito e Vigência Inicial com Valor Anterior/Novo de cada um. O cenário aprovado de Vigência Final foi mantido como terceiro caso
**Pendências:** Validar com a PO se o detalhe do log deve exibir apenas os campos alterados (linhas dinâmicas) ou todos os campos do registro

---

## 2026-12-03 — Cenários BDD US 1798096: IBS e CBS no relatório Obrigações VT

**Atividade:** BDD
**Escopo:** US 1798096 — [RT-Contábil][VT] Exibir IBS e CBS no relatório Obrigações Vale Transporte (tela, PDF e CSV) — rotina `ctb_relobrivt`
**Resultado:** Planilha `.xlsx` com 7 cenários (3 por saída — Tela/CSV/PDF — + 4 de valor/regra: sem imposto=0,00, apenas um tributo, exemplo numérico da US, consistência entre saídas) em `.claude/docs/test_cases/us-1798096-ibs-cbs-relatorio-obrigacoes-vt.xlsx`. Recorte enxugado a pedido do usuário: validações agrupadas por saída em vez de um cenário por validação
**Pendências:** Confirmar com o PO se o período vazio exibe 0,00 ou vazio no CSV; validar se o consumidor do CSV suporta o deslocamento de 2 posições

---

## 2026-12-03 — Análise da US 1798096: IBS e CBS no relatório Obrigações VT

**Atividade:** Análise de US
**Escopo:** US 1798096 — [RT-Contábil][VT] Exibir IBS e CBS no relatório Obrigações Vale Transporte (tela, PDF e CSV) — rotina `ctb_relobrivt`
**Resultado:** Resumo analítico com 9 CAs mapeados, 20 cenários agrupados por risco e 10 dúvidas. Validado o anexo CSV modelo (2.714 linhas): colunas L/M confirmadas entre Vl.Benef e Vl.Tot.CBSS (que vai para N), 30 linhas de pedido e 2.681 de operadora zeradas, somas de referência IBS 1.520,44 e CBS 170.289,00
**Pendências:** D1 (Vl.Pedido × Vl.Tot.CBSS), D2 (consumidores do CSV vs deslocamento de 2 posições), D5/D6/D7 (granularidade, sem-registro × zero, arredondamento do rodapé) e D9 (massa em HML)

---

## 2026-11-30 — Análise da US 1748221: Log das ações da tela Tributário > Alíquotas

**Atividade:** Análise de US
**Escopo:** US 1748221 — Registrar log de inclusão/alteração de alíquotas (CBS, IBS) na Consulta de logs do CRM
**Resultado:** Resumo analítico completo com 9 CAs mapeados, 14 cenários propostos (fluxos principal/alternativo/negativo/limite/regressão), 7 dúvidas (incluindo PND1 fallback de IP, atomicidade tx, regra de percentual imutável) e 8 recomendações de cobertura priorizadas por risco
**Pendências:** Depende da US 1739644 (save + colunas de vigência); validar fallback do IP (PND1) com o time dev; confirmar regra de percentual imutável com o PO

---

## 2026-11-23 — Geração BDD US 1758398: Vigência de alíquotas COFINS/PIS no SPED

**Atividade:** BDD
**Escopo:** US 1758398 — `crm_rt_aliq`, `V_ARQUIVO_EFD_COMPL_ITEM_NF`, `V_ARQUIVO_EFD_DEVOL_TARIFA`
**Resultado:** Planilha `.xlsx` com 29 cenários (11 Integrado + 18 Unitário) salva em `_pace-output/qa/cenarios-teste-1758398-aliquotas-vigencia-sped.xlsx`
**Pendências:** Validar posições do layout SPED no arquivo SMB; confirmar status da US 1739644 (pré-req)

---

## 2026-11-23 — Análise da US 1758398: Vigência de alíquotas COFINS/PIS no SPED

**Atividade:** Análise de US
**Escopo:** US 1758398 — `V_ARQUIVO_EFD_COMPL_ITEM_NF` e `V_ARQUIVO_EFD_DEVOL_TARIFA`
**Resultado:** Resumo analítico completo com CAs, roteiro devbox (VT-DEVOLUCOES-TARIFA e VT-COMPL-ITEM-NFISCAL), fórmulas de cálculo, 12 cenários de borda e 7 dúvidas/riscos mapeados
**Pendências:** Confirmar status da US 1739644 (pré-req); obter layout SPED para validação de posições no arquivo SMB; decidir se retificação de período antigo entra nesta sprint

---

## 2026-11-23 — Geração de INSERTs massa de teste contabilização IBS/CBS

**Atividade:** Script SQL utilitário
**Escopo:** Pedidos 6215240/41/43/45/46/47/27/28/29/30 — massa para TCs de contabilização IBS/CBS
**Resultado:** Script `inserts_contabilizacao_ibs_cbs.sql` criado em `.claude/skills/inserts-pedido-imposto/` com 17 INSERTs cobrindo 10 cenários (IBS+CBS, apenas IBS, apenas CBS, alíquotas zeradas, alíquota customizada 5%)
**Pendências:** Executar SELECT de pré-checagem antes de rodar os INSERTs no ambiente

---

<!-- Entradas mais recentes primeiro -->

## 2026-11-19 — Cenários BDD revisados: US 1739648 — Contabilização CBS/IBS no VT

**Atividade:** BDD
**Escopo:** US 1739648 — [RT-Emissão][VT] Ajustar lançamentos contábeis e envio ao SAP com CBS e IBS
**Resultado:** 11 cenários BDD (revisados) em `.claude/docs/test_cases/us-1739648-contabilizacao-cbs-ibs.xlsx` — reescrita para remover jargão técnico de BD e posições de arquivo; cenários 1+2 (legado/zerado) fundidos; linguagem orientada a negócio mantendo contas e valores. Coexistência ISS/IRRF/CSLL confirmada pela LT.

---

## 2026-11-18 — Análise US 1739648: Contabilização CBS/IBS no VT

**Atividade:** Análise de US
**Escopo:** US 1739648 — [RT-Emissão][VT] Ajustar lançamentos contábeis e envio ao SAP com CBS e IBS
**Resultado:** Resumo analítico completo cruzando 3 fontes (US, Wiki Refinamento Técnico 72219, Wiki Layout SAP FI-GL 72217); mapeados 16 CAs, fluxo de rotinas (OPOPS → CRM_CTB_PROC_RPS → LCTB), regras de ctb_razao (40/50), layout posicional do registro 3 e 18 cenários a cobrir
**Pendências:** 7 dúvidas abertas (reprocessamento sem idempotência, diferença R$0,01 tributário, CAs A/B a remover, disponibilidade de pedido_imposto em HML)

---

## 2026-11-16 — Criação da Skill: gerar-arq-evidencia-com-base-nos-testes

**Atividade:** Configuração
**Escopo:** Skill 4 — geração de arquivos de evidência de teste (.docx)
**Resultado:** Criado `skills/gerar-arq-evidencia-com-base-nos-testes/SKILL.MD` com suporte a dois modos (xlsx ou prompt), script Python de geração via `shutil.copy2`, nomenclatura `01 - Título.docx` e salvamento em `docs/arquivos_evidencia_test_cases/`

---

## 2026-11-10 — Análise de QA: US 1747321 — [RT-Emissão][VT] [Base sem ISS] Calcular e guardar IBS/CBS

**Atividade:** Análise de US
**Escopo:** US 1747321 — Cálculo e persistência de IBS/CBS sobre total das taxas menos ISS (Reforma Tributária)
**Resultado:** Resumo analítico entregue: regras de negócio, alíquotas por período, exemplo canônico de cálculo, 12 cenários BDD mapeados agrupados por risco, 6 pontos de atenção levantados (ponto em aberto sobre arredondamento do total consolidado — 11,07 vs 11,08 — pendente confirmação do Tributário; dependência de parametrização de vigências no CRM; decisão Caminho A vs B entre US 1747321 e 1765091).
**Pendências:** Aguardar confirmação do Tributário sobre regra de arredondamento do total consolidado antes de fechar cenários de asserção.

---

## 2026-10-26 — Collection Postman gerada: VT-Colaboradores

**Atividade:** Postman
**Escopo:** US VT-Colaboradores — endpoints GET /beneficiaries, POST /beneficiaries, PATCH /beneficiaries/{id}
**Resultado:** Collection Postman v2.1 gerada com 29 cenários (34 requisições), scripts de teste por status code e variáveis de ambiente declaradas. Arquivo: `.claude/docs/postman/vt-colaboradores.postman_collection.json`
**Pendências:** Preencher variáveis companyId, workAddressId e beneficiaryId com valores do ambiente antes de executar. Cenário 18 (BEN-002, BEN-003, BEN-004) requer saleCodes específicos do ambiente.

---

## 2026-10-19 — Cenários BDD atualizados para V2: [BE] Registrar Aceite da Rota (US 2 — Portal do Colaborador Fase 5)

**Atividade:** BDD
**Escopo:** US 2 — Registrar aceite da rota — revisão com Spike V2 (wiki #70342)
**Resultado:** 16 cenários reescritos para o endpoint V2 (`/v2/.../approvals`); endpoint e body corrigidos (body vazio, header X-Logged-User-Id obrigatório); HTTP codes resolvidos (403/409 confirmados); cenários 12 e 13 (termVersion) removidos; cenários 13-15 de validação de header/path adicionados. Divergência identificada: FL_ACEITA_RTR e DT_ACEITA_RTR presentes na US mas ausentes no Spike V2.
**Pendências:** 5 itens mapeados — campos FL_ACEITA_RTR/DT_ACEITA_RTR, status CR elegível, 200 vs 201, idempotência e histórico.

---

## 2026-10-16 — Cenários BDD revisados: [BE] Registrar Aceite da Rota (US 2 — Portal do Colaborador Fase 5)

**Atividade:** BDD
**Escopo:** US 2 — Registrar aceite da rota (Portal Colaborador Fase 5)
**Resultado:** 15 cenários BDD finais; removidos CR e CA (contestação não desenvolvida), títulos completos, "Então" com HTTP explícito. Cobertura: caminho feliz AP, idempotência, concorrência, rota finalizada sem aceite, isolamento de vínculo, sessão inválida, compra não finalizada, lista de produtos vazia, falha de economia e validações de payload/path. 7 pendências mapeadas.

---

## 2026-10-16 — Cenários BDD: Registrar Aceite da Rota (US 2 — BE)

**Atividade:** BDD
**Escopo:** US 2 — Registrar aceite da rota (Portal do Colaborador Fase 5)
**Resultado:** 17 cenários BDD escritos cobrindo caminho feliz (AP e CR), idempotência, concorrência, estados incompatíveis, isolamento de vínculo, sessão inválida, falha de cálculo de economia e validações de payload/path. 7 pendências de validação mapeadas com tag ⚠️.
**Pendências:** Confirmar contrato final do endpoint `/accept` (não existe no Swagger); validar HTTP codes para estado incompatível e IDOR; definir status resultante (F direto ou AC intermediário).

---

## 2026-10-16 — Configuração do worklog automático

**Atividade:** Configuração
**Escopo:** Workspace QA / CLAUDE.md / settings.local.json
**Resultado:** Criado `rules/worklog-update.md` com regra imperativa; permissão `Write(worklog.md)` adicionada ao `settings.local.json`; seção do CLAUDE.md reescrita para apontar para a regra. Worklog estava sempre vazio por falta de permissão explícita e instrução imperativa.
**Pendências:** Monitorar próximas sessões para confirmar que o registro acontece automaticamente.

---

## 2026-10-22 — Revisão e geração final de artefatos — VT-Roteirização

**Atividade:** BDD | Postman
**Escopo:** US VT-Roteirização — Solicitação e Acompanhamento de Roteirização de Colaboradores
**Resultado:** Revisão completa dos cenários BDD (mudança de validação síncrona para assíncrona no POST, remoção de cenários fora de escopo como CA/AC, adição de cenários de 401/403, AWAITING_APPROVAL e cancelamento 24h). Geração da collection Postman v2.1 com 52 requests e 31 variáveis em `.claude/docs/postman/vt-roteirizacao-solicitacao-e-acompanhamento.postman_collection.json`
**Pendências:** Confirmar código de erro para endereço de trabalho ausente (ROT-002 provisório). Confirmar status "CANCELLED" com Matheus.

---
