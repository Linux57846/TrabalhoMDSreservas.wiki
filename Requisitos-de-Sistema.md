<h2>⚙️ Requisitos de Sistema</h2>
<p>
  Este documento detalha os <strong>Requisitos de Sistema</strong> do <em>backend</em> <strong>reservas@UÉvora</strong>, especificando as regras de negócio, validações e restrições técnicas necessárias para concretizar os Requisitos de Utilizador (<code>RU</code>) e as decisões de projeto (<code>AMB</code>).
</p>

<h3>1. Requisitos Funcionais (RF)</h3>

<h4>1.1. Autenticação, Perfis e Administração</h4>
<table>
  <thead>
    <tr>
      <th align="left">ID</th>
      <th align="left">Descrição do Requisito</th>
      <th align="center">Ref. RU</th>
      <th align="center">Ref. AMB</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>RF01</strong></td>
      <td>O sistema deve autenticar os utilizadores da comunidade académica e associar a cada sessão o respetivo perfil de permissões (Aluno, Docente, Funcionário, Gestor ou Administrador), suportando a acumulação do perfil de Gestor com outros perfis institucionais.</td>
      <td align="center"><code>RU01</code></td>
      <td align="center"><code>AMB-11</code>, <code>AMB-12</code></td>
    </tr>
    <tr>
      <td><strong>RF02</strong></td>
      <td>O sistema deve permitir ao Administrador criar, editar e consultar os departamentos e serviços da Universidade de Évora.</td>
      <td align="center"><code>RU20</code></td>
      <td align="center"><code>AMB-11</code></td>
    </tr>
    <tr>
      <td><strong>RF03</strong></td>
      <td>O sistema deve permitir ao Administrador registar utilizadores com perfil de Gestor e associá-los a um ou mais departamentos ou serviços responsáveis.</td>
      <td align="center"><code>RU21</code></td>
      <td align="center"><code>AMB-11</code></td>
    </tr>
  </tbody>
</table>

<h4>1.2. Gestão de Espaços e Equipamentos</h4>
<table>
  <thead>
    <tr>
      <th align="left">ID</th>
      <th align="left">Descrição do Requisito</th>
      <th align="center">Ref. RU</th>
      <th align="center">Ref. AMB</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>RF04</strong></td>
      <td>O sistema deve permitir ao Gestor criar e editar espaços pertencentes ao seu departamento/serviço, registando obrigatoriamente: designação, edifício, tipo de espaço (sala de aula, laboratório, auditório, sala de reuniões, etc.), lotação máxima, lista de equipamento fixo, horário de funcionamento e indicador de acessibilidade para alunos.</td>
      <td align="center"><code>RU14</code></td>
      <td align="center"><code>AMB-07</code></td>
    </tr>
    <tr>
      <td><strong>RF05</strong></td>
      <td>O sistema deve permitir ao Gestor remover ou desativar espaços sob a sua responsabilidade, preservando os registos históricos para efeitos de auditoria e cálculo estatístico, e tratando eventuais reservas futuras existentes.</td>
      <td align="center"><code>RU14</code></td>
      <td align="center"><code>AMB-01</code></td>
    </tr>
    <tr>
      <td><strong>RF06</strong></td>
      <td>O sistema deve permitir ao Gestor registar e atualizar tipos de equipamento requisitável associados ao seu departamento/serviço, controlando a quantidade total existente e a quantidade operacional disponível para requisição.</td>
      <td align="center"><code>RU15</code></td>
      <td align="center"><code>AMB-02</code>, <code>AMB-03</code></td>
    </tr>
  </tbody>
</table>

