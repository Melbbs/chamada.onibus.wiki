# 1 Introdução
### 1.1 Propósito
 Facilitar a organização e a ter um controle dos alunos que fazem uso do ônibus.
### 1.2 Escopo
Criar um APP para os alunos e responsáveis dos mesmos. Onde os alunos terão acesso ao ônibus através do QR CODE e seus responsáveis receberão uma notificação.
### 1.3 Visão geral
Evitar que pessoas fora os alunos façam uso do transporte escolar, causando a insuficiência de assentos para os alunos e colocando em risco sua segurança nas estradas.

# 2 Posição
### 2.1 Oportunidade de Negócios
Não existe uma forma de monitorar as entradas e saídas dos alunos que fazem uso do ônibus. Nosso projeto busca solucionar esse problema, por meio da criação de um app, que será disponibilizado aos alunos e seus responsáveis. Com o app, o aluno poderá marcar presença, informar quando não irá utilizar o transporte, o app também mandará notificações aos responsáveis sobre essas e outras informações. 

### 2.2 Instrução do problema
|  | |
| ------------- | ------------- |
| O problema seria| A dificuldade para monitorar e organizar os usuários do ônibus  |
| O que afeta   | Alunos e Responsáveis    |
|Cujo impacto é |A falta de controle e organização no transporte     |
|Uma boa solução seria | A criação de um app que seria usado pelos alunos para marcarem presença; avisarem quando não irão usar o ônibus e etc.  |   

### 2.3 Instrução de posição do produto
|  |  |
| ------------- | ------------- |
| Para | Alunos e seus responsáveis |  |
| Que  | Precisam de uma ferramenta para o controle e organização do ônibus |
| O(A)  | Estudante|
| Que   | Faz uso do ônibus para chegar até a escola, para poder ajudar na organização e controle do mesmo  |
| Diferente do | modo que é feito esse controle hoje em dia  |
| Nosso produto | É uma alternativa simples para solucionar o problema existente |


# 3 Descrição da Parte Interessada e do Usuário
### 3.1 Resumo da parte interessada
|      Nome         |          Descrição               |            Responsabilidade         |
|-------------------|----------------------------------|-------------------------------------|
| Equipe de desenvolvimento| Estudantes do IFPI Campus Angical da disciplina de APS | Desenvolver e implementar o software|
| Equipe de gestão  de projeto| Estudantes do IFPI Campus Angical Info 2| Identificar problemas e apontar caminhos para a solução|
| Clientes          | Alunos dos ônibus e motoristas   | Disponibilizar informações sobre os alunos|


### 3.2 Resumo do usuário
|     Nome    |                    Descrição                           |
|-------------|--------------------------------------------------------|
| Aluno       | Utilizará o software para validação de entrada e saída |         
| Responsáveis| Serão notificados sobre a presença dos alunos no ônibus|
| Motorista   | Será notificado na falta de alunos                     |
### 3.3 Ambiente de usuário
O software será usado em todos os navegadores.
# 3.4 Perfis dos usuários

### 3.4.1 Alunos
|  Representantes    |                     Usuário                     |
|--------------------|-------------------------------------------------|
|    Descrição       | O usuário precisa ter seu nome na chamada do ônibus, para ter um controle de quem pode ou não entrar, e não correr o risco de ser esquecido|  
|       Tipo         | Aluno/Professor do IFPI|
| Responsabilidades  | Ter o nome na chamada, e comparecer ao ônibus na hora certa|
|Critérios de sucesso| Não esquecer alunos na escola e não permitir que alunos de outras cidades usem o transporte|
| Envolvimento       | Alto|
| Comentário/Problemas| - |

### 3.4.2 Responsável
| Representantes |                            Usuário                     |
|----------------|--------------------------------------------------------|
|   Descrição    | O usuario será notificado, caso ocorra algum problema com o aluno|
|     Tipo       | Pais de Alunos e Responáveis|
|Responsabilidades|Receber informações relacionadas ao aluno, no ônibus|
|Critérios de sucesso| O responsável terá um controle sobre o perurso do aluno|
|   Envolvimento | Médio|
|Comentários/Problemas| - |

