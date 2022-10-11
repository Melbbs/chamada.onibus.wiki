# 1. Introdução
## 1.1 Finalidade
Este documento possui como finalidade a elucidação das questões relacionadas à implementação arquitetural do projeto Chamada do Ônibus, desenvolvido nas disciplinas de Métodos de Desenvolvimento de Software e Gestão de Portfólios e Projetos de Software, que possui como clientes principais alunos, responsáveis e motorista.
## 1.2 Escopo
Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.
# 2. Visão dos Casos de Uso
![Diagrama Projeto drawio](https://user-images.githubusercontent.com/112480201/192605068-dae1250d-e71c-4b52-af4d-049fbf55e821.png)
## 2.1 Atores de Casos de Uso
| Ator  | Descrição |
| ------------- | ------------- |
| Aluno  | Irá registrar entrada e saída; poderá consultar seus dados; avisa que vai faltar |
| Responsável | Recebe notificações, caso o aluno entre ou saia do ônibus  |
| Motorista | Recebe o pagamento e coloca no sistema quando não haverá ônibus |
| Sistema | Registra entradas e saídas do ônibus; notifica o responsável por sms; notifica quando não haverá ônibus |

## 2.2 Descrições de Casos de Uso
| Caso de uso  | Descrição |
| ------------- | ------------- |
| UC01 - Sistema  | Visualiza se o aluno entrou. |
| UC02 - Aluno   | Avisa que vai faltar.  |
| UC03 - Sistema  | Registra entrada e saída do aluno.  |
| UC04 - Sistema | Notifica o responsável com SMS. |  
| UC05 - Motorista  | Notifica quando não haverá ônibus.  |
| UC06 - Sistema   | Notifica quando receber o pagamento.  |

 

# 3 Visão Lógica

## 3.1 Classe
![Diagrama sem nome drawio (1)](https://user-images.githubusercontent.com/112514774/195021749-bf963a94-b0e5-4a1b-95b4-4fc5e73f6542.png)

