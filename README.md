# Dashboard Power BI — conciliação de faturamento

Projeto de portfólio em Power BI sobre o mesmo cenário do projeto
[conciliacao-sql](https://github.com/Jubit0/conciliacao-sql): uma clínica
fictícia que realizou **240 atendimentos** (jan–jun/2026) e precisa enxergar
quanto foi cobrado, quanto ficou sem faturar e quanto foi glosado.

> Dados 100% sintéticos. Nenhum dado real de paciente, empresa ou convênio.

![Prévia do dashboard](imagens/dashboard.png)

## O que o dashboard mostra

- **KPIs:** 240 atendimentos · R$ 47.291 realizados · taxa de cobrança de 92,5% · R$ 2.194 não faturados (10 itens) · R$ 1.602 em glosas (8)
- **Realizado × cobrado por mês** — onde a recuperação cai
- **Receita por procedimento** — ultrassonografia lidera, com 22% do total
- Segmentações por mês, procedimento e status da cobrança

## O que tem neste repositório

```
dados/               -- 4 CSVs prontos para importar (fatos + dimensões + calendário)
medidas.dax          -- 12 medidas DAX comentadas (KPIs, não faturado, órfãs, glosas)
modelo-e-guia.md     -- modelo estrela, relacionamentos e passo a passo de montagem
imagens/dashboard.png-- prévia do dashboard montado
```

As medidas usam `CALCULATE`, `DIVIDE`, `FILTER`/`ISEMPTY` (para achar
realizados sem cobrança) e `RELATED`/`ISBLANK` (para contar cobranças órfãs).

## Como montar o .pbix

Seguir o passo a passo em [`modelo-e-guia.md`](modelo-e-guia.md) — importar
os CSVs, criar os relacionamentos, colar as medidas e montar a página
seguindo a prévia. Leva cerca de 15 minutos no Power BI Desktop (gratuito).

## Tecnologias

Power BI Desktop, DAX, modelagem dimensional (esquema estrela), CSV.

## Autor

João Victor Rolim Fernandes — Dev e Analista de Processos e Dados, ADS em curso (UNIFAP), Juazeiro do Norte/CE.
[LinkedIn](https://www.linkedin.com/in/jo%C3%A3o-victor-devfrontend/) · [GitHub](https://github.com/Jubit0)
