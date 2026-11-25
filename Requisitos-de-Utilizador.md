<h2>👤 Requisitos de Utilizador</h2>
<p>
  Este documento especifica os <strong>Requisitos de Utilizador (RU)</strong> do sistema <strong>reservas@UÉvora</strong>, descrevendo as funcionalidades e restrições esperadas por cada perfil de ator da comunidade académica. Sempre que um requisito depende de uma interpretação ou definição de regra em aberto no enunciado, é indicada a respetiva referência na tabela de análise de ambiguidades (<code>AMB-XX</code>).
</p>

<h3>1. Utilizador Autenticado (Geral: Alunos, Docentes, Funcionários e Gestores)</h3>
<table>
  <thead>
    <tr>
      <th align="left">ID</th>
      <th align="left">Descrição do Requisito</th>
      <th align="center">Ambiguidades</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>RU01</strong></td>
      <td>O utilizador deve poder autenticar-se no sistema para aceder às funcionalidades correspondentes ao seu perfil institucional.</td>
      <td align="center"><code>AMB-11</code>, <code>AMB-12</code></td>
    </tr>
    <tr>
      <td><strong>RU02</strong></td>
      <td>O utilizador deve poder pesquisar espaços disponíveis para um determinado dia e intervalo horário, aplicando filtros por edifício, tipo de espaço, lotação mínima e equipamento fixo existente.</td>
      <td align="center">—</td>
    </tr>
    <tr>
      <td><strong>RU03</strong></td>
      <td>O utilizador deve poder pesquisar a disponibilidade de equipamentos requisitáveis para um determinado dia e intervalo horário.</td>
      <td align="center"><code>AMB-04</code></td>
    </tr>
    <tr>
      <td><strong>RU04</strong></td>
      <td>O utilizador deve poder submeter pedidos de reserva pontuais para um espaço, indicando a data, hora de início, hora de fim, finalidade e número previsto de participantes.</td>
      <td align="center"><code>AMB-06</code>, <code>AMB-09</code></td>
    </tr>
    <tr>
      <td><strong>RU05</strong></td>
      <td>O utilizador deve poder submeter pedidos de reserva recorrentes (por exemplo, semanalmente no mesmo dia e horário) até uma data limite definida.</td>
      <td align="center"><code>AMB-05</code></td>
    </tr>
    <tr>
      <td><strong>RU06</strong></td>
      <td>O utilizador deve poder requisitar equipamentos de forma isolada ou associados ao pedido de reserva de um espaço.</td>
      <td align="center"><code>AMB-08</code></td>
    </tr>
    <tr>
      <td><strong>RU07</strong></td>
      <td>O utilizador deve poder cancelar as suas próprias reservas ou requisições, desde que o faça dentro do prazo mínimo de antecedência definido antes do início.</td>
      <td align="center"><code>AMB-13</code></td>
    </tr>
    <tr>
      <td><strong>RU08</strong></td>
      <td>O utilizador deve poder confirmar a utilização do espaço (<em>check-in</em>) no início de cada reserva, evitando que a mesma seja libertada automaticamente e registada como não comparência.</td>
      <td align="center"><code>AMB-14</code>, <code>AMB-15</code></td>
    </tr>
    <tr>
      <td><strong>RU09</strong></td>
      <td>O utilizador deve poder consultar, a qualquer momento, a lista das suas reservas e requisições, o respetivo estado atual e o histórico.</td>
      <td align="center">—</td>
    </tr>
    <tr>
      <td><strong>RU10</strong></td>
      <td>O utilizador deve receber notificações sempre que ocorra uma alteração relevante nas suas reservas (aprovação, rejeição com motivo, cancelamento por manutenção ou sobreposição por atividade letiva).</td>
      <td align="center"><code>AMB-10</code>, <code>AMB-17</code>, <code>AMB-18</code></td>
    </tr>
  </tbody>
</table>

<h3>2. Aluno</h3>
<table>
  <thead>
    <tr>
      <th align="left">ID</th>
      <th align="left">Descrição do Requisito</th>
      <th align="center">Ambiguidades</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>RU11</strong></td>
      <td>O aluno deve poder efetuar pedidos de reserva apenas para os espaços marcados como acessíveis a estudantes e respeitando o limite máximo de horas semanais permitido.</td>
      <td align="center"><code>AMB-07</code></td>
    </tr>
  </tbody>
</table>

