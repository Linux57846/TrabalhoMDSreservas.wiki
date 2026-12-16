### Versão inicial
<img width="900" alt="Diagrama de Classes (Versão inicial)" src="https://github.com/user-attachments/assets/cd1d4265-bb05-4b2e-891f-0e3135d05806" />

### Versão atualizada (16/12/2026)
<img width="2217" height="1115" alt="Diagrama de Classes (Atualizado)" src="https://github.com/user-attachments/assets/c176b730-4ec6-47e1-bd77-c896fdf85f53" />

# Análise Textual do Diagrama de Classes

O diagrama de classes representa a estrutura conceptual do sistema **reservas@UÉvora**, capturando as entidades do domínio, as suas propriedades, operações relevantes e associações. Por se tratar de um modelo conceptual, foram omitidos detalhes de implementação física (como identificadores de base de dados ou métodos triviais de leitura e escrita), privilegiando-se a clareza das relações e das regras de negócio.

---

## 1. Utilizadores e Perfis Organizacionais

A modelação dos utilizadores reflete diretamente a hierarquia definida no diagrama de Use Cases, recorrendo à generalização/herança para evitar duplicação de propriedades e comportamentos comuns.

* **`Utilizador` (Classe Abstrata):** Representa qualquer utilizador autenticado capaz de efetuar pedidos e receber notificações. É declarada como abstrata porque ninguém existe no sistema apenas como utilizador genérico, assumindo sempre um perfil concreto.
  * **Atributos e Operações:** Guarda os dados de identificação (`nome`, `email`) e a operação `+ autenticar() : boolean`. Para suportar as regras de penalização (RU08, RU19), inclui `naoCompareciasConsecutivas`, `reincidenciasBloqueio` (número de bloqueios já aplicados, usado para duplicar a duração do bloqueio em reincidências) e duas datas opcionais (`[0..1]`): `bloqueadoEspacosAte`, aplicada por não comparências consecutivas não justificadas, e `bloqueadoEquipamentosAte`, aplicada por atraso na devolução. Os dois bloqueios são independentes: o atraso na devolução nunca restringe a reserva de espaços.
* **`Aluno`:** Especializa `Utilizador`. Além do `numeroAluno`, possui o atributo derivado `/horasReservadasSemana` (calculado a partir das suas reservas aprovadas na semana corrente) e uma restrição explícita (`{Limite máximo de horas semanais (parametrizável); reservas exigem sempre aprovação do gestor}`).
* **`Docente` e `Funcionario`:** Especializam `Utilizador`, acrescentando os respetivos números institucionais (`numeroDocente` e `numeroFuncionario`). Ambos mantêm uma associação de pertença (`*` para `1`) com `Departamento`, registando o seu enquadramento orgânico na universidade.
* **`GestorDepartamento`:** Especializa `Utilizador`, herdando a capacidade de efetuar reservas e requisições em nome próprio (com as permissões de docente/funcionário). Possui uma associação de `1..*` para `1..*` com `Departamento` (um gestor pode ser responsável por vários departamentos ou serviços e cada departamento pode ter vários gestores) e concentra as operações de decisão e controlo operacional: `aprovarPedido()`, `rejeitarPedido(motivo)`, `registarLevantamento()` e `registarDevolucao(unidade, estado)`.
* **`Administrador`:** Representado como classe independente de `Utilizador`, uma vez que não efetua reservas nem requisições. Tem `nome`, `email` e `autenticar()` próprios e atua apenas na configuração estrutural da plataforma (departamentos e gestores) através da associação `cria / gere` (`1` para `*`) com `Departamento`.

---

## 2. Estrutura Organizacional e Recursos

Este grupo modela o património físico da instituição e a forma como a sua disponibilidade é controlada ao longo do tempo.

* **`Departamento`:** Representa a unidade orgânica detentora dos recursos (`nome` e `codigo`). Mantém relações de **composição (`*--`)** com `Espaco` (`1` para `*`) e `TipoEquipamento` (`1` para `*`), indicando que os espaços e equipamentos estão estruturalmente dependentes da existência de um departamento responsável.
* **`Espaco`:** Modela as salas, auditórios ou laboratórios (`nome`, `edificio`, `tipo`, `lotacaoMaxima`, `equipamentoFixo`, `horaAbertura`, `horaFecho`).
  * **Regras de Negócio:** O atributo booleano `permiteAlunos` define se o espaço é elegível para reservas de estudantes. O atributo `ativo`, suportado pela operação `removerLogicamente()`, garante que a eliminação de um espaço apenas o oculta de novas pesquisas, preservando todo o histórico de reservas passadas. Inclui ainda `calcularTaxaOcupacao(dia)` para apurar a ocupação diária entre as 08h00 e as 20h00 (horário de funcionamento).
