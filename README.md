![Sistema de Checklist](preview.jpg)

# Sistema de Checklist

**Conformidade entre lojas: do item conferido no celular até o conserto pago.**

Em uso numa rede de lojas. [Ver a página](https://arturgabriel153.github.io/Sistema-de-Checklist-Showcase/), [ver o portfólio](https://portifolio-pessoal-puce-chi.vercel.app).

## O problema

A conferência das lojas dependia de mensagem e e-mail. Cada gerente olhava uma coisa, não havia foto como prova e ninguém sabia dizer se o problema da semana passada tinha sido resolvido.

## A solução

A diretoria monta o modelo, a loja responde pelo celular com foto e observação, e todo item fora do padrão vira uma ocorrência com dono e prazo. Se o conserto custa dinheiro, o pedido de orçamento segue dentro do mesmo sistema até o pagamento.

| 6 | 1 |
|:---:|:---:|
| perfis de acesso | fluxo, da conferência ao pagamento |

## Telas

Telas do próprio sistema, com dados fictícios.

<img src="imagens/01.jpg" alt="Painel do gestor, com evolução e conformidade do período">

*Painel do gestor, com evolução e conformidade do período*

<img src="imagens/02.jpg" alt="Quadro de ocorrências: cada cartão diz de quem é a vez">

*Quadro de ocorrências: cada cartão diz de quem é a vez*

<img src="imagens/03.jpg" alt="Painel financeiro dos orçamentos">

*Painel financeiro dos orçamentos*

<img src="imagens/04.jpg" alt="Pedidos esperando aprovação">

*Pedidos esperando aprovação*

<img src="imagens/05.jpg" alt="Resposta pelo celular" width=260>

*Resposta pelo celular*

## O que ele faz

- **Resposta pelo celular.** Cada item é conforme ou não conforme, com foto e observação. O rascunho fica salvo no aparelho, inclusive as fotos.
- **Quadro de ocorrências.** Pendentes, em execução, atrasadas e concluídas. O cartão diz de quem é a vez.
- **Orçamentos e financeiro.** Cotações por ocorrência, aprovação, pagamento e comprovante, com painel de gasto por loja e fornecedor.
- **Checklist por equipamento.** Paleteira e empilhadeira têm modelo próprio e periodicidade de conferência.
- **Painel do gestor.** Taxa de conclusão, conformidade, evolução no período e ocorrências por etapa.
- **Relatórios.** Exportação em PDF por loja e por período.

## O caminho

```mermaid
flowchart LR
    e0["Modelo criado"] --> e1
    e1["Enviado à loja"] --> e2
    e2["Respondido no celular"] --> e3
    e3["Vira ocorrência"] --> e4
    e4["Orçamento aprovado"] --> e5
    e5["Conserto confirmado"]
```

## Decisões de projeto

### A loja informa que resolveu, quem abriu confirma

Uma ocorrência só fecha com as duas pontas de acordo. Isso evita o "resolvido" que ninguém conferiu.

### Rascunho no aparelho

Loja tem canto sem sinal. As respostas ficam no navegador e as fotos no IndexedDB, então recarregar a página não perde trabalho.

### Papéis separados

Gestor, gerente, equipe de campo, T.I., financeiro e diretoria entram em áreas diferentes, e a regra é conferida no servidor.

## Tecnologias

React, Vite, Node.js, Express, PostgreSQL, Supabase próprio, JWT, Recharts, Docker.

## Sobre este repositório

Aqui está só a página de apresentação, em HTML, CSS e JavaScript puro. Para ver no computador, abra o `index.html`. O código do sistema é privado, e nenhum dado mostrado é real.

Feito por [Artur Gabriel](https://portifolio-pessoal-puce-chi.vercel.app).
