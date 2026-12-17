---
name: inserts-pedido-imposto
description: Gera INSERTs de IBS e CBS na tabela pedido_imposto (Reforma Tributária, VT/Oracle) a partir de linhas da tabela PEDIDO coladas pelo usuário (TAB, sem cabeçalho) ou de pares pedido/taxa. Use quando o usuário pedir massa/INSERTs para pedido_imposto.
---

# INSERTs de IBS/CBS na pedido_imposto

## Regras
- Gerar **apenas** as linhas `IBS` e `CBS` (sem ISS).
- Alíquotas padrão: **IBS 0,10** e **CBS 10,98**. Se o usuário informar outras, use as dele (`--aliq-ibs` e `--aliq-cbs`).
- Cálculo (US 1747321): ISS = taxas × 2% → base = taxas − ISS → IBS = base × aliq_IBS; CBS = base × aliq_CBS. Arredondar cada valor para 2 casas, HALF_UP.
- Taxas = `VL_VLTAXA_PED` (24ª coluna da PEDIDO).
- **Bolsa de crédito** (`FL_PEDTIP_PED = 'C'`) ou pedido com taxas = 0: usar taxa aleatória > 0 e não muito alta (padrão 10,00 a 300,00). As alíquotas continuam as mesmas.

## Layout da PEDIDO (ordem da DDL, 72 colunas)
Posições relevantes (1-based): 1 `ID_PEDIDO_PED`, 3 `FL_PEDTIP_PED`, 4 `ID_PEDTIP_PTP`, 6 `ID_EMPRES_EMP`, 24 `VL_VLTAXA_PED`, 26 `VL_PEDIDO_PED`, 39 `FL_STATUS_PED`, 40 `FL_CDFASE_PED`, 41 `FL_GERANF_PED`, 51 `FL_BOLSAC_PED`.

Ordem completa: ID_PEDIDO_PED, ID_EMPSIS_EMP, FL_PEDTIP_PED, ID_PEDTIP_PTP, ID_TCANAL_TCN, ID_EMPRES_EMP, ID_CONTAT_CNT, ID_ENDFAT_END, ID_ENDCOB_END, ID_PEDUSU_PED, DT_PEDIDO_PED, ID_FECUSU_PED, DT_FECHAM_PED, ID_VENUSU_PED, QT_VENCOM_PED, ID_REPUSU_PED, QT_REPUSU_PED, QT_TAXSER_PED, QT_TAXFIN_PED, QT_DESCON_PED, VL_PRODUT_PED, VL_CUSTOS_PED, VL_SERVIC_PED, VL_VLTAXA_PED, VL_DESCON_PED, VL_PEDIDO_PED, VL_VLPAGO_PED, CD_FORPGT_PED, NM_CAMPAN_PED, DS_OBSERV_PED, DS_SERVIC_PED, ID_TRANSP_EMP, DT_PREPAG_PED, DT_PAGAME_PED, DT_PREENT_PED, DT_ENTREG_PED, CD_MOEDAS_MOE, VL_TOTCUS_PED, FL_STATUS_PED, FL_CDFASE_PED, FL_GERANF_PED, FL_IMPBOL_PED, DT_INIUTI_PED, DT_FIMUTI_PED, CD_QUEBRA_PED, CD_ORDENA_PED, QT_ANTECI_PED, DS_CONCOM_PED, ID_EMPDIS_EMP, DT_PRGENT_PED, FL_BOLSAC_PED, ID_TELEFO_TEL, ID_PEDPAI_PED, ID_PEDPRC_PED, DT_ATUALI_PED, DT_CANCEL_PED, DT_EXPIRA_PED, ID_PEDVEND_PED, DT_LIBERA_PED, VL_RETIMP_PED, FL_COBCAN_PED, DT_PRECRE_PED, DT_PEDLOG_PED, FL_STAREC_PED, CD_PEDOPE_PED, FL_STSJBB_JBB, FL_ATRPAP_PED, FL_PEDPOR_PED, CD_MODALI_TIT, CD_TIPPIX_TIT, DS_CHAPIX_TIT, ID_STABAL_STA.

## Como gerar
1. Salve as linhas coladas **exatamente como vieram** (preservando os TABs, inclusive campos vazios) em um arquivo temporário no scratchpad.
2. Execute (use `rtk proxy` se o hook RTK estiver ativo):
   ```bash
   python3 ~/.claude/skills/inserts-pedido-imposto/gerar_inserts.py <arquivo> [--aliq-ibs 0.10] [--aliq-cbs 10.98] [--taxa-min 10] [--taxa-max 300]
   ```
   Também aceita linhas `id_pedido;vl_vltaxa` quando o usuário passar só pedido e taxa.
3. Confira o resumo: o campo da coluna 24 deve bater com a soma das taxas que aparecem nas colunas vizinhas (por exemplo, a descrição dos serviços). Se o número de colunas não fechar (TABs perdidos na colagem), mapeie manualmente pela ordem acima e calcule com a mesma regra.
4. Entregue ao usuário:
   - uma tabela curta: pedido | tipo | taxas | base | IBS | CBS (indicando qual taxa foi aleatória);
   - o bloco SQL com os INSERTs + `COMMIT;`;
   - o SELECT de pré-checagem abaixo, pois a chave única `(ID_PEDIDO_PED, CD_TIPIMP_PIM)` derruba o INSERT se já houver linha:
     ```sql
     SELECT id_pedido_ped, cd_tipimp_pim, vl_impost_pim FROM pedido_imposto WHERE id_pedido_ped IN (...);
     ```

## Tabela pedido_imposto
`ID_PEDIMP_PIM` NUMBER(10) PK (sequence `SQ_PEDIDO_IMPOSTO`, sem trigger), `ID_PEDIDO_PED` NUMBER(10) FK, `CD_TIPIMP_PIM` VARCHAR2(10), `VL_BASE_PIM` NUMBER(15,2), `VL_ALIQUO_PIM` NUMBER(9,2), `VL_IMPOST_PIM` NUMBER(15,2), `DT_CALCUL_PIM` TIMESTAMP(6). Todos NOT NULL.
