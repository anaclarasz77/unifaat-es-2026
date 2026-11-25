# TF 13 · Arquitetura de Software

Nome: Ana Clara Santos de Souza  
RA: 6326207  
GitHub: https://github.com/anaclarasz77

> Responda cada questão em texto corrido, de 5 a 10 linhas, com as suas palavras e fundamentando o que afirmar. Não copie o slide nem o briefing. Apague as linhas entre parênteses ao responder.

---

## Questão 1

Defina arquitetura de software e explique a diferença entre arquitetura e engenharia de software. Por que as duas precisam andar juntas em um projeto?

**Resposta:**

Arquitetura de software é o conjunto de decisões que define como um sistema será organizado, quais serão suas partes e como elas vão se comunicar. Ela envolve escolhas que podem ser difíceis e caras de mudar depois, como a estrutura do sistema e o banco de dados utilizado. Já a engenharia de software está relacionada aos conhecimentos e às práticas necessários para desenvolver um sistema com qualidade, como programação, testes e organização do código. As duas precisam trabalhar juntas porque não adianta ter um código bem escrito se a estrutura do sistema foi mal planejada. Da mesma forma, não adianta ter uma arquitetura bem desenhada se ela não for aplicada corretamente no desenvolvimento. Por isso, a engenharia fornece a base e a arquitetura orienta as decisões mais importantes do projeto.

---

## Questão 2

Existe uma disciplina chamada Engenharia de Software, mas não existe uma chamada Arquitetura de Software. Explique por que isso acontece e em que momentos do curso a arquitetura passa a ser estudada.

**Resposta:**

Isso acontece porque a engenharia de software ensina uma base de conhecimentos que todos os profissionais da área precisam ter, independentemente da especialidade que escolherem. Já a arquitetura depende do tipo de sistema e da área em que estamos trabalhando, por isso não existe apenas uma forma de aplicá-la. Durante o curso, primeiro aprendemos fundamentos como lógica, programação, estruturas de dados, orientação a objetos e Git. Depois, a arquitetura começa a aparecer dentro de matérias específicas, como banco de dados, desenvolvimento web e infraestrutura. Em cada uma delas aprendemos a tomar decisões de acordo com as necessidades daquela área. Mais adiante, esses conhecimentos se juntam para formar a arquitetura do sistema completo. 

---

## Questão 3

Explique o conceito de custo de reversão e por que as decisões arquiteturais são as mais difíceis de desfazer. Apresente um exemplo de decisão fácil de reverter e um de decisão difícil de reverter, justificando a diferença.

**Resposta:**

Custo de reversão é o esforço, o tempo e o dinheiro necessários para desfazer uma decisão que já foi tomada em um projeto. As decisões arquiteturais costumam ser mais difíceis de reverter porque afetam várias partes do sistema e podem exigir muitas mudanças. Um exemplo de decisão fácil de mudar é o nome de uma variável, pois basta alterar o nome no código sem prejudicar toda a estrutura. Já trocar o banco de dados de um sistema que está funcionando há bastante tempo pode ser muito mais complicado. Isso acontece porque existem dados armazenados, funcionalidades conectadas e partes do sistema que dependem daquele banco. Por isso, é importante pensar nas consequências das escolhas antes de implementá-las.

---

## Questão 4

Com o uso de IA, o profissional passa a escrever menos código. Quais competências ganham importância nesse cenário e por quê? Avalie criticamente a afirmação "a IA vai nivelar o conhecimento entre os profissionais".

**Resposta:**

Com a inteligência artificial ajudando a escrever códigos, o profissional precisa desenvolver ainda mais a capacidade de analisar problemas, tomar decisões e revisar o que foi produzido. Também ganha importância saber interpretar códigos, entender as necessidades do cliente e identificar possíveis erros ou falhas de segurança. Na minha opinião, a IA não vai nivelar completamente o conhecimento entre os profissionais, porque todos podem ter acesso à mesma ferramenta, mas nem todos sabem utilizá-la da mesma maneira. Quem possui uma boa base técnica consegue fazer perguntas melhores, identificar erros e aproveitar melhor as respostas. Já quem não possui conhecimento pode acabar aceitando informações incorretas sem perceber. Portanto, acredito que a IA funciona como uma ferramenta que amplia o conhecimento de quem busca aprender, mas não substitui o estudo e a experiência.

---

## Questão 5

Descreva as responsabilidades do Tech Lead e do PO e explique onde elas podem entrar em conflito. Em seguida, explique por que o conhecimento do domínio do cliente (DDD) e a escrita de uma especificação (spec) são tão importantes para quem trabalha com IA.

**Resposta:**

O Tech Lead é responsável por orientar as decisões técnicas, cuidar da qualidade do código e definir como o sistema será desenvolvido. Já o PO (Product Owner) cuida das necessidades do cliente, define prioridades e decide quais funcionalidades devem ser entregues primeiro. Pode acontecer um conflito quando o PO deseja entregar muitas funcionalidades em pouco tempo, enquanto o Tech Lead percebe que isso pode prejudicar a qualidade do sistema. O conhecimento do domínio do cliente é importante porque permite entender as regras e as necessidades reais do negócio, utilizando o DDD para aproximar o desenvolvimento da realidade do cliente. A spec também é essencial porque descreve o que o sistema precisa fazer, incluindo regras, exemplos e critérios para considerar uma funcionalidade pronta. Quando trabalhamos com IA, uma especificação bem escrita ajuda a orientar a ferramenta e diminui as chances de ela gerar um código que funciona, mas não atende ao que o cliente realmente precisa.

---

## Questão 6

Defina MVP, estimativa de prazo e escalabilidade e explique como cada um influencia as decisões de arquitetura. Escolha uma abordagem do repertório de arquitetura vista em aula (EDA, DDD ou SDD) e diga em que tipo de problema você a aplicaria.

**Resposta:**

MVP é a versão mínima viável de um produto, que possui apenas as funcionalidades essenciais para entregar valor ao usuário e permitir melhorias com base na experiência de uso. A estimativa de prazo é a previsão do tempo necessário para desenvolver o projeto, considerando também testes, correções e outras etapas além da programação. Já a escalabilidade é a capacidade de um sistema continuar funcionando bem mesmo quando aumenta a quantidade de usuários ou de informações. Esses três conceitos influenciam a arquitetura porque ajudam a decidir o que realmente precisa ser desenvolvido, quanto tempo será necessário e como preparar o sistema para crescer sem gastar recursos desnecessariamente. Uma abordagem que eu utilizaria seria o DDD, principalmente no desenvolvimento de um sistema para uma empresa com regras de negócio específicas. Ele ajudaria a organizar o software de acordo com as necessidades do cliente, utilizando termos que todos entendam e mantendo as regras de negócio bem organizadas.

