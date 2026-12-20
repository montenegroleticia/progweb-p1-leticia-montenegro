# Relatório de Avaliação Heurística · Projeto 1

- Autor(a): Letícia Montenegro
- Projeto: Clínica · Agendamentos, cadastro de pacientes e consultas
- O que foi avaliado: frontend local (`frontend/` com o `backend/` ligado)
- Navegador: Chrome 159.0.8154.108

## Lighthouse (Acessibilidade, Desktop)

- Antes das correções: 92 / 100 (o print dessa medição não foi salvo)
- Depois das correções: 100 / 100 ![Lighthouse depois](docs/s6/lighthouse-depois.png)

## Teste do teclado

- Consegui cadastrar um item só com o teclado? Sim, o Tab passa por todos os campos e botões na ordem de leitura
- O foco é visível? Sim, com o contorno azul do Bootstrap
- Depois de remover um item, o foco foi para: lugar nenhum, ele se perde e fica no corpo da página

## Problema 1
- Onde: formulário de pacientes
- O que observei: ao cadastrar com um e-mail repetido, a mensagem de erro aparece no topo da página, longe do campo E-mail
- Heurística violada: 9 (reconhecer, diagnosticar e sair do erro)
- Gravidade: 2
- Correção proposta: mostrar o erro também junto do campo (`is-invalid` e `invalid-feedback` do Bootstrap) e mandar o foco para ele
- Evidência: ![Erro no topo, longe do campo](docs/s6/p1.png)

## Problema 2
- Onde: mensagens de aviso
- O que observei: o erro é indicado só pela cor vermelha, o texto não começa com "Erro:"
- Heurística violada: WCAG, Perceptível (informação não pode depender só da cor)
- Gravidade: 2
- Correção proposta: pôr o prefixo "Erro:" e "Pronto:" no texto do aviso
- Evidência: ![Erro só em vermelho](docs/s6/p2.png)

## Problema 3
- Onde: cabeçalho e tabela de pacientes
- O que observei: a tela mostra coisa de desenvolvedor, a coluna "#" com o id e o subtítulo "SPA em Vanilla JS consumindo a API do Projeto 1"
- Heurística violada: 8 (design estético e minimalista)
- Gravidade: 1
- Correção proposta: tirar a coluna "#" e trocar o subtítulo por algo para quem usa a clínica
- Evidência: ![Coluna # e subtítulo técnico](docs/s6/p3.png)

## Problema 4
- Onde: mensagens de aviso
- O que observei: a mensagem de erro de uma ação anterior continua na tela enquanto edito outro paciente e depois que cancelo
- Heurística violada: 1 (visibilidade do status do sistema)
- Gravidade: 2
- Correção proposta: limpar o aviso ao começar uma edição e ao cancelar
- Evidência: ![Erro antigo durante a edição](docs/s6/p4.png)

## Problema 5
- Onde: formulário de pacientes, botão Cancelar
- O que observei: depois de cancelar uma edição, o foco se perde, nenhum elemento fica com foco
- Heurística violada: SPA, foco depois da ação (3, controle e liberdade)
- Gravidade: 3
- Correção proposta: devolver o foco para o campo Nome depois de cancelar
- Evidência: ![Nenhum elemento com foco depois de cancelar](docs/s6/p5.png)

## Problema 6
- Onde: formulário de pacientes, modo de edição
- O que observei: durante a edição o título continua "Pacientes", não diz quem está sendo editado
- Heurística violada: 6 (reconhecer em vez de lembrar)
- Gravidade: 1
- Correção proposta: trocar o título para "Editando: <nome>" enquanto edita
- Evidência: ![Título sem o nome](docs/s6/p6.png)

## Problema 7
- Onde: tabelas de pacientes e de consultas
- O que observei: os botões se chamam só "Editar" e "Remover", o leitor de tela repete "Editar, Remover, Editar, Remover" sem dizer de quem é cada um
- Heurística violada: WCAG, Perceptível (nome acessível do botão)
- Gravidade: 3
- Correção proposta: `aria-label="Editar <nome>"` e `aria-label="Remover <nome>"` em cada botão
- Evidência: ![Botões sem nome](docs/s6/p7.png)

## Problema 8
- Onde: remover consulta e paciente
- O que observei: a confirmação pergunta "Remover a consulta #1?" ou "Remover o paciente #4?", com o número interno, sem dizer o nome do paciente nem a data da consulta
- Heurística violada: 6 (reconhecer em vez de lembrar)
- Gravidade: 3
- Correção proposta: perguntar com o nome do paciente e a data, por exemplo "Remover a consulta de Maria em 10/12/2026, 10:00?"
- Evidência: ![Confirmação com o #4](docs/s6/p8.png)

## Problema 9
- Onde: tabelas, depois de remover
- O que observei: depois de remover um item, o foco se perde, nenhum elemento fica com foco
- Heurística violada: SPA, foco depois da ação
- Gravidade: 3
- Correção proposta: `tabindex="-1"` no título da lista e `.focus()` nele depois de recarregar
- Evidência: ![Nenhum elemento com foco depois de remover](docs/s6/p9.png)

## Correções feitas

| Problema | O que mudei | Commit |
|----------|-------------|--------|
| 7 | `aria-label` com o nome do paciente (ou paciente e data da consulta) nos botões Editar e Remover | 2b0e54c |
| 9 | Depois de remover, o foco vai para o título da seção ("Pacientes" ou "Consultas") | 2b6f449 |

## Resumo

- Total de problemas: 9
- De gravidade 3 ou 4: 4 (5, 7, 8 e 9)
- De acessibilidade: 2 (2 e 7) · Específicos de SPA: 2 (5 e 9)
- Os 3 que vou resolver no Projeto 2 (protótipo da próxima semana):
  1. Problema 8: apagar é a ação mais perigosa da tela e a confirmação não diz o que vai ser apagado
  2. Problema 5: é o mesmo erro de foco do problema 9, que já corrigi, só que no Cancelar, então a correção é parecida
  3. Problema 1: junto com o 2, o erro perto do campo e com "Erro:" no texto resolve os dois de uma vez
