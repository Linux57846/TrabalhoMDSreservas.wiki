
<img width="900" height="475" alt="image" src="https://github.com/user-attachments/assets/a8f1b76c-39c7-40a2-b453-a407d78de0cd" />

```mermaid
classDiagram
  class Utilizador {
    <<abstract>>
    +String nome
    +String email
    +int naoCompareciasConsecutivas
    +int reincidenciasBloqueio
    +Date bloqueadoEspacosAte
    +Date bloqueadoEquipamentosAte
    +autenticar() boolean
  }
  class Aluno {
    +String numeroAluno
    +int horasReservadasSemana
  }
  class Docente {
    +String numeroDocente
  }
  class Funcionario {
    +String numeroFuncionario
  }
  class GestorDepartamento {
    +aprovarPedido()
    +rejeitarPedido(motivo)
    +registarLevantamento()
    +registarDevolucao(unidade, estado)
  }
  class Administrador {
    +String nome
    +String email
    +autenticar() boolean
  }
  class Departamento {
    +String nome
    +String codigo
  }
  class Espaco {
    +String nome
    +String edificio
    +String tipo
    +int lotacaoMaxima
    +String equipamentoFixo
    +Time horaAbertura
    +Time horaFecho
    +boolean permiteAlunos
    +boolean ativo
    +removerLogicamente()
    +calcularTaxaOcupacao(dia) double
  }
  class TipoEquipamento {
    +String designacao
    +String categoria
    +int quantidadeOperacional
  }
  class UnidadeEquipamento {
    +String codigoInventario
    +EstadoEquipamento estado
  }
  class Indisponibilidade {
    +Date dataInicio
    +Date dataFim
    +String motivo
  }
  class ReservaEspaco {
    +DateTime dataInicio
    +DateTime dataFim
    +int numParticipantes
    +String finalidade
    +TipoReserva tipo
    +EstadoReserva estado
    +confirmarCheckIn()
    +cancelar()
  }
  class Recorrencia {
    +Periodicidade periodicidade
    +Date dataLimite
  }
  class RequisicaoEquipamento {
    +int quantidade
    +DateTime dataLevantamento
    +DateTime dataDevolucao
    +EstadoRequisicao estado
  }
  class Notificacao {
    +String mensagem
    +DateTime dataHora
    +boolean lida
  }
  class TipoReserva {
    <<enumeration>>
    NORMAL
    LETIVA
    EXAME
  }
  class EstadoReserva {
    <<enumeration>>
    PENDENTE
    APROVADA
    REJEITADA
    CANCELADA
    CONFIRMADA
    NAO_COMPARENCIA
  }
  class EstadoRequisicao {
    <<enumeration>>
    PENDENTE
    APROVADA
    REJEITADA
    CANCELADA
    LEVANTADO
    DEVOLVIDO
  }
  class EstadoEquipamento {
    <<enumeration>>
    OPERACIONAL
    DANIFICADO
    EM_MANUTENCAO
  }
  class Periodicidade {
    <<enumeration>>
    SEMANAL
  }
  Utilizador <|-- Aluno
  Utilizador <|-- Docente
  Utilizador <|-- Funcionario
  Utilizador <|-- GestorDepartamento
  Docente "*" --> "1" Departamento : pertence
  Funcionario "*" --> "1" Departamento : pertence
  GestorDepartamento "1..*" -- "1..*" Departamento : gere
  Administrador "1" --> "*" Departamento : cria / gere
  Departamento "1" *-- "*" Espaco
  Departamento "1" *-- "*" TipoEquipamento
  TipoEquipamento "1" *-- "1..*" UnidadeEquipamento
  Indisponibilidade "*" --> "0..1" Espaco
  Indisponibilidade "*" --> "0..1" UnidadeEquipamento
  Utilizador "1" --> "*" ReservaEspaco : efetua
  ReservaEspaco "*" --> "1" Espaco : alvo de
  Recorrencia "0..1" o-- "1..*" ReservaEspaco
  Utilizador "1" --> "*" RequisicaoEquipamento : efetua
  RequisicaoEquipamento "*" --> "1" TipoEquipamento
  RequisicaoEquipamento "*" --> "0..1" ReservaEspaco : associada a
  RequisicaoEquipamento "*" --> "*" UnidadeEquipamento : unidades entregues
  Utilizador "1" *-- "*" Notificacao


# Análise Textual do Diagrama de Classes

O diagrama de classes representa a estrutura conceptual do sistema **reservas@UÉvora**, capturando as entidades do domínio, as suas propriedades, operações relevantes e associações. Por se tratar de um modelo conceptual, foram omitidos detalhes de implementação física (como identificadores de base de dados ou métodos triviais de leitura e escrita), privilegiando-se a clareza das relações e das regras de negócio.

---

## 1. Utilizadores e Perfis Organizacionais

A modelação dos utilizadores reflete diretamente a hierarquia definida no diagrama de Use Cases, recorrendo à generalização/herança para evitar duplicação de propriedades e comportamentos comuns.

* **`Utilizador` (Classe Abstrata):** Representa qualquer utilizador autenticado capaz de efetuar pedidos e receber notificações. É declarada como abstrata porque ninguém existe no sistema apenas como utilizador genérico, assumindo sempre um perfil concreto.
  * **Atributos e Operações:** Guarda os dados de identificação (`nome`, `email`) e a operação `+ autenticar() : boolean`. Para suportar as regras de penalização acordadas, inclui `naoCompareciasConsecutivas` e duas datas opcionais (`[0..1]`), `bloqueadoEspacosAte` e `bloqueadoEquipamentosAte`, permitindo aplicar suspensões independentes (por exemplo, bloquear apenas equipamentos num atraso justificado ou estender o bloqueio aos espaços caso não seja justificado).
* **`Aluno`:** Especializa `Utilizador`. Além do `numeroAluno`, possui o atributo derivado `/horasReservadasAno` (calculado a partir das suas reservas aprovadas no ano corrente) e uma restrição explícita (`{Limite máximo de 8 horas anuais; reservas exigem sempre aprovação do gestor}`).
* **`Docente` e `Funcionario`:** Especializam `Utilizador`, acrescentando os respetivos números institucionais (`numeroDocente` e `numeroFuncionario`). Ambos mantêm uma associação de pertença (`*` para `1`) com `Departamento`, o que permite ao sistema validar automaticamente se um espaço reservado pertence ao departamento do requerente para efeitos de aprovação automática.
* **`GestorDepartamento`:** Especializa `Utilizador`, herdando a capacidade de efetuar reservas e requisições em nome próprio. Possui uma associação estrita de `1` para `1` com `Departamento` (cada gestor gere exatamente um departamento e vice-versa) e concentra as operações de decisão e controlo operacional: `aprovarPedido()`, `rejeitarPedido(motivo)`, `registarLevantamento()` e `registarDevolucao(danificado)`.
* **`Administrador`:** Representado como classe independente de `Utilizador`, uma vez que não efetua reservas nem requisições, atuando apenas na configuração estrutural da plataforma através da associação `cria / gere` (`1` para `*`) com `Departamento`.

---

## 2. Estrutura Organizacional e Recursos

Este grupo modela o património físico da instituição e a forma como a sua disponibilidade é controlada ao longo do tempo.

* **`Departamento`:** Representa a unidade orgânica detentora dos recursos (`nome` e `codigo`). Mantém relações de **composição (`*--`)** com `Espaco` (`1` para `*`) e `TipoEquipamento` (`1` para `*`), indicando que os espaços e equipamentos estão estruturalmente dependentes da existência de um departamento responsável.
* **`Espaco`:** Modela as salas, auditórios ou laboratórios (`nome`, `edificio`, `tipo`, `lotacaoMaxima`).
  * **Regras de Negócio:** O atributo booleano `permiteAlunos` define se o espaço é elegível para reservas de estudantes. O atributo `ativo` suportado pela operação `removerLogicamente()` garante que a eliminação de um espaço apenas o oculta de novas pesquisas, preservando todo o histórico de reservas passadas. Inclui ainda `calcularTaxaOcupacao(dia)` para apurar a ocupação diária entre as 08h00 e as 20h00.
* **`TipoEquipamento` e `UnidadeEquipamento`:** Para resolver a ambiguidade entre a quantidade catalogada e o controlo de unidades avariadas, separou-se o catálogo (`TipoEquipamento`) dos exemplares físicos (`UnidadeEquipamento`) através de uma **composição (`1` para `1..*`)** — um tipo de equipamento é composto por uma ou mais unidades individuais (`codigoInventario` e `estado`) que não existem sem o respetivo tipo.
  * **Propriedade Derivada:** Em `TipoEquipamento`, o atributo `/quantidadeOperacional` é derivado automaticamente (conforme indicado na nota restritiva), contabilizando apenas as instâncias de `UnidadeEquipamento` cujo estado seja `OPERACIONAL`, excluindo material danificado ou em manutenção do stock disponível.
* **`Indisponibilidade`:** Regista períodos de bloqueio extraordinário (`dataInicio`, `dataFim`, `motivo`) por obras ou reparação. Pode estar associada opcionalmente (`0..1`) a um `Espaco` ou a uma `UnidadeEquipamento`, permitindo suspender temporariamente um recurso específico e notificar as reservas afetadas.

---

## 3. Reservas, Requisições e Notificações
 
Estas classes materializam as interações dinâmicas entre os utilizadores e os recursos do sistema.
 
- **`ReservaEspaco`:** Centraliza o pedido e o ciclo de vida da ocupação de uma sala (`dataInicio`, `dataFim`, `numParticipantes`, `finalidade`, `tipo`, `estado`).
  * **Atributos e Operações:** O atributo `tipo` (`TipoReserva`: `NORMAL`, `LETIVA` ou `EXAME`) distingue as reservas com prioridade: atividades letivas cancelam reservas não letivas sobrepostas e, em fim de semestre, as reservas de exame prevalecem sobre as restantes e sobre as ocorrências recorrentes. A operação `confirmarCheckIn()` permite confirmar a utilização a partir de 45 minutos antes do início, passando o estado a `CONFIRMADA`. A operação `cancelar()` valida a antecedência mínima de 24 horas.
  * **Associações:** Liga cada reserva a exatamente `1` `Utilizador` (`efetua`) e a `1` `Espaco` (`alvo de`).
- **`Recorrencia`:** Modela o agendamento periódico semanal (`periodicidade` e `dataLimite`). Mantém uma associação opcional (`0..1` para `1..*`) com `ReservaEspaco`: uma reserva pode ser pontual (`0`) ou pertencer a uma série recorrente que agrupa várias ocorrências (`1..*`), cada uma com a sua própria reserva individual.
- **`RequisicaoEquipamento`:** Regista o empréstimo de material (`quantidade`, `dataLevantamento`, `dataDevolucao` e `estado`). Relaciona `1` `Utilizador` com `1` `TipoEquipamento` (o tipo pedido) e, no levantamento, com as `UnidadeEquipamento` efetivamente entregues, de modo a registar na devolução o estado e os danos de cada unidade.
  * **Ligação Opcional a Reserva:** A associação `0..1` com `ReservaEspaco` permite que docentes, funcionários e gestores requisitem equipamento de forma isolada, enquanto a restrição associada (`{Se o requerente for Aluno, a ligação a ReservaEspaco é obrigatória (1)}`) impõe que os alunos associem sempre o material a uma reserva de sala.
- **`Notificacao`:** Regista os alertas gerados pelo sistema (`mensagem`, `dataHora`, `lida`), que são também enviados por email. Está ligada a `Utilizador` por **composição (`1` para `*`)**, uma vez que cada notificação pertence exclusivamente ao seu destinatário e não faz sentido existir sem ele.

---

## 4. Enumerações (`<<enumeration>>`)

Para garantir a integridade dos estados e evitar valores arbitrários nos atributos críticos, foram definidas cinco enumerações:

* **`EstadoReserva`:** Estados de `ReservaEspaco`: `PENDENTE`, `APROVADA`, `REJEITADA`, `CANCELADA`, `CONFIRMADA` e `NAO_COMPARENCIA`.
* **`EstadoRequisicao`:** Estados de `RequisicaoEquipamento`: `PENDENTE`, `APROVADA`, `REJEITADA`, `CANCELADA`, `LEVANTADO` e `DEVOLVIDO`.
* **`TipoReserva`:** Prioridade da reserva: `NORMAL`, `LETIVA` e `EXAME`.
* **`EstadoEquipamento`:** Condição física de cada `UnidadeEquipamento` (`OPERACIONAL`, `DANIFICADO`, `EM_MANUTENCAO`), determinando diretamente a sua disponibilidade no stock.
* **`Periodicidade`:** Intervalos de agendamento suportados em `Recorrencia`: apenas `SEMANAL`.