# Diagrama de Use Cases

O diagrama de Use Cases representa as principais funcionalidade do sistema reservas@UÉvora e a interaçao dos diferentes atores com o sistema. Foram identificados cinco atrores principais: Aluno, Docente, Funcionario, Gestor e Administrador.

O diagrama apresenta as funcionalidades disponiveis para cada perfil, incluindo a pesquisa e reserva de espaços, requisição de equipamentos, gestao de recursos, aprovação de pedidos e administração do sistema.

<img width="610" height="2039" alt="use cases" src="https://github.com/user-attachments/assets/9f4ed964-0fb3-4437-b167-e70fef357c38" />

## Descrição dos atores

Os atores representam os diferentes perfis de utilizadores e sistemas externos que interagem com a plataforma, cada um com permissões e responsabilidades específicas.

| Ator | Descrição |
| :--- | :--- |
| **Utilizador** | Ator base (generalização) que representa qualquer utilizador autenticado no sistema com acesso às funcionalidades gerais de pesquisa, reserva de espaços, confirmação, cancelamento e requisição de equipamentos. |
| **Aluno** | Herda de *Utilizador*. Pode pesquisar recursos e efetuar reservas apenas em espaços permitidos a alunos, respeitando o limite máximo de 8 horas anuais. As suas reservas exigem sempre aprovação do gestor e só pode requisitar equipamento associado a uma reserva de espaço. |
| **Docente** | Herda de *Utilizador*. Pode efetuar reservas regulares e requisitar equipamentos (com aprovação automática em salas de reunião ou espaços do seu departamento), tendo ainda permissão exclusiva para registar **Atividades Letivas**, que possuem prioridade sobre outras reservas. |
| **Funcionário** | Herda de *Utilizador*. Pode utilizar as funcionalidades gerais de pesquisa, requisição de equipamentos e reserva de espaços, beneficiando de aprovação automática em salas de reunião ou espaços do seu departamento. |
| **Gestor de Departamento** | Herda de *Utilizador* (podendo efetuar reservas em nome próprio). É responsável por gerir os espaços e equipamentos do seu departamento, aprovar ou rejeitar pedidos, marcar indisponibilidades (obras/manutenção), registar levantamentos/devoluções e consultar relatórios de ocupação. |
| **Administrador** | Responsável pela configuração global do sistema, nomeadamente a criação e gestão de departamentos/serviços e o registo e associação dos respetivos gestores. |
| **Serviço de E-mail (Google Mail)** | Ator secundário (sistema externo) responsável pelo envio de notificações por correio eletrónico aos utilizadores sempre que ocorrem alterações relevantes nas suas reservas ou requisições. |

## Descrição das funcionalidades

| ID | Funcionalidade | Descrição |
| :--- | :--- | :--- |
| **UC01** | Controlo de Acesso (Autenticar) | Permite validar a identidade e as permissões do utilizador no sistema. É incluído (`<<include>>`) obrigatoriamente nas operações de reserva, requisição e gestão. |
| **UC02** | Pesquisar Espaços e Equipamentos Disponíveis | Permite consultar a disponibilidade de espaços e equipamentos para uma determinada data e hora, aplicando filtros como edifício, tipo de espaço, lotação mínima ou departamento. |
| **UC03** | Reservar Espaço | Permite a um utilizador submeter um pedido de reserva para um espaço disponível, validando regras como lotação máxima, restrições de perfil e conflitos de horário. |
| **UC04** | Reservar Atividade Letiva | Especialização de *Reservar Espaço* exclusiva para docentes, destinada à marcação de aulas ou avaliações com prioridade sobre reservas não letivas. |
| **UC05** | Configurar Recorrência Semestral | Extensão opcional (`<<extend>>`) de *Reservar Espaço* que permite agendar uma reserva periódica (semanal/quinzenal) até ao limite de um semestre letivo. |
| **UC06** | Cancelar Reservas Não Letivas Conflituantes | Extensão condicional (`<<extend>>`) de *Reservar Atividade Letiva* acionada automaticamente quando uma atividade letiva aprovada colide com reservas não letivas já existentes, cancelando-as e notificando os afetados. |
| **UC07** | Confirmar Reserva (Check-in) | Permite ao utilizador confirmar a utilização efetiva do espaço até 45 minutos antes do início da reserva, evitando o registo de não comparência e a libertação automática do espaço. |
| **UC08** | Cancelar Reserva | Permite ao utilizador anular uma reserva previamente efetuada, desde que respeite a antecedência mínima exigida (24 horas antes do início). |
| **UC09** | Requisitar Equipamento | Permite solicitar o empréstimo de equipamentos disponíveis (de forma isolada para docentes/funcionários ou associada a uma reserva de espaço no caso dos alunos). |
| **UC10** | Aprovar / Rejeitar Pedidos | Permite ao gestor avaliar pedidos pendentes de reserva de espaços ou requisição de equipamentos do seu departamento, rejeitando automaticamente pedidos sobrepostos ao aprovar um. |
| **UC11** | Gerir Espaços e Equipamentos | Permite ao gestor criar, editar e remover (remoção lógica, preservando o histórico) os espaços e tipos/unidades de equipamento afetos ao seu departamento. |
| **UC12** | Marcar Indisponibilidade (Manutenção / Obras) | Permite ao gestor bloquear temporariamente um espaço ou equipamento por motivo de obras ou reparação, cancelando reservas futuras afetadas e notificando os utilizadores. |
| **UC13** | Registar Levantamento e Devolução | Permite ao gestor registar a entrega e a devolução de equipamentos requisitados, atualizando o estado operacional do material e aplicando bloqueios em caso de atraso. |
| **UC14** | Consultar Histórico e Taxa de Ocupação | Permite ao gestor listar o histórico de utilizações, consultar regras ativas e visualizar a taxa de ocupação dos espaços do seu departamento. |
| **UC15** | Gerir Departamentos e Gestores | Permite ao administrador criar e gerir departamentos ou serviços da instituição, bem como registar gestores e associá-los às respetivas unidades. |
| **UC16** | Enviar Notificação | Regista notificações internas no sistema e comunica com o serviço externo de e-mail para alertar os utilizadores sobre aprovações, rejeições, cancelamentos ou prazos de devolução. |