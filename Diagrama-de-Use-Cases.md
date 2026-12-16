# Diagrama de Use Cases

O diagrama de Use Cases representa as principais funcionalidades do sistema **reservas@UÉvora** e a interação dos diferentes perfis e sistemas externos com a plataforma. Foram identificados o ator base **Utilizador**, cinco perfis concretos (**Aluno**, **Docente**, **Funcionário**, **Gestor de Departamento** e **Administrador**) e o ator secundário **Serviço de E-mail**.

O diagrama apresenta as funcionalidades disponíveis para cada perfil, incluindo pesquisa e reserva de espaços, requisição de equipamentos, consulta pessoal, gestão de recursos, aprovação de pedidos e administração do sistema.

### Versão inicial
<img width="900" height="450" alt="Diagrama de Use Cases (Versão inicial)" src="https://github.com/user-attachments/assets/03797330-c400-4cea-8ad3-308d85d84818" />

### Versão atualizada (16/12/2026)
<img width="1435" height="1561" alt="Diagrama de Use Cases (Atualizado)" src="https://github.com/user-attachments/assets/c9cd9fe1-e71d-4081-b407-6638e46338bd" />

## Descrição dos atores

Os atores representam os diferentes perfis de utilizadores e sistemas externos que interagem com a plataforma, cada um com permissões e responsabilidades específicas.

| Ator | Descrição |
| :--- | :--- |
| **Utilizador** | Ator base (generalização) que representa qualquer utilizador autenticado no sistema, com acesso às funcionalidades gerais de pesquisa, reserva de espaços, confirmação, cancelamento, requisição de equipamentos e consulta das suas reservas e notificações. |
| **Aluno** | Herda de *Utilizador*. Pode pesquisar recursos e efetuar reservas apenas em espaços autorizados a alunos, respeitando o limite semanal de horas parametrizado. As suas reservas exigem sempre aprovação do gestor e só pode requisitar equipamento associado a uma reserva de espaço. |
| **Docente** | Herda de *Utilizador*. Pode efetuar reservas regulares e requisitar equipamentos (com aprovação automática em salas de reuniões), tendo ainda permissão exclusiva para registar **Atividades Letivas** (incluindo exames), que possuem prioridade sobre outras reservas após aprovação do gestor. |
| **Funcionário** | Herda de *Utilizador*. Pode utilizar as funcionalidades gerais de pesquisa, requisição de equipamentos e reserva de espaços, beneficiando de aprovação automática em salas de reuniões. |
| **Gestor de Departamento** | Herda de *Utilizador* (podendo efetuar reservas em nome próprio, com aprovação automática em salas de reuniões e nos espaços dos seus departamentos). É responsável por gerir os espaços e equipamentos dos seus departamentos, aprovar ou rejeitar pedidos, marcar indisponibilidades (obras/manutenção), registar levantamentos/devoluções e consultar o histórico e a taxa de ocupação. |
| **Administrador** | Responsável pela configuração global do sistema, nomeadamente a criação e gestão de departamentos/serviços e o registo e associação dos respetivos gestores. |
| **Serviço de E-mail** | Ator secundário (sistema externo) responsável pelo envio de notificações por correio eletrónico aos utilizadores sempre que ocorrem alterações relevantes nas suas reservas ou requisições. |

## Descrição das funcionalidades

| ID | Funcionalidade | Descrição |
| :--- | :--- | :--- |
| **UC01** | Controlo de Acesso (Autenticar) | Permite o registo de alunos, docentes e funcionários com email institucional e valida a identidade e as permissões do utilizador. É incluído (`<<include>>`) em todas as operações autenticadas do sistema (`UC03`, `UC04`, `UC07`–`UC15` e `UC17`). |
| **UC02** | Pesquisar Espaços e Equipamentos Disponíveis | Permite consultar a disponibilidade de espaços e equipamentos para uma determinada data e hora, aplicando filtros como edifício, tipo de espaço, lotação mínima, equipamento fixo, categoria ou departamento. |
| **UC03** | Reservar Espaço | Permite a um utilizador submeter um pedido de reserva para um espaço disponível, validando regras como lotação máxima, horário de funcionamento, indisponibilidades, bloqueios, restrições de perfil e conflitos de horário. |
| **UC04** | Reservar Atividade Letiva | Especialização de *Reservar Espaço* exclusiva para docentes, destinada à marcação de aulas ou exames com prioridade após aprovação do gestor. |
| **UC05** | Configurar Recorrência Semestral | Extensão opcional (`<<extend>>`) de *Reservar Espaço* que permite agendar uma reserva periódica semanal até uma data limite, não superior a um semestre letivo. Cada ocorrência gera uma reserva individual e apenas as ocorrências em conflito são rejeitadas. |
| **UC06** | Cancelar Reservas Conflituantes | Extensão condicional (`<<extend>>`) de *Aprovar / Rejeitar Pedidos* (`UC10`), acionada automaticamente quando uma atividade letiva ou exame aprovado colide com reservas existentes de menor prioridade, cancelando-as e notificando os afetados. |
| **UC07** | Confirmar Reserva (Check-in) | Permite ao utilizador confirmar a utilização efetiva do espaço entre 45 minutos antes e a hora de início da reserva, evitando o registo de não comparência e a libertação automática do espaço. |
| **UC08** | Cancelar Reserva ou Requisição | Permite ao utilizador anular uma reserva ou requisição previamente efetuada, desde que respeite a antecedência mínima exigida (24 horas antes do início). |
| **UC09** | Requisitar Equipamento | Permite solicitar o empréstimo de equipamentos disponíveis, de forma isolada (docentes, funcionários e gestores) ou associada a uma reserva de espaço (obrigatório no caso dos alunos). |
| **UC10** | Aprovar / Rejeitar Pedidos | Permite ao gestor avaliar pedidos pendentes de reserva de espaços ou requisição de equipamentos do seu departamento, rejeitando automaticamente os pedidos pendentes sobrepostos ao aprovar um. A rejeição exige justificação. |
| **UC11** | Gerir Espaços e Equipamentos | Permite ao gestor criar, editar e remover (remoção lógica, preservando o histórico) os espaços e tipos/unidades de equipamento do seu departamento, bem como registar a reparação de unidades danificadas. |
| **UC12** | Marcar Indisponibilidade (Manutenção / Obras) | Permite ao gestor bloquear temporariamente um espaço ou equipamento por motivo de obras ou reparação, cancelando as reservas ou requisições afetadas e notificando os utilizadores. |
| **UC13** | Registar Levantamento e Devolução | Permite ao gestor registar a entrega e a devolução de equipamentos requisitados, atualizando o estado das unidades e aplicando, em caso de atraso, um bloqueio de 30 dias para novas requisições de equipamento (sem afetar a reserva de espaços). |
| **UC14** | Consultar Histórico e Taxa de Ocupação | Permite ao gestor listar as reservas e o histórico de utilização e visualizar a taxa de ocupação por dia útil dos espaços do seu departamento. |
| **UC15** | Gerir Departamentos e Gestores | Permite ao administrador criar e gerir departamentos ou serviços da instituição, bem como registar gestores e associá-los às respetivas unidades. |
| **UC16** | Enviar Notificação | Regista notificações internas no sistema e comunica com o serviço externo de e-mail para alertar os utilizadores sobre aprovações, rejeições e cancelamentos (por prioridade letiva/exame ou por indisponibilidade). |
| **UC17** | Consultar Reservas, Histórico e Notificações | Permite a qualquer utilizador autenticado consultar a lista e o estado das suas reservas e requisições (ativas e históricas), bem como ler as suas notificações internas. |