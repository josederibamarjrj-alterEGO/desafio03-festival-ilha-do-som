# Desafio 03 · O Mistério do Festival Ilha do Som

Um festival de música e gastronomia em São Luís (MA), nos dias 14 e 15/11/2026, esgotou os ingressos. Mesmo assim, a operação dos bares e da praça de alimentação teve um **prejuízo inesperado de cerca de 25%**. A missão foi descobrir a causa raiz cruzando os **relatos do público** com as **vendas por horário** e entregar um plano de ação à diretoria.

## Squad · Equipe dos Meninos (minha muié n deixa)

| Integrante | Trilha |
|---|---|
| José de Ribamar Jesus dos Santos Almeida **(Líder)** | Ciência de Dados |
| Elielson Santos da Silva | Ciência de Dados |
| Miquéias dos Santos Lima | Ciência de Dados |
| Pedro Vitor Feitosa Pereira | Ciência de Dados |
| Ricardo Igor Brito Rodrigues | Ciência de Dados |
| Flávio Guilherme Santana Corrêa | Automação e AI |

## Ferramenta usada

**Python** em Jupyter Notebook, com `pandas`, `numpy`, `matplotlib`, `seaborn` e `matplotlib-venn`. A análise completa, já executada e com todas as saídas, está em [`analise/analise.ipynb`](analise/analise.ipynb).

## Planilha do squad

