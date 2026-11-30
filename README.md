# Dashboard de Serviços – Despachante (Novembro 2026)

Dashboard interativa em HTML para acompanhar os serviços de despachante (DETRAN-MG) prestados a uma revenda Porsche e a clientes avulsos. Projeto de curso da [DIO](https://www.dio.me).

> **Todos os dados são fictícios.** Nomes, placas e valores foram criados apenas para fins de estudo.

🔗 **Acesse a dashboard:** https://ddamasceno329-hue.github.io/dashboard-servicos-despachante-PORSCHE-BHB/

## Perguntas de negócio

1. **Qual o valor dos serviços prestados?** (entrada)
2. **Qual o lucro?** (valor do serviço − placa − taxas DETRAN/ECV − doc. na hora − vistoria)
3. **Quanto entra e quanto sai?** (fluxo de entrada × saída)

## Filtros

| Filtro | Descrição |
|---|---|
| Modelo Porsche | Cayenne, Macan, Panamera, Taycan, 911, 718, Cayman, Boxster |
| Cidade | Belo Horizonte, Contagem ou não informada (derivada do nome do serviço) |
| Serviço | TRANSF BH, TRANSF CONT, TRANSF COM PLACA, TRANSF BH PLACA |
| Placa | Busca por texto |
| Valor | Faixa de valor mínimo e máximo |
| Troca de placa | Sim / Não (custo de placa maior que zero) |
| Urgente | Sim / Não (DOC. NA HORA preenchido ou serviço "URGENTE") |
| Origem | Lojista (PORSHE BHB) ou Avulso (LOJA) |

## Indicadores

- Valor de serviço (entrada), saída, lucro e margem
- Quantidade de serviços e ticket médio
- Serviços com troca de placa
- Lucro por serviço, por modelo, por cidade e por troca de placa
- Demonstrativo de entrada e saída
- Tabela detalhada com todos os serviços filtrados
- Alerta automático para linhas com taxa zerada

## Resultado geral (sem filtros)

| Indicador | Valor |
|---|---|
| Serviços | 11 |
| Entrada | R$ 9.140,00 |
| Saída | R$ 3.317,10 |
| Lucro | R$ 5.822,90 |
| Margem | ~64% |

## Origem dos dados

Planilha `SERVICO_NOVEMBRO_2026.xlsx`, abas **PORSHE BHB** (lojista) e **LOJA** (avulsos). Tratamentos aplicados:

- Padronização de modelos (PANAMEIRA → Panamera, BOXESTER → Boxster)
- Cidade extraída do nome do serviço (BH, CONT = Contagem)
- Saída = custo de placa + taxa DETRAN/ECV + doc. na hora + vistoria
- Lucro = valor do serviço − saída

## Tecnologias

- HTML5, CSS3 e JavaScript puro (sem bibliotecas)
- Layout responsivo (desktop e celular) com tema claro e escuro automático
- Publicado com GitHub Pages

## Como executar

Baixe o `index.html` e abra no navegador, ou acesse o link do GitHub Pages acima.
