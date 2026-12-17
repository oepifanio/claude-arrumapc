# claude-arruma-pc

Um prompt pronto para o Claude Code fazer uma revisão completa de um PC com Windows e, só depois que você aprovar, uma limpeza e correção sem quebrar nada do seu uso diário nem dos seus jogos.

O prompt está em [`CLAUDE_ARRUMA_PC.md`](CLAUDE_ARRUMA_PC.md). Também há uma versão em skill em [`skill/arruma-pc`](skill/arruma-pc/SKILL.md).

## Para que serve

Para quando o PC está lento, com disco cheio, cheio de programa que ninguém lembra de ter instalado, ou quando você só quer saber como ele está por dentro antes de mexer. Em vez de rodar um "otimizador" que apaga coisas por conta própria, o Claude levanta tudo, explica o que achou e pede a sua decisão item por item.

## O que ele faz

O trabalho acontece em três fases.

**Fase 0: conhecer a máquina.** O Claude descobre se é desktop ou notebook, marca e modelo, versão do Windows, se o terminal está como administrador e quais peças existem (Intel ou AMD, vídeo integrado ou dedicado, SSD ou HD, quantos discos). Se não der para saber para que o PC é usado (jogos, trabalho, estudo), ele pergunta.

**Fase 1: levantamento, só leitura.** Nada é alterado, apagado ou desinstalado nesta fase. Ele verifica:

- **Hardware:** placa-mãe e BIOS, TPM/Secure Boot, processador, memória (velocidade, XMP/EXPO, dual channel), placas de vídeo, saúde e desgaste de todos os discos, rede, áudio, monitores e, em notebook, a bateria.
- **Drivers:** dispositivos com erro, drivers antigos ou genéricos e versões acumuladas no DriverStore.
- **Saúde do Windows nos últimos 90 dias:** telas azuis, desligamentos inesperados, erros de disco e de hardware, travamentos, atualizações com falha, pontos de restauração.
- **Segurança:** antivírus (inclusive dois brigando), firewall, UAC, programas de acesso remoto, programas suspeitos e "tweaks" já aplicados.
- **Desempenho:** o que abre junto com o Windows, serviços e tarefas agendadas de terceiros, serviços órfãos, processos pesados.
- **Espaço:** todos os discos, pasta por pasta, com atenção a caches, drivers de vídeo antigos, Windows.old, temporários, restos de jogos e instaladores esquecidos.
- **Programas e jogos:** tamanho e estimativa do último uso, incluindo bloatware de fábrica, versões de teste e duplicados, em qualquer launcher (Steam, Epic, EA, Ubisoft, Battle.net, Riot, Xbox).

Antes de propor remover qualquer coisa, ele confere de onde aquilo veio e se algo ainda instalado depende dele, se uma pasta com nome de programa não é na verdade um projeto seu, se o hardware de um driver está mesmo ausente e se o programa de um periférico ainda controla algo que você usa. Visual C++, .NET e drivers de chipset nunca entram na lista.

**Fase 2: execução, só do que você aprovar.** O Claude cria um ponto de restauração antes de tudo, usa os desinstaladores oficiais (nunca apaga pasta de programa na mão), manda arquivos pessoais para a Lixeira, mantém o driver de vídeo atual e o anterior, não mexe na BIOS (se precisar, explica o passo a passo) e junta os reinícios em um só, no final.

## Como usar

1. Abra o Claude Code num terminal no PC que vai ser analisado. Como administrador dá uma visão mais completa (eventos, SMART, alguns serviços); sem isso, ele avisa o que não conseguiu ler.
2. Cole o conteúdo de `CLAUDE_ARRUMA_PC.md` como primeira mensagem.
3. Responda se ele perguntar para que o PC é usado.
4. Leia o relatório e responda com os números das propostas que aprova.

### Como skill

Copie a pasta `skill/arruma-pc` para `~/.claude/skills/` (no Windows, `C:\Users\<você>\.claude\skills\`) e use `/arruma-pc`. O comportamento é o mesmo do prompt.

## O que esperar ao final

Ao fim da fase 1, você recebe:

- Um relatório em tabelas: hardware, drivers, saúde, segurança, desempenho, onde está o espaço e programas parados.
- Uma lista numerada de propostas em três grupos, cada item com tamanho e motivo:
  - **Limpeza segura:** caches e restos que saem sem perder nada.
  - **Desinstalações:** você decide uma por uma.
  - **Correções:** drivers, configurações e problemas encontrados.

Nesse ponto o Claude para e espera a sua resposta. Nada muda no PC sem você aprovar.

Ao fim da fase 2, você recebe o que foi removido, quanto espaço foi liberado e o que ficou pendente (por exemplo, algo que precisa ser feito na BIOS ou um desinstalador que pediu interação).

## O que ele não faz

- Não instala programas nem atualiza drivers por conta própria.
- Não altera a BIOS.
- Não promete ganho de desempenho: mostra o que encontrou e o que dá para fazer. Quanto o PC vai melhorar depende do que estiver errado nele.
- A estimativa de "último uso" de um programa é uma estimativa. Se o Windows estiver com o histórico de uso desligado, ele avisa e a estimativa fica menos confiável.
