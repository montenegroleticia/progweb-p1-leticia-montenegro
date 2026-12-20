# S6 · Parte A — Achados no painel de clientes

Avaliador(a): Letícia Montenegro

| # | Onde | O que observei | Heurística | Gravidade (0–4) |
|---|------|----------------|------------|-----------------|
| 1 | Campo do CPF | Digitei o CPF com pontos e traço e a tela recusou sem dizer qual formato aceita | 10 (ajuda e documentação) | 3 |
| 2 | Canto inferior da tela | A mensagem de erro aparece minúscula, no canto, e some em uns 2 segundos | 9 (sair do erro) | 3 |
| 3 | Mensagem de erro | Só aparece "Erro 409" ou "Erro 422", sem dizer o que houve nem o que fazer | 9 (sair do erro) | 3 |
| 4 | Cadastro | O CPF já era da Ana Lima e a tela não avisou que estava repetido | 9 (sair do erro) | 3 |
| 5 | Campo do CPF | O único sinal de erro no campo é a borda vermelha, só cor | 1 (visibilidade do status) | 2 |
| 6 | Tabela, link de editar | O link para editar está escrito "alt" | 2 (mundo real) | 2 |
| 7 | Formulário | Cliquei em "alt" e a tela não mostra que entrou em modo de edição | 6 (reconhecer em vez de lembrar) | 3 |
| 8 | Formulário | Não tem como cancelar uma edição no meio | 3 (controle e liberdade) | 2 |
| 9 | Depois de salvar | A edição funcionou mas a tela não confirmou nada | 1 (visibilidade do status) | 3 |
| 10 | Tabela, botão de remover | O botão de remover é um ✕ verde, verde não lembra apagar | 4 (consistência e padrões) | 2 |
| 11 | Tabela, botão de remover | A Carla sumiu na hora, sem pedir confirmação | 5 (prevenção de erros) | 4 |
| 12 | Depois de remover | A tela não avisou nada depois de apagar | 1 (visibilidade do status) | 2 |
| 13 | Campos e botão | Os campos e o botão usam jargão: "nm_cliente", "nr_doc", "ds_email", "POST" | 2 (mundo real) | 3 |
| 14 | Topo da tela | Aparece uma barra de debug ("store v0.3 \| req \| env=dev") | 8 (estético e minimalista) | 1 |
| 15 | Página inteira | Navegando com Tab não dá para ver onde está o foco | Acessibilidade (teclado) | 3 |
| 16 | Botão POST | O Tab nunca chega no botão POST, não dá para cadastrar sem mouse | Acessibilidade (teclado) | 4 |

## Lighthouse (Acessibilidade, Desktop)

- Antes dos consertos: 47
- Depois do Passo A6: 93
- Depois do Passo A7: 100
- Depois do Passo A8: 100

## Teste do teclado

- Antes: consegui cadastrar um cliente só com o teclado? Não. O foco não aparece e o Tab não chega no POST
- Depois: sim. O foco aparece e consegui cadastrar e remover só com o teclado