🔗 **[Planilha do squad](https://docs.google.com/spreadsheets/d/1bqG0HTk-NWld2u0SgCAWEmqkh4zLmLiFSG1ECVVR3Gk/edit?usp=sharing)** (compartilhada como "Qualquer pessoa com o link: Leitor")

## Resultado em uma linha

> **Ponto crítico:** Praça de Alimentação, das 20h às 22h. São **10 relatos** de problema, o principal motivo é **Estoque** e as vendas caem **-18,5%** em relação à faixa anterior. Um modelo independente estima **cerca de R$ 77 mil em vendas perdidas** no festival, **25,5%** abaixo do esperado, o mesmo tamanho do prejuízo descrito no desafio.

## Como rodar

```bash
pip install -r requirements.txt
jupyter notebook analise/analise.ipynb
```

O notebook encontra a pasta `dados/` sozinho, subindo a partir de onde está. Funciona em qualquer computador, sem ajustar caminhos.

## Estrutura do repositório

```
├── README.md
├── requirements.txt
├── dados/
│   ├── vendas_original.csv    base de vendas como veio da produtora
│   ├── relatos.csv            aba Relatos exportada da planilha do squad
│   ├── vendas_tratada.csv     base de vendas depois da limpeza
│   └── resumo.csv             os 5 campos do contrato de saída
├── analise/
│   └── analise.ipynb          notebook executado, das bases brutas às recomendações
└── imagens/                   mapas de calor, linhas do tempo, diagramas de Venn e gráficos extras
```

## Como fizemos

| Seção do notebook | O que foi feito |
|---|---|
| 0. Configuração | Bibliotecas, pastas e nomes oficiais de setores, faixas e tags |
| 1. Carregar as bases | Leitura dos CSVs e ajuste dos relatos ao contrato de entrada (cabeçalhos e `id_relato`) |
| 2. Tratar vendas | Nomes de setor e faixa padronizados, 6 linhas repetidas removidas, valor em texto convertido para número. Conferência com `assert`: **128 linhas, R$ 225.993,47** |
| 3. Preparar relatos | Faixa de 2 h e meio-hora a partir de `data_hora`. Ficam só os **39 relatos de problema** (Fila, Estoque, Pagamento) nos 4 pontos de venda |
| 4. Linha do tempo | Vendas, transações recusadas e relatos de 30 em 30 min, por setor e para o festival todo |
| 5. Diagramas de Venn | Problemas citados em cada comentário, por local e geral |
| 6. Cruzamento | Resumo das duas bases por `setor` + `faixa_horaria` e `pd.merge(how='left')`. Conferência: **16 quadros, Bar Central 16h - 18h = R$ 5.665,44** |
| 7. Mapas de calor | Vendas e relatos em faixas de 2 h e também em meio-horas |
| 8. Variação | Cada faixa comparada com a anterior do mesmo setor (diferença relativa) |
| 9. Ponto crítico | Roteiro do tutorial em código e confirmação com estoque, recusas e caixas |
| 10. Respostas e Resumo | 3 perguntas, contrato de saída e 3 recomendações |
| 10.1 Considerações avançadas | Modelo gaussiano do público para estimar a venda esperada, verificação independente |
| 11. Bônus | Estrelas, autores, gráfico da noite e correlação |

## Mapas de calor

Mais escuro significa que vendeu mais:

![Mapa de vendas](imagens/mapa_vendas.png)

Mais escuro significa mais reclamações:

![Mapa de relatos](imagens/mapa_relatos.png)

## Respostas às 3 perguntas

**1. Em qual horário e setor houve mais reclamação?**
Na **Praça de Alimentação, das 20h às 22h**, com **10 relatos de problema**. É o dobro do segundo colocado, que tem 5.

**2. Qual foi o principal motivo das reclamações em cada local?**

| Local | Principal motivo | Relatos |
|---|---|---|
| Bar Central | Fila | 5 de 12 |
| Bar Lagoa | Fila e Pagamento (empate) | 3 de 7 cada |
| Bar Palco Principal | Pagamento | 4 de 9 |
| Praça de Alimentação | Estoque | 5 de 11 |

**3. Onde e quando as reclamações coincidem com a queda nas vendas?**
Na **Praça de Alimentação, das 20h às 22h**. As vendas **caem 18,5%** em relação à faixa das 18h às 20h, enquanto os bares crescem entre 66% e 92% na mesma faixa. O problema que mais custou dinheiro foi a **falta de estoque**: os 8 meio-horas da faixa, nos dois dias, estão com estoque zerado. A falha de pagamento às 21h agravou a perda, com **58 transações recusadas** no quadro, o maior número dos 16.

> **Fila** é a reclamação mais frequente do festival (14 relatos), mas onde ela se concentra, das 18h às 20h, as vendas **subiram**. **Pagamento** não é o principal motivo do ponto crítico, mas causa as quedas mais bruscas da noite, de até -76,8% num meio-hora.

### Como o ponto crítico é escolhido

O critério é o **maior número de relatos entre os quadros em que as vendas caíram**, e não o quadro com a maior queda. Este último é o Bar Central das 22h às 00h, que cai porque o festival está acabando.

![Como achar o ponto crítico](imagens/como_achar_ponto_critico.png)

## Verificação independente: o modelo gaussiano

Se só o movimento do público importasse, a venda de cada ponto seguiria uma curva em sino: o público chega, atinge o pico e vai embora. Ajustamos essa curva **apenas nos meio-horas sem nenhum sinal de problema**, com o mesmo pico e a mesma largura para todos os setores. Depois comparamos a curva com a venda real.

- A venda esperada fica em **R$ 303 mil**, e a real foi de **R$ 226 mil**: **25,5% abaixo**. Isso bate com o "prejuízo de cerca de 25%" do enunciado, sem que o modelo receba esse número. O resultado se mantém entre 25,3% e 25,5% quando as regras do ajuste mudam.
- **Três quartos da perda** estão na **Praça de Alimentação a partir das 20h**, o mesmo ponto crítico do roteiro, encontrado sem `merge` e sem faixas de 2 h.

![Modelo gaussiano](imagens/bonus_gaussiana.png)

## Resumo (contrato de saída)

| Campo | Valor |
|---|---|
| `ponto_critico` | Praça de Alimentação, 20h - 22h |
| `principal_motivo` | Estoque |
| `qtd_relatos_ponto_critico` | 10 |
| `variacao_vendas` | -18,5% |
| `recomendacoes` | as 3 abaixo |

## Recomendações para a diretoria

1. **Reforçar o estoque da Praça de Alimentação das 20h às 22h**, com reposição programada antes das 20h dos pratos mais procurados (camarão, arroz de cuxá, peixe frito, caranguejo). Os 8 meio-horas dessa faixa tiveram estoque zerado e as vendas caíram 18,5%.
2. **Criar contingência de pagamento no pico das 20h às 22h** na Praça de Alimentação e no Bar Palco Principal: internet dedicada às maquininhas, terminais reserva com modo offline e recarga de pulseira funcionando. Foram 58 e 51 transações recusadas nessa faixa, com queda de até 77% na venda às 21h.
3. **Manter todos os caixas abertos no pico e separar compra de retirada**: 6 caixas na Praça de Alimentação das 20h às 22h (o número caiu para 4) e pelo menos 4 no Bar Central das 18h às 20h (ficou com 2), onde se concentram os relatos de desistência por fila.

## Bônus

- **Média de estrelas por local e horário:** as piores notas estão na faixa das 20h às 22h, entre 1,5 e 1,7. Pagamento é a tag mais grave, com média de 1,23.
- **Autores:** são 49 relatos de 49 autores diferentes, então nenhum quadro foi inflado por um mesmo reclamante.
- **Gráfico da noite:** nos dois dias há um vale às 21h e um salto às 21h30, sinal de demanda represada durante a queda do pagamento.
- **Correlação:** é negativa entre reclamações e variação da venda. A mediana da variação é +9,3% nos meio-horas sem relato e -16,3% nos meio-horas com relato.

![Vendas da noite](imagens/bonus_vendas_noite.png)