<h4>1.3. Pesquisa e Submissão de Reservas</h4>
<table>
  <thead>
    <tr>
      <th align="left">ID</th>
      <th align="left">Descrição do Requisito</th>
      <th align="center">Ref. RU</th>
      <th align="center">Ref. AMB</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>RF07</strong></td>
      <td>O sistema deve disponibilizar uma pesquisa de espaços livres para uma data e intervalo horário, permitindo combinar filtros por edifício, tipo de espaço, lotação mínima e equipamento fixo existente, excluindo espaços com reservas aprovadas ou períodos de indisponibilidade sobrepostos.</td>
      <td align="center"><code>RU02</code></td>
      <td align="center">—</td>
    </tr>
    <tr>
      <td><strong>RF08</strong></td>
      <td>O sistema deve disponibilizar uma pesquisa de equipamentos requisitáveis disponíveis para uma data e intervalo horário, indicando a quantidade livre face às requisições aprovadas e equipamentos indisponíveis nesse período.</td>
      <td align="center"><code>RU03</code></td>
      <td align="center"><code>AMB-04</code></td>
    </tr>
    <tr>
      <td><strong>RF09</strong></td>
      <td>O sistema deve validar, na submissão de qualquer pedido de reserva, se a data/hora de início é futura, se a hora de fim é posterior à hora de início e se o período solicitado se enquadra no horário de funcionamento do espaço.</td>
      <td align="center"><code>RU04</code></td>
      <td align="center">—</td>
    </tr>
    <tr>
      <td><strong>RF10</strong></td>
      <td>O sistema deve rejeitar imediatamente a submissão de um pedido de reserva de espaço caso o número previsto de participantes exceda a lotação máxima definida para esse espaço.</td>
      <td align="center"><code>RU04</code></td>
      <td align="center"><code>AMB-06</code></td>
    </tr>
    <tr>
      <td><strong>RF11</strong></td>
      <td>O sistema deve impedir a submissão de novos pedidos de reserva ou requisição caso o utilizador possua um bloqueio ativo por não comparências ou equipamento por devolver fora do prazo.</td>
      <td align="center"><code>RU04</code>, <code>RU06</code></td>
      <td align="center"><code>AMB-15</code>, <code>AMB-16</code></td>
    </tr>
    <tr>
      <td><strong>RF12</strong></td>
      <td>O sistema deve permitir a submissão de pedidos de reserva recorrentes, gerando as ocorrências individuais de acordo com a periodicidade suportada até à data limite indicada, respeitando o limite máximo de recorrência definido.</td>
      <td align="center"><code>RU05</code></td>
      <td align="center"><code>AMB-05</code></td>
    </tr>
    <tr>
      <td><strong>RF13</strong></td>
      <td>O sistema deve verificar a disponibilidade de todas as datas geradas numa reserva recorrente e aplicar a política definida para tratamento de conflitos parciais (identificando as datas indisponíveis).</td>
      <td align="center"><code>RU05</code></td>
      <td align="center"><code>AMB-05</code></td>
    </tr>
    <tr>
      <td><strong>RF14</strong></td>
      <td>O sistema deve permitir requisitar um ou mais tipos de equipamento (indicando a quantidade pretendida), quer de forma isolada num intervalo horário, quer associados a um pedido de reserva de espaço.</td>
      <td align="center"><code>RU06</code></td>
      <td align="center"><code>AMB-08</code></td>
    </tr>
    <tr>
      <td><strong>RF15</strong></td>
      <td>O sistema deve restringir os pedidos efetuados por utilizadores com perfil exclusivo de Aluno apenas aos espaços configurados como acessíveis a estudantes.</td>
      <td align="center"><code>RU11</code></td>
      <td align="center"><code>AMB-07</code></td>
    </tr>
    <tr>
      <td><strong>RF16</strong></td>
      <td>O sistema deve contabilizar o total de horas reservadas por cada Aluno na semana em causa e bloquear novos pedidos caso a duração solicitada ultrapasse o limite máximo semanal estabelecido.</td>
      <td align="center"><code>RU11</code></td>
      <td align="center"><code>AMB-07</code></td>
    </tr>
  </tbody>
</table>

<h4>1.4. Aprovação, Prioridades e Gestão de Conflitos</h4>
<table>
  <thead>
    <tr>
      <th align="left">ID</th>
      <th align="left">Descrição do Requisito</th>
      <th align="center">Ref. RU</th>
      <th align="center">Ref. AMB</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>RF17</strong></td>
      <td>O sistema deve aprovar automaticamente reservas de salas de reuniões submetidas por Docentes, Funcionários ou Gestores sempre que não existam reservas aprovadas ou períodos de indisponibilidade sobrepostos, aplicando a regra definida quanto a eventuais equipamentos associados.</td>
      <td align="center"><code>RU12</code></td>
      <td align="center"><code>AMB-08</code>, <code>AMB-12</code></td>
    </tr>
    <tr>
      <td><strong>RF18</strong></td>
      <td>O sistema deve encaminhar os restantes pedidos de reserva ou requisição para o estado <em>Pendente</em>, atribuindo a decisão ao Gestor do departamento responsável e impedindo que sejam aprovadas duas reservas sobrepostas para o mesmo espaço (ou acima do stock disponível de equipamento).</td>
      <td align="center"><code>RU16</code></td>
      <td align="center"><code>AMB-09</code></td>
    </tr>
    <tr>
      <td><strong>RF19</strong></td>
      <td>O sistema deve permitir ao Gestor aprovar ou rejeitar pedidos pendentes da sua responsabilidade (exigindo a introdução de um motivo em caso de rejeição) e aplicar a regra de prioridade das atividades letivas sobre reservas não letivas previamente existentes.</td>
      <td align="center"><code>RU13</code>, <code>RU16</code></td>
      <td align="center"><code>AMB-09</code>, <code>AMB-10</code></td>
    </tr>
  </tbody>
