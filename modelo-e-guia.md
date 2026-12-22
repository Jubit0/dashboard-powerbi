# Modelo de dados e guia de montagem (Power BI Desktop)

## Tabelas (pasta `dados/`)

| Tabela | Papel | Linhas |
|---|---|---|
| `atendimentos_realizados` | fato — o que foi realizado | 240 |
| `cobrancas` | fato — o que foi cobrado/glosado | 236 |
| `procedimentos` | dimensão | 6 |
| `calendario` | dimensão de datas 2026 | 365 |

## Relacionamentos

```
procedimentos[codigo]        1 ──< atendimentos_realizados[procedimento]
procedimentos[codigo]        1 ──< cobrancas[procedimento]
atendimentos_realizados[id]  1 ──< cobrancas[atendimento_id]   (direção única)
calendario[data]             1 ──< atendimentos_realizados[data]
calendario[data]             1 ──< cobrancas[data]              (inativo se houver conflito; ativar via USERELATIONSHIP quando filtrar cobrança por mês)
```

Observação: existem 6 cobranças órfãs cujo `atendimento_id` não existe em
`atendimentos_realizados` — de propósito, é um dos achados do dashboard.
No Power BI elas aparecem como `(Em branco)` no lado do atendimento, e a
medida `Cobrancas Orfas Qtd` as conta com `ISBLANK(RELATED(...))`.

## Passo a passo (≈15 min)

1. Power BI Desktop → **Obter dados → Texto/CSV** → importar os 4 arquivos de `dados/`.
2. Em **Transformar dados**, conferir tipos: `data` como Data, `valor`/`valor_cobrado` como Número decimal, IDs como Inteiro.
3. Na exibição **Modelo**, criar os relacionamentos acima.
4. Marcar `calendario` como **tabela de datas** (Ferramentas de tabela → Marcar como tabela de datas → `data`).
5. Criar a tabela de medidas `_Medidas` e colar as medidas de [`medidas.dax`](medidas.dax), uma a uma.
6. Montar a página seguindo a prévia em `imagens/dashboard.png`:
   - 5 cartões: Atendimentos Realizados, Valor Realizado, Taxa de Cobranca %, Nao Faturado Valor, Valor Glosa
   - Gráfico de colunas agrupadas: eixo `calendario[ano_mes]`, valores Valor Realizado × Valor Cobrado
   - Gráfico de barras: eixo `procedimentos[descricao]`, valor Valor Realizado
   - Segmentações: `calendario[mes_nome]`, `procedimentos[descricao]`, `cobrancas[status]`
7. Formatar medidas de moeda como R$ e percentuais como %.
8. Salvar como `dashboard-conciliacao.pbix`.

## Valores esperados (conferência)

- Atendimentos Realizados: **240** · Valor Realizado: **R$ 47.290,68**
- Taxa de Cobranca %: **92,5%** (222 cobrados com par)
- Nao Faturados: **10 itens · R$ 2.194,42**
- Glosas: **8 · R$ 1.601,75** · Cobranças órfãs: **6**