### 3.4.3 Motorista
| Representantes |                            Usuário                     |
|----------------|--------------------------------------------------------|
|   Descrição    | O usuário terá a responsabilidade de levar os alunos para casa. Através do aplicativo o usuário saberá quando todos os alunos já estiverem no transporte, os alunos que faltaram, e a hora que já poderá sair|
|     Tipo       | Motorista do Ônibus
|Responsabilidades| Receber informações dos alunos em relação ao ônibus, Registrar o percuso dos alunos, e transmitir informações sobre o ônibus e alunos|
|Critérios de sucesso| O usuário teré o contole dos alunos que estão ou não no ônibus|
|    Envolvimento    | Alto|
|Comentários/Problemas| - |
### 3.5 Principais necessidades da parte interessada ou do Usuário
|      Necessidades                 | Prioridades |             Interesses              | Solução atual | Solução Proposta |
|-----------------------------------|-------------|-------------------------------------|---------------|------------------|
|Controlar a transportação do aluno | Média       |Manter o Controle dos alunos no ônibus. Não permitir a entrada de estudantes estranhos ao ônibus|Fazer a utilização de um aplicativo, onde mostra a presença de um aluno|Fazer utilização de um aplicativo que prove que o aluno pertence ao ônibus, Ter um controle maior de quem está ou não no ônibus. Assim que feita a chamada o sitema indica quem está presente. Para o sistema mostrar a falta/presença do aluno na segunda chamada(saída), é necessário que o este seja identificado na primeira chamada(chegada).
|Notificar os alunos| Média | O aluno deve estar no hosário certo, para a saída do ônibus e não perde-lo| Enviar uma mensagem através do aplicativo, para todos os estudantes, caso ele ja esteja no ônibus, a mensagem notifica apenas quem ainda está em falta| O aluno deverá, após receber a notificação, ao chegar no ônibus, marcar um 'ok', para mostrar que ja está presente.
                                                                                                                   
# 4 Visão Geral do Produto
### 4.1 Perspectiva do Produto
O sistema irá oferecer uma maneira informatizada e eficiente de controlar a entrada e saída do aluno usando um leitor de QRcode. O aluno vai fazer uma identificação de cadastramento, o nome do aluno, horário de entrada e SMS informando os pais se o aluno está no ônibus. 

### 4.2 Resumo das capacidades
| Benefício para o aluno e responsáveis:                                           | Recursos de suporte: |
| ------------- | ------------- |
| Possuir um controle de chegada e saída do ônibus; | A entrada e saída será verificada pelo QRCODE após a apresentação do mesmo;  |
| Manter os responsáveis sempre informados sobre os horários de saída e chegada do ônibus;  | Envio de SMS para o(s) responsável(is) após o aluno usar o QRCODE durante a entrada e saída do ônibus;  |
| Obter informações referentes as faltas dos alunos no ônibus;  | Um monitoramento do ônibus sobre seu processo;  |




# 5 Recursos do Produto
### 5.1 Manter Aluno, Responsável e Motorista
O sistema vai manter o cadastro dos alunos, responsáveis e motorista.
### 5.2 Controlar Entrada dos alunos 
O motorista teria uma frequência para saber se todos os alunos estão no ônibus e seus respectivos pontos de entrada.
### 5.3 Notificar o responsável
O responsável será notificado sobre localização do ônibus em tempo real e receberá uma notificação com antecedência se haverá ônibus no dia seguinte.
### 5.4 Controle de pagamentos
Os alunos serão notificado sobre o dia de pagamento. E o motorista será notificado quando ocorresse um pagamento e teria um um controle de quem já pagou e de quem esta em debito.
### 5.5 Saída do ônibus
Os alunos seriam notificados do horário de saída do ônibus de cada ponto. 