<h3>3. Docente e Funcionário</h3>
<table>
  <thead>
    <tr>
      <th align="left">ID</th>
      <th align="left">Descrição do Requisito</th>
      <th align="center">Ambiguidades</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>RU12</strong></td>
      <td>O docente ou funcionário deve obter aprovação automática ao reservar salas de reuniões, desde que o espaço se encontre disponível no período pretendido.</td>
      <td align="center"><code>AMB-08</code>, <code>AMB-12</code></td>
    </tr>
    <tr>
      <td><strong>RU13</strong></td>
      <td>O docente deve poder submeter pedidos de reserva classificados como atividade letiva, beneficiando de prioridade sobre reservas de outra natureza.</td>
      <td align="center"><code>AMB-10</code></td>
    </tr>
  </tbody>
</table>

<h3>4. Gestor (Departamento ou Serviço)</h3>
<table>
  <thead>
    <tr>
      <th align="left">ID</th>
      <th align="left">Descrição do Requisito</th>
      <th align="center">Ambiguidades</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>RU14</strong></td>
      <td>O gestor deve poder criar, editar e remover (ou desativar) os espaços pertencentes ao seu departamento ou serviço, especificando edifício, tipo de espaço, lotação máxima, equipamento fixo, horário de funcionamento e permissões de acesso.</td>
      <td align="center"><code>AMB-01</code>, <code>AMB-07</code></td>
    </tr>
    <tr>
      <td><strong>RU15</strong></td>
      <td>O gestor deve poder criar, editar e gerir o inventário de equipamentos requisitáveis do seu departamento ou serviço, definindo o tipo e a quantidade disponível.</td>
      <td align="center"><code>AMB-02</code>, <code>AMB-03</code></td>
    </tr>
    <tr>
      <td><strong>RU16</strong></td>
      <td>O gestor deve poder aprovar ou rejeitar pedidos de reserva pendentes para os espaços e equipamentos sob a sua responsabilidade, indicando obrigatoriamente uma justificação em caso de rejeição.</td>
      <td align="center"><code>AMB-08</code>, <code>AMB-09</code>, <code>AMB-10</code></td>
    </tr>
    <tr>
      <td><strong>RU17</strong></td>
      <td>O gestor deve poder registar o levantamento e a devolução de equipamentos requisitados, assinalando no ato da devolução o estado do material e eventuais danos ocorridos.</td>
      <td align="center"><code>AMB-02</code>, <code>AMB-16</code></td>
    </tr>
    <tr>
      <td><strong>RU18</strong></td>
      <td>O gestor deve poder marcar espaços ou equipamentos como indisponíveis durante um intervalo temporal (por exemplo, para manutenção ou obras), desencadeando o tratamento das reservas existentes e a notificação dos utilizadores afetados.</td>
      <td align="center"><code>AMB-17</code>, <code>AMB-18</code></td>
    </tr>
    <tr>
      <td><strong>RU19</strong></td>
      <td>O gestor deve poder listar todas as reservas associadas aos espaços pelos quais é responsável, bem como consultar o histórico de utilização e a taxa de ocupação de cada espaço.</td>
      <td align="center"><code>AMB-19</code></td>
    </tr>
  </tbody>
</table>

<h3>5. Administrador do Sistema</h3>
<table>
  <thead>
    <tr>
      <th align="left">ID</th>
      <th align="left">Descrição do Requisito</th>
      <th align="center">Ambiguidades</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>RU20</strong></td>
      <td>O administrador deve poder criar e gerir os departamentos e serviços da Universidade de Évora no sistema.</td>
      <td align="center"><code>AMB-11</code></td>
    </tr>
    <tr>
      <td><strong>RU21</strong></td>
      <td>O administrador deve poder registar contas de gestores e associá-los aos respetivos departamentos ou serviços pelos quais ficam responsáveis.</td>
      <td align="center"><code>AMB-11</code></td>
    </tr>
  </tbody>
</table>
```[cite: 1, 2]

---

### Dica rápida antes de colares na Wiki:
* Se na discussão em grupo decidirem incluir um requisito para o **Administrador configurar parâmetros globais** (como o limite de horas dos alunos em `AMB-07`, o tempo de tolerância de *check-in* em `AMB-14` ou os dias de bloqueio por faltas em `AMB-15`), basta adicionares um **`RU22`** na secção 5.
* Assim que fecharem a coluna **Decisão Adotada** das ambiguidades, estes `RU01`–`RU21` servem de base direta para desdobrarmos a página seguinte (**2. Requisitos de Sistema** — Funcionais e Não Funcionais). Queres avançar já para aí ou preferes rever algum `RU` primeiro?