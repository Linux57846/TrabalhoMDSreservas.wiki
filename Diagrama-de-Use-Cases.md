# Diagrama de Use Cases

O diagrama de Use Cases representa as principais funcionalidade do sistema reservas@UÉvora e a interaçao dos diferentes atores com o sistema. Foram identificados cinco atrores principais: Aluno, Docente, Funcionario, Gestor e Administrador.

O diagrama apresenta as funcionalidades disponiveis para cada perfil, incluindo a pesquisa e reserva de espaços, requisição de equipamentos, gestao de recursos, aprovação de pedidos e administração do sistema.

<img width="610" height="2039" alt="use cases" src="https://github.com/user-attachments/assets/9f4ed964-0fb3-4437-b167-e70fef357c38" />

## Descrição dos atores

Os atores representam os diferentes tipos de utilizadores que interagem com o sistema. Cada ator tem permissoes e responsabilidades especificas.
| Ator | Descrição |
|---|---|
| Utilizador Autenticado | Utilizador com sessão iniciada que pode pesquisar espaços e equipamentos, efetuar reservas, requisitar equipamentos e consultar os seus pedidos. |
| Aluno | Pode utilizar as funcionalidades gerais, respeitando as restrições de acesso aos espaços e o limite semanal de horas. |
| Docente | Pode efetuar reservas e requisitar equipamentos. As reservas de salas de reunião são aprovadas automaticamente, se estiverem disponíveis. Também pode identificar reservas como atividades letivas. |
| Funcionário | Pode utilizar as funcionalidades gerais e reservar salas de reunião com aprovação automática, se estiverem disponíveis. |
| Gestor | Pode utilizar as funcionalidades gerais e gerir os espaços e equipamentos sob a sua responsabilidade, incluindo a aprovação e rejeição de pedidos. |
| Administrador | Pode gerir departamentos e serviços, registar gestores e associá-los aos respetivos departamentos ou serviços. |

## Descrição das funcioalidades

| ID | Funcionalidade | Descrição |
|---|---|---|
| UC01 | Autenticar utilizador | Permite ao utilizador iniciar sessão no sistema. |
| UC02 | Pesquisar espaços disponíveis | Permite pesquisar espaços através de filtros como data, horário, edifício e capacidade. |
| UC03 | Pesquisar equipamentos disponíveis | Permite consultar a disponibilidade de equipamentos. |
| UC04 | Efetuar reserva de espaço | Permite solicitar a reserva de um espaço. |
| UC05 | Efetuar reserva recorrente | Permite solicitar reservas repetidas até uma determinada data. |
| UC06 | Requisitar equipamento | Permite solicitar equipamentos de forma independente ou associados a uma reserva. |
| UC07 | Cancelar reserva | Permite cancelar uma reserva própria, desde que sejam respeitados os prazos definidos. |
| UC08 | Cancelar requisição | Permite cancelar uma requisição de equipamento própria, respeitando as condições estabelecidas. |
| UC09 | Confirmar utilização do espaço (Check-in) | Permite confirmar a presença do utilizador no espaço reservado, evitando que a reserva seja libertada automaticamente por falta de comparência. |
| UC010 | Consultar reservas e requisições | Permite consultar as reservas e requisições efetuadas, incluindo o respetivo estado e histórico. |
| UC011 | Classificar reserva como atividade letiva | Permite ao docente identificar uma reserva como atividade letiva, dando-lhe prioridade sobre outras reservas, de acordo com as regras do sistema. |
| UC012 | Gerir espaços | Permite ao gestor criar, consultar, alterar e desativar espaços pertencentes ao departamento ou serviço sob a sua responsabilidade. |
| UC013 | Gerir equipamentos | Permite ao gestor registar, consultar e atualizar os equipamentos disponíveis, incluindo os respetivos tipos e quantidades. |
| UC014 | Aprovar pedido | Permite ao gestor aprovar pedidos de reserva ou requisição de equipamentos que estejam pendentes e sejam da sua responsabilidade. |
| UC015 | Rejeitar pedido | Permite ao gestor rejeitar pedidos pendentes, sendo obrigatório indicar o motivo da rejeição. |
| UC016 | Registar levantamento de equipamento | Permite ao gestor registar a entrega do equipamento requisitado ao utilizador. |
| UC017 | Registar devolução de equipamento | Permite ao gestor registar a devolução do equipamento, indicando o seu estado de conservação e eventuais danos. |
| UC018 | Gerir períodos de indisponibilidade | Permite ao gestor indicar períodos em que determinados espaços ou equipamentos não podem ser utilizados, por exemplo, devido a manutenção. |
| UC019 | Consultar reservas dos recursos geridos | Permite ao gestor consultar as reservas e requisições associadas aos recursos sob a sua responsabilidade. |
| UC020 | Consultar histórico e taxa de ocupação | Permite ao gestor consultar o histórico de utilização dos espaços e analisar a respetiva taxa de ocupação. |
| UC021 | Gerir departamentos e serviços | Permite ao administrador criar, consultar, alterar e gerir os departamentos e serviços da universidade. |
| UC022 | Registar e associar gestores | Permite ao administrador registar contas de gestores e associá-las aos departamentos ou serviços correspondentes. |