* **`TipoEquipamento` e `UnidadeEquipamento`:** Para resolver a ambiguidade entre a quantidade catalogada e o controlo de unidades avariadas, separou-se o catálogo (`TipoEquipamento`, com `nome`, `categoria`, `quantidadeTotal`, `/quantidadeOperacional` e `ativo` / `removerLogicamente()`) dos exemplares físicos (`UnidadeEquipamento`) através de uma **composição (`1` para `1..*`)** — um tipo de equipamento é composto por uma ou mais unidades individuais (`codigoInventario` e `estado`) que não existem sem o respetivo tipo.
  * **Propriedade Derivada:** Em `TipoEquipamento`, o atributo `/quantidadeOperacional` é derivado, contabilizando apenas as instâncias de `UnidadeEquipamento` cujo estado seja `OPERACIONAL`, excluindo material danificado ou em manutenção do stock disponível.
* **`Indisponibilidade`:** Regista períodos de bloqueio extraordinário (`dataInicio`, `dataFim`, `motivo`) por obras ou reparação. Está associada a um `Espaco` ou a uma `UnidadeEquipamento` (`0..1` para cada, sendo obrigatório exatamente um dos dois), permitindo suspender temporariamente um recurso específico, cancelar as reservas/requisições afetadas e notificar os utilizadores.

---

## 3. Reservas, Requisições e Notificações

Estas classes materializam as interações dinâmicas entre os utilizadores e os recursos do sistema.

* **`ReservaEspaco`:** Centraliza o pedido e o ciclo de vida da ocupação de uma sala (`dataInicio`, `dataFim`, `numParticipantes`, `finalidade`, `tipo`, `unidadeCurricular`, `estado` e `motivoEstado`).
  * **Atributos e Operações:** O atributo `tipo` (`TipoReserva`: `NORMAL`, `LETIVA` ou `EXAME`) distingue as reservas com prioridade: atividades letivas cancelam reservas não letivas sobrepostas e, em fim de semestre, as reservas de exame prevalecem sobre as restantes e sobre as ocorrências recorrentes. O atributo opcional `unidadeCurricular` identifica a disciplina nas reservas letivas e `motivoEstado` guarda a justificação de rejeição ou cancelamento. A operação `confirmarCheckIn()` permite confirmar a utilização entre 45 minutos antes e a hora de início, passando o estado a `CONFIRMADA`. A operação `cancelar()` valida a antecedência mínima de 24 horas.
  * **Associações:** Liga cada reserva a exatamente `1` `Utilizador` (`efetua`) e a `1` `Espaco` (`alvo de`).
* **`Recorrencia`:** Modela o agendamento periódico semanal (`periodicidade` e `dataLimite`). Mantém uma associação opcional (`0..1` para `1..*`) com `ReservaEspaco`: uma reserva pode ser pontual (`0`) ou pertencer a uma série recorrente que agrupa várias ocorrências (`1..*`), cada uma com a sua própria reserva individual.
* **`RequisicaoEquipamento`:** Regista o empréstimo de material (`quantidade`, `dataLevantamentoPrevista`, `dataDevolucaoPrevista`, `dataLevantamentoEfetiva`, `dataDevolucaoEfetiva`, `estado` e `motivoEstado`), distinguindo o período solicitado das datas reais de entrega e devolução. Relaciona `1` `Utilizador` com `1` `TipoEquipamento` (o tipo pedido) e, no levantamento, com as `UnidadeEquipamento` efetivamente entregues (`aloca`), de modo a registar na devolução o estado e os danos de cada unidade.
  * **Ligação Opcional a Reserva:** A associação `0..1` com `ReservaEspaco` permite que docentes, funcionários e gestores requisitem equipamento de forma isolada, enquanto a restrição associada (`{Se o requerente for Aluno, a ligação a ReservaEspaco é obrigatória (1)}`) impõe que os alunos associem sempre o material a uma reserva de sala.
* **`Notificacao`:** Regista os alertas gerados pelo sistema (`mensagem`, `dataHora`, `lida`), que são também enviados por email. Está ligada a `Utilizador` por **composição (`1` para `*`)**, uma vez que cada notificação pertence exclusivamente ao seu destinatário e não faz sentido existir sem ele.

---

## 4. Enumerações (`<<enumeration>>`)

Para garantir a integridade dos estados e evitar valores arbitrários nos atributos críticos, foram definidas cinco enumerações:

* **`EstadoReserva`:** Estados de `ReservaEspaco`: `PENDENTE`, `APROVADA`, `REJEITADA`, `CANCELADA`, `CONFIRMADA` e `NAO_COMPARENCIA`.
* **`EstadoRequisicao`:** Estados de `RequisicaoEquipamento`: `PENDENTE`, `APROVADA`, `REJEITADA`, `CANCELADA`, `LEVANTADO` e `DEVOLVIDO`.
* **`TipoReserva`:** Prioridade da reserva: `NORMAL`, `LETIVA` e `EXAME`.
* **`EstadoEquipamento`:** Condição física de cada `UnidadeEquipamento` (`OPERACIONAL`, `DANIFICADO`, `EM_MANUTENCAO`), determinando diretamente a sua disponibilidade no stock.
* **`Periodicidade`:** Intervalos de agendamento suportados em `Recorrencia`: apenas `SEMANAL`.