</table>

<h4>1.5. Ciclo de Vida, Penalizações, Manutenção e Consulta</h4>
<table>
  <thead>
    <tr>
      <th align="left">ID</th>
      <th align="left">Descrição do Requisito</th>
      <th align="center">Ref. RU</th>
      <th align="center">Ref. AMB</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>RF20</strong></td>
      <td>O sistema deve permitir ao utilizador cancelar as suas reservas aprovadas ou pendentes desde que o pedido de cancelamento ocorra antes do prazo mínimo de antecedência configurado relativamente à hora de início.</td>
      <td align="center"><code>RU07</code></td>
      <td align="center"><code>AMB-13</code></td>
    </tr>
    <tr>
      <td><strong>RF21</strong></td>
      <td>O sistema deve permitir ao utilizador registar a confirmação de utilização do espaço (<em>check-in</em>) dentro da janela temporal permitida no início da reserva, alterando o estado da reserva para <em>Confirmada / Em Curso</em>.</td>
      <td align="center"><code>RU08</code></td>
      <td align="center"><code>AMB-14</code></td>
    </tr>
    <tr>
      <td><strong>RF22</strong></td>
      <td>O sistema deve verificar periodicamente as reservas aprovadas cuja janela de confirmação expirou sem <em>check-in</em>, libertando automaticamente o espaço e registando uma ocorrência de <em>Não Comparência</em> associada ao utilizador.</td>
      <td align="center"><code>RU08</code></td>
      <td align="center"><code>AMB-14</code></td>
    </tr>
    <tr>
      <td><strong>RF23</strong></td>
      <td>O sistema deve contabilizar as não comparências de cada utilizador e ativar automaticamente um impedimento temporário de novas reservas sempre que seja atingido o limite de faltas configurado.</td>
      <td align="center"><code>RU08</code></td>
      <td align="center"><code>AMB-15</code></td>
    </tr>
    <tr>
      <td><strong>RF24</strong></td>
      <td>O sistema deve permitir ao Gestor registar o levantamento do equipamento requisitado, validando que a requisição se encontra aprovada e atualizando o respetivo estado para <em>Levantado</em>.</td>
      <td align="center"><code>RU17</code></td>
      <td align="center"><code>AMB-16</code></td>
    </tr>
    <tr>
      <td><strong>RF25</strong></td>
      <td>O sistema deve permitir ao Gestor registar a devolução do equipamento, incluindo o estado de conservação e eventuais danos; caso sejam reportados danos, a unidade afetada deve ser deduzida da quantidade operacional disponível até reparação.</td>
      <td align="center"><code>RU17</code></td>
      <td align="center"><code>AMB-02</code>, <code>AMB-16</code></td>
    </tr>
    <tr>
      <td><strong>RF26</strong></td>
      <td>O sistema deve identificar automaticamente requisições de equipamento cuja hora de fim tenha sido ultrapassada sem registo de devolução, bloqueando novas requisições ao utilizador até que a entrega seja regularizada.</td>
      <td align="center"><code>RU17</code></td>
      <td align="center"><code>AMB-16</code></td>
    </tr>
    <tr>
      <td><strong>RF27</strong></td>
      <td>O sistema deve permitir ao Gestor registar períodos de indisponibilidade (manutenção, obras ou avaria) para um espaço ou equipamento, executando automaticamente o tratamento definido para as reservas aprovadas ou pendentes que colidam com esse intervalo.</td>
      <td align="center"><code>RU18</code></td>
      <td align="center"><code>AMB-17</code></td>
    </tr>
    <tr>
      <td><strong>RF28</strong></td>
      <td>O sistema deve gerar e registar notificações dirigidas aos utilizadores sempre que ocorra aprovação, rejeição (com motivo), cancelamento por manutenção, preempção por atividade letiva ou ativação de bloqueio.</td>
      <td align="center"><code>RU10</code>, <code>RU18</code></td>
      <td align="center"><code>AMB-10</code>, <code>AMB-17</code>, <code>AMB-18</code></td>
    </tr>
    <tr>
      <td><strong>RF29</strong></td>
      <td>O sistema deve permitir a cada utilizador consultar a lista das suas reservas e requisições, filtrável por estado (Pendente, Aprovada, Confirmada, Concluída, Cancelada, Rejeitada, Não Comparência) e intervalo de datas.</td>
      <td align="center"><code>RU09</code></td>
      <td align="center">—</td>
    </tr>
    <tr>
      <td><strong>RF30</strong></td>
      <td>O sistema deve permitir ao Gestor listar todas as reservas e requisições associadas aos espaços e equipamentos do seu departamento/serviço, bem como consultar o respetivo histórico completo.</td>
      <td align="center"><code>RU19</code></td>
      <td align="center">—</td>
    </tr>
    <tr>
      <td><strong>RF31</strong></td>
      <td>O sistema deve calcular e disponibilizar ao Gestor a taxa de ocupação percentual de cada espaço num determinado intervalo temporal, com base na fórmula definida para horas utilizadas face às horas disponíveis.</td>
      <td align="center"><code>RU19</code></td>
      <td align="center"><code>AMB-19</code></td>
    </tr>
  </tbody>
