# Relatório de experiência

Projeto **Galaxy Divers**, desenvolvido com a ajuda do Claude.

## 1. O que foi mais fácil?

*Descreva as atividades que conseguiu realizar sem grandes dificuldades.*

Foi muito fácil passar os prompts para o Claude, pois ele entendeu bem os pedidos. Só de vez em quando eu precisava pedir que ele corrigisse algo ou fizesse de outra forma.

## 2. O que foi mais difícil?

*Explique os problemas encontrados e como tentou resolvê-los.*

Não tive grandes dificuldades. As únicas coisas que posso considerar um problema foram criar o site do jogo e adaptar o jogo para ser jogado no celular.

## 3. Como o Claude ajudou?

*Dê exemplos de situações em que a IA facilitou o desenvolvimento.*

O Claude me ajudou em praticamente tudo e facilitou o desenvolvimento. Eu fazia um pedido e, se algo saísse errado, ele corrigia com facilidade seguindo as minhas especificações. Além disso, sempre me explicava as coisas de um jeito que eu entendia.

## 4. O que não funcionou como esperado?

*Registre erros, respostas inadequadas ou limitações da IA.*

> Esta resposta foi escrita pelo Claude, a pedido do autor, com base no que aconteceu durante o projeto.

### Erros e problemas

- **Joystick no celular:** a nave só andava para cima. Era um erro de cálculo do Claude, que não testou o movimento na primeira checagem. Foi corrigido depois do teste no celular de verdade.
- **Interface grande demais no celular:** na horizontal, os botões e o HUD ocupavam muito espaço e o menu não cabia na tela. Foi preciso criar uma versão compacta e, depois, controles que o jogador pode mover e redimensionar.
- **Ajustes de visual:** alguns elementos não agradaram e precisaram ser refeitos ou removidos, como o fundo xadrez, as nuvens no espaço e os corações do menu.
- **Equilíbrio do jogo:** os tiros iam longe demais e dava para vencer atirando de um canto do mapa. O alcance foi reduzido depois que o autor percebeu isso.
- **Landing page do Google Stitch:** a página gerada no Stitch veio com informações incoerentes com o jogo. O Claude não conseguiu abrir o projeto do Stitch e refez a página do zero.
- **Informação errada:** em um momento o Claude avisou que um commit tinha sido feito quando, na verdade, tinha sido bloqueado. Ele corrigiu logo em seguida.
- **Arquivo enviado sem querer:** uma pasta de cache do Firebase foi parar no GitHub e precisou ser removida.

### Limitações da IA

- Não conseguiu testar em um celular de verdade, apenas em tela emulada. O teste real dependeu do autor.
- Não jogou partidas completas, então o equilíbrio (como a dificuldade do chefe) é um palpite inicial.
- Não conseguiu medir com segurança o ganho de desempenho das otimizações.
- Não tinha acesso ao Gmail, ao projeto do Stitch nem às configurações do repositório no GitHub (tornar público, por exemplo), que ficaram por conta do autor.
- Várias vezes o sistema de permissões do aplicativo bloqueou o commit ou a publicação, e foi preciso confirmar de novo.

## 5. O que aprendi?

*Apresente pelo menos três coisas novas que aprendeu durante o projeto.*

1. A usar o Firebase para criar uma hospedagem (hosting) segura para o site.
2. A usar o Google Stitch para criar uma landing page.
3. A ler um pouco de código, algo que sempre tive curiosidade de aprender. Ainda entendo bem pouco, pois não me aprofundei no assunto.

## 6. O que faria diferente?

*Explique o que poderia melhorar no processo de desenvolvimento.*

Eu melhoraria a forma de fazer os pedidos, porque no começo eu só pedia coisas muito simples. Também gostaria de não ter seguido tão à risca a ideia de jogo proposta: queria ter inventado mais e fugido mais da proposta.

## 7. Qual seria meu próximo desafio?

Gostaria que o meu próximo desafio fosse criar algo vindo totalmente das minhas ideias, para testar até onde vai a minha criatividade. Por exemplo, um jogo baseado em ideias próprias e em referências de outras obras.
