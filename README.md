# 01_dashboard_porsche_vendas

## Quais perguntas de negócio escolheu e por quê?

1. Baseado na base de dados fornecida, mostre mediante um mapa de calor qual é o modelo do carro que mais se vendeu em cada estado dos EE.UU.
2. Baseado na base de dados fornecida, mostre através de um gráfico de barras horizontais as vendas por estado e o ano.
3. Baseado na base de dados fornecida, mostre através de um mapa de calor quais são os modelos do carro que mais se venderam no ano de 2024.

---

## O prompt que gerou a dashboard, e o que mudou nele até a versão final?

**Prompt:**

> ChatGPT, atua como um Analista Sênior de Inteligência Comercial e Estratégica de vendas do setor automotivo de luxo (Porsche) e gere uma dashboard em html com:
>
> **Indicadores de topo:**
> - Total vendas
> - Receita
>
> **Filtros:**
> - Porsche Model
> - Sales price
> - City
> - Pay method
> - State
>
> **Perguntas de negócios e KPIs:**
>
> Baseado na base de dados fornecida, mostre mediante um mapa de calor qual é o modelo do carro que mais se vendeu em cada estado dos EE.UU.
>
> Baseado na base de dados fornecida, mostre através de um gráfico de barras horizontais as vendas por estado e o ano.
>
> Baseado na base de dados fornecida, mostre através de um mapa de calor quais são os modelos do carro que mais se venderam no ano de 2024.
>
> Quero insights de vendas da base de dados anexa, focando na relação entre modalidades de pagamentos e me diga qual foi a variação percentual entre vendas financing, cash e lease entre 2025 e 2026.
>
> Sobre o UI/UX se baseie no site oficial da Porsche Brasil: https://www.porsche.com/brasil/pt/
>
> Quero que a dashboard tenha um ar refinado e elegante.
>
> Quero que os desenhos que estão refletidos na carroceria do carro que está na página oficial da Porsche Brasil os coloque na dashboard.
>
> Quero que a dashboard seja de cor azul escuro com tons e linhas parecidas às que estão desenhadas na carroceria do carro que aparece no site oficial da Porsche Brasil.

---

## Que tratamento a base precisou antes de ir para IA?

| Coluna | Tratamento |
|---|---|
| `_id` | Configurada para o formato "Número". |
| `sale data sanitized` | Configurada para o formato "Data". Havia datas com erros. |
| `model year sanitized` | Configurada para o formato "Número" e corrigido o ano de cada modelo de carro, já que o ano na maioria dos modelos estava errado. |
| `sales price sanitized` | Configurada para o formato "Contábil" e correção da moeda para dólar (EE.UU.). |
| `vehicle mileage sanitized` | Configurada para o formato "Número". |

---

## Se você usou o ChatGPT com Canvas, um agente com skill, ou os dois?

Só utilizei o ChatGPT porque a ferramenta Canvas não está mais disponível. A OpenAI removeu oficialmente o recurso CANVAS (lousa) dos modelos atuais do ChatGPT a partir de maio de 2026.

---

## O endereço da dashboard publicada

https://anadelvallenegocios369-boop.github.io/01_dashboard_porsche_vendas/
