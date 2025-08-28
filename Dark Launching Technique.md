## **CONTEXTO**
Facebook foi pioneiro no lançamento de features pelo mundo todo em 2011, o que os levou a enfrentarem vários desafios.
Qaudno analisamos a época que o FaceBook fez esse release, eles tinham um total de 500 milhões de usuários ativos. E ao lançarem a nova feat do sistema de forma global, seus serves enfrentaram severas instabilidades, levando a atrasos e quedas. Após esse episódio eles viera, cp, a **DARK LAUNCHING TECHNOQUE**.

## **O QUE É A DARK LAUNCHING TECHNIQUE?**
A técnica chamada de Dark Launching é dividida em 3 partes: 
- As novas features são deployadas primeiro para um grupo menor e mais específico de usuários;
- Essas feats são constantemente monitoradas e os feedbacks sobre elas são continuamente levados para desenvolvimento e testados;
- Quando as feats estão estáveis, elas são deployadas nas outras baes de usuários em várias releases.

Quando é usada essa técnica e os recursos mais novos são implantados para equipes menores, é contínuo o monitoramento dos comportamentos dessa feature, o desenvolvimento de correções percebidas via feedback, a correção de bugs e os testes da feature. Isso fecha um ciclo de DevOps (de maneira básica, será mais aprofundado durante o restante do curso).
Depois que a feature é testada e deixada em um certo nível de estabilidade, ela é lançada em múltiplas releases para mútiplos grupos específicos de usuários. Não é simplesmente feita uma release global para todos. Por exemplo: primeiro é lançado para os EUA, depois de estável para a Europa, depois Brasil, Ásia e assim por diante.

![alt text](image.png)

Quando analisamos esse gráfico percebemos que temos um processo de CI/CD bem definido quando vemos o desenvolvimento contínuo na feature e o deploy segmentado de forma continua também.
