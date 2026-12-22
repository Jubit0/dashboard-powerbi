# O mesmo problema do SQL, agora em painel

No projeto [conciliacao-sql](https://github.com/Jubit0/conciliacao-sql) eu respondi, com consultas, onde o faturamento de uma clínica fictícia vazava. Consulta responde pergunta pontual; gestor quer olhar todo mês sem pedir relatório. Este repositório é a versão em Power BI do mesmo cenário: os dados, o modelo e as medidas prontos para montar o painel.

![Prévia do dashboard](imagens/dashboard.png)

## O que o painel precisa mostrar (e por quê)

Não comecei pelo gráfico bonito, comecei pelas perguntas de quem fecha o mês:

1. **Quanto realizamos e quanto recuperamos?** — cartões de realizados, valor e taxa de cobrança (92,5%)
2. **Onde está vazando?** — não faturado (10 itens, R$ 2.194) e glosas (8, R$ 1.602) em destaque, porque são os dois números que viram ação
3. **O vazamento é de um mês específico ou é constante?** — realizado × cobrado mês a mês
4. **Qual procedimento sustenta a receita?** — ultrassonografia, 22% do total; se ela cair, o mês cai junto

## Como montei o modelo

Esquema estrela simples: dois fatos (`atendimentos_realizados`, `cobrancas`), dimensão de procedimentos e tabela de calendário. As 12 medidas DAX estão em [`medidas.dax`](medidas.dax), comentadas — as duas que mais me deram trabalho foram achar realizado sem cobrança (`FILTER` + `ISEMPTY`, porque não existe relacionamento que responda "quem ficou sem par") e contar cobrança órfã (`ISBLANK(RELATED(...))`, já que órfã por definição não tem pai no modelo).

O passo a passo completo, com relacionamentos e valores de conferência, está em [`modelo-e-guia.md`](modelo-e-guia.md). Montar o `.pbix` leva uns 15 minutos no Power BI Desktop; os CSVs estão em `dados/`.

## Ressalva

A prévia acima é a referência visual do painel com os números reais da massa sintética. O arquivo `.pbix` não está no repositório ainda — quando eu fechar a montagem no Desktop, ele entra aqui.

---

João Victor Rolim Fernandes · Juazeiro do Norte/CE · [LinkedIn](https://www.linkedin.com/in/jo%C3%A3o-victor-devfrontend/)
