## **O QUE É DEVOPS?**
O DevOps não é uma linguagem de programação e nem uma tecnologia nova, fazendo com que o DevOps seja definido como uma abordagem de desenvolvimento de software, como desenvolvimento em cascata ou entao nos padrões Agile.
O DevOps se caracteriza por uma abordagem centrada no desenvolvimento contínuo, nos testes contínuos, no CI/CD e no mintoramento contínuo em todo ciclo de vida de um software. Portanto ele inclui o planejamento, build, desenvolvimento, teste, a implantação, a operação e o monitoramento.
Esse ciclo te possibilita voltar em qualquer passo dele caso você enfrente algum problema.

![alt text](image-1.png)

Isso nos permite aferir que ao implantar o DevOps estaremos sempre trabalhando em versões, planejando algo, desenvolvendo esse projeto, fazendo build, testando sempre, monitorando e melhorando. Se enfrentar problemas, podemos voltar a qualquer passo do ciclo. Com os feedbacks conseguimos adequar e planejar melhorias novas, tornando isso um ciclo sem fim.

![alt text](image-2.png)

Nessa imagem conseguimos ver as ferramentas que usamos em cada parte do DevOps.

O DevOps tem 5 estágios básicos do seu ciclo de vida, são eles:
- Desenvolvimento contínuo;
- Testes contínuos;
- Integração contínua;
- Deploy contínuo;
- Monitoramento contínuo.

![alt text](image-3.png)

Na imagem é possível visualizar de qual estágio cada uma das atividades participa.

Em outros modelos de desenvolvimento de Software, eram enfrentados alguns desafios como, por exemplo, o primeiro passo era planejar tudo, depois codar tudo, depois testar... Com o DevOps não é assim, já que o produto é dividido em pequenas partes e essas partes são entregues com base em seus recursos. O produto inteiro **NÃO** é entregue em uma única release!

![alt text](image-4.png)


## **DESENVOLVIMENTO CONTÍNUO**
- A parte de Desenvolvimento contínuo envolve as atividades de **"planejamento"** e **"desenvolvimento"** que vimos anteriormente, já que quando falamos de desenvolver continuamente, estamos falando de constante planejamento de melhorias no produto e o desenvolvimento ja faz jus ao por que estar ai.

- A visão acerca do projeto de Software é decidida durante a fase de planejamento.

- O código pode ser desenvolvido em qualquer linguagem, isso se torna "indiferente para a prática de DevOps, mas ele sempre vai estar sob a ótica do **Sistema de Controle de Versionamento**.

### **POR QUÊ VERSIONAMENTO DE CÓDIGO É IMPORTANTE?**
✅ **As versões são mantidas** para manter uma única fonte da aplicação.  
✅ Utilizando um **código-fonte centralizado e único**, as **operações podem acessar o mesmo código que que é planejado para a próxima release**.  
✅ É fácil **realizar o rollout** de um trecho de código com falha ou de uma release completa.  

Ou seja, quando falamos de **Desenvolvimmento Contínuo** o DevOps entra em cena na parte do controle de versão, o famoso **GIT**.

![alt text](image-5.png)

## **TESTES CONTÍNUOS**
Testes são uma parte mais simples do ciclo do DevOps. Eles cobrer a parte de Build e Test, então se torna meio intuitivo. O código será constantemente testado para saber se está quebrando conforme o desenvolvimento ou não, o mesmo vale para o build.

<img src="image-6.png" alt="Fluxo de Implantação" width="800" />

## **INTEGRAÇÃO CONTÍNUA (CI)**

#### **O QUE É CI?**
- Integração contínua é um processo automatizado de **Build** e **Testes**, ou seja, no processo de CI temos build automatizado acompanhado de testes automatizados.

- O CI ajuda a detectar e localizar os erros de forma mais rápida e fácil. Essa afirmação se comprova quando ocorrem dois builds, e no 1° estava tudo funcionando perfeitamente, já no 2° foi retornado erros. Para localizar os erros do 2° build é só verificar as alterações perante o 1° e localizar o que pode estar causando a quebra.

- O CI não é sobre resolver o bug, mas sim sobre **encontrá-lo com mais facilidade e mais rápido**.




























































































