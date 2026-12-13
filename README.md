# Hugo Lima · Dragz

Estudante de Ciência da Computação na Veiga de Almeida, no Rio. Construo software pra operação de entregas que eu mesmo toco na J&T.

## Logiscan HUB
Memória operacional de uma operação de entregas: cada pacote tem um histórico que não pode ser apagado, de quando chega até a prova de quem recebeu.

Existe porque, sem prova, a culpa fica com quem entregou: cliente que diz que não recebeu, vizinho que não repassou, associação que nega o pacote.

- **Histórico append-only:** a tabela de eventos recusa UPDATE e DELETE, e o estado do pacote é reconstruído a partir dos eventos.
- **Importação validada:** o arquivo da transportadora passa por um contrato em Zod. Se o mesmo código chega com dados diferentes, nada é gravado até uma pessoa decidir.
- **Idempotência:** repetir a mesma ação ou reenviar o mesmo arquivo não cria evento duplicado.
- **Entrega registrada não é entrega confirmada:** o pacote só fica pronto pra baixa com a prova completa.
- **Orquestração por rua:** a rua inteira vai pra um ajudante, respeitando a capacidade dele.

TypeScript · React · Express · SQLite/Postgres · testes com Vitest
https://github.com/Dragz631/Logiscan-HUB

## Sabor do Bairro (em grupo)
Site de restaurante feito por quatro alunos na matéria de Web. Fiz a página do cardápio: HTML, CSS e o JavaScript dos modais dos pratos, com `<dialog>` e `showModal()`, e os adicionais marcados por checkbox, cada um com o preço. 18 commits meus.
- Site: https://lzmig.github.io/Projeto-Empresa/cardapio.html
- Código: https://github.com/lzmig/Projeto-Empresa

## Ferramentas
HTML · CSS · JavaScript · PHP (básico) · Figma · Git

## Como eu trabalho
Uso IA (Claude) como par de programação. As regras de negócio saem da operação que eu toco todo dia, e quem decide o que entra sou eu.