</table>

---

<h3>2. Requisitos Não Funcionais (RNF)</h3>
<table>
  <thead>
    <tr>
      <th align="left">ID</th>
      <th align="left">Categoria</th>
      <th align="left">Descrição do Requisito</th>
      <th align="center">Ref. AMB</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>RNF01</strong></td>
      <td>Concorrência e Integridade</td>
      <td>O sistema deve garantir o isolamento transacional (controlo de concorrência) nas operações de criação e aprovação de reservas, assegurando que dois pedidos simultâneos para o mesmo espaço ou último equipamento disponível nunca geram sobreposição aprovada.</td>
      <td align="center"><code>AMB-09</code></td>
    </tr>
    <tr>
      <td><strong>RNF02</strong></td>
      <td>Segurança e Controlo de Acessos</td>
      <td>Todos os <em>endpoints</em> do <em>backend</em> devem exigir autenticação válida e aplicar controlo de acessos baseado em perfis (RBAC), garantindo que um Gestor apenas administra recursos do(s) departamento(s) a que está associado.</td>
      <td align="center"><code>AMB-11</code>, <code>AMB-12</code></td>
    </tr>
    <tr>
      <td><strong>RNF03</strong></td>
      <td>Arquitetura e Interoperabilidade</td>
      <td>O <em>backend</em> deve expor uma API RESTful documentada, utilizando formato JSON para troca de dados e códigos de estado HTTP normalizados, permitindo a futura integração com clientes web ou móveis e serviços externos de correio eletrónico.</td>
      <td align="center"><code>AMB-18</code></td>
    </tr>
    <tr>
      <td><strong>RNF04</strong></td>
      <td>Desempenho</td>
      <td>As consultas de disponibilidade de espaços e equipamentos com múltiplos filtros aplicados devem devolver resposta em tempo inferior a 500 ms em condições normais de utilização.</td>
      <td align="center">—</td>
    </tr>
    <tr>
      <td><strong>RNF05</strong></td>
      <td>Configurabilidade</td>
      <td>As regras temporais e quantitativas do sistema (limite de horas semanais de alunos, antecedência mínima de cancelamento, tolerância de <em>check-in</em>, número máximo de faltas e duração de bloqueios) devem ser armazenadas como parâmetros configuráveis, sem necessidade de alteração de código-fonte.</td>
      <td align="center"><code>AMB-05</code>, <code>AMB-07</code>, <code>AMB-13</code>, <code>AMB-14</code>, <code>AMB-15</code></td>
    </tr>
    <tr>
      <td><strong>RNF06</strong></td>
      <td>Auditoria e Rastreabilidade</td>
      <td>O sistema deve registar a data, hora e identificador do autor em todas as ações críticas (submissão, aprovação, rejeição, cancelamento, <em>check-in</em>, levantamento, devolução com danos e marcação de manutenção).</td>
      <td align="center"><code>AMB-01</code>, <code>AMB-16</code></td>
    </tr>
    <tr>
      <td><strong>RNF07</strong></td>
      <td>Fiabilidade e Tarefas Agendadas</td>
      <td>O sistema deve executar processos automáticos em segundo plano (<em>scheduled jobs</em>) com tolerância a falhas para libertação de reservas sem <em>check-in</em> e deteção de devoluções de equipamento em atraso.</td>
      <td align="center"><code>AMB-14</code>, <code>AMB-16</code></td>
    </tr>
  </tbody>
</table>

