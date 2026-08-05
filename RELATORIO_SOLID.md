# Relatório de Análise — Identificação de Violações de SOLID

**Disciplina:** Projeto de Software
**Atividade:** Identificando Violações de SOLID
**Grupo:** Grupo 6
**Projeto analisado:** *Sistema Vendas* — aplicação desktop Java (Swing + JDBC/MySQL)
**Repositório local:** `Legado_JAVA/Sistema Vendas (Resolvido)`

---

## 1. Caracterização do projeto

O sistema é um controle de vendas de balcão, escrito em Java com interface Swing (formulários gerados pelo NetBeans Matisse) e persistência direta em MySQL via JDBC. São 28 classes e ~8.700 linhas, organizadas em quatro pacotes:

| Pacote | Classes | Responsabilidade pretendida |
|---|---|---|
| `model` | `Cliente`, `Funcionario`, `Fornecedor`, `Produto`, `Venda`, `ItemVenda`, `Utilitarios`, `WebServiceCep` | Entidades de domínio |
| `dao` | `DaoCliente`, `DaoFuncionario`, `DaoFornecedor`, `DaoProduto`, `DaoVenda`, `DaoItemVenda` | Acesso a dados |
| `jdbc` | `ConnectionFactory`, `TestaConexao` | Conexão com o banco |
| `view` | 12 formulários `Frm*` | Interface gráfica |

A separação em camadas existe apenas no nome dos pacotes: na prática as camadas se atravessam em ambos os sentidos — a `view` monta SQL indiretamente e executa regra de negócio, e o `dao` abre janelas Swing. Esse acoplamento circular é a raiz da maior parte dos problemas listados a seguir.

**Distribuição das 8.729 linhas** (as cinco maiores classes concentram 41% do código):

```
FrmFuncionario.java   991  ████████████████████
FrmCliente.java       896  ██████████████████
FrmFornecedor.java    858  █████████████████
FrmProduto.java       661  █████████████
FrmVenda.java         654  █████████████
WebServiceCep.java    426  ████████
FrmMenu.java          395  ████████
FrmEstoque.java       389  ████████
DaoCliente.java       368  ███████
...
```

---

## 2. Resumo dos problemas encontrados

| # | Classe / Método | Princípio violado / Code Smell | Gravidade |
|---|---|---|---|
| 1 | `DaoFuncionario.efetuaLogin()` | SRP + DIP + OCP | Alta |
| 2 | `Funcionario extends Cliente` / `Fornecedor extends Cliente` | LSP + ISP | Alta |
| 3 | `FrmPagamento.btnfinalizarActionPerformed()` | SRP + Método longo | Alta |
| 4 | Todos os `Dao*` — `JOptionPane` na camada de dados | SRP + DIP | Alta |
| 5 | `ConnectionFactory` — credenciais fixas, sem abstração | DIP + OCP | Alta |
| 6 | `FrmCliente`, `FrmFornecedor`, `FrmFuncionario` | DRY — classes quase idênticas | Alta |
| 7 | `DaoProduto.baixaEstoque()` vs `adicionarEstoque()` | DRY — código literalmente duplicado | Média |
| 8 | Mapeamento `ResultSet → objeto` repetido em todos os DAOs | DRY | Média |
| 9 | Ausência total de interfaces (`Dao*` concretos) | DIP | Alta |
| 10 | `Funcionario.getSenhaCriptografada()` | YAGNI + código enganoso | Média |
| 11 | `Utilitarios` | SRP + classe utilitária incoerente | Média |
| 12 | `DaoVenda.retornaUltimaVenda()` (`max(id)`) | Correção + acoplamento temporal | Alta |
| 13 | `FrmVenda` / `FrmPagamento` — campos `public` | Encapsulamento + acoplamento direto | Média |
| 14 | `TestaConexao`, `Utilitarios.adicionaImagem()` (comentado) | Código morto / YAGNI | Baixa |
| 15 | Backdoor `admin/admin` em `efetuaLogin()` | Regra de negócio hardcoded | Alta |

---

## 3. Violações detalhadas

### Problema 1 — `DaoFuncionario.efetuaLogin()` faz autenticação, autorização e abre telas

**Arquivo:** `Sistema Vendas (Resolvido)/src/dao/DaoFuncionario.java:282-341`

**Trecho do código:**

```java
public void efetuaLogin(String email, String senha) {
    try {
        String sql = "select * from tb_funcionarios where email = ? and senha = ?";
        PreparedStatement stmt = con.prepareStatement(sql);
        stmt.setString(1, email);
        stmt.setString(2, senha);
        ResultSet rs = stmt.executeQuery();

        if (rs.next()) {
            if (rs.getString("nivel_acesso").equals("Admin")) {
                JOptionPane.showMessageDialog(null, "Seja bem vindo ao Sistema");
                FrmMenu tela = new FrmMenu();
                tela.setUsuarioLogado(rs.getString("nome"));
                tela.setVisible(true);
            }
            else if (rs.getString("nivel_acesso").equals("Usuário")) {
                JOptionPane.showMessageDialog(null, "Seja bem vindo ao Sistema");
                FrmMenu tela = new FrmMenu();
                tela.setUsuarioLogado(rs.getString("nome"));
                tela.menu_posicao.setEnabled(false);      // desabilita menus
                tela.menu_controlevendas.setVisible(false);
                tela.setVisible(true);
            }
        }
        else if (email.equals("admin") && senha.equals("admin")) { ... }
        else {
            JOptionPane.showMessageDialog(null, "Dados incorretos!");
            new FrmLogin().setVisible(true);
        }
    } catch (SQLException erro) { ... }
}
```

**Princípios violados:** SRP, DIP, OCP.

**Justificativa:**

Este método é o exemplo mais completo do relatório — viola três princípios simultaneamente.

*SRP:* um único método de 60 linhas acumula cinco responsabilidades distintas: (a) consultar o banco, (b) autenticar o usuário, (c) decidir permissões por nível de acesso, (d) construir e exibir a janela `FrmMenu`, (e) configurar a visibilidade de itens de menu dessa janela. Existem cinco motivos independentes para essa classe mudar: alteração no esquema da tabela, mudança na política de senha, criação de um novo perfil de acesso, redesenho da tela de menu e renomeação de um item de menu. Nenhum desses motivos tem relação com os demais.

*DIP:* uma classe do pacote `dao` (política de baixo nível, detalhe de infraestrutura) importa e instancia classes do pacote `view` (`import view.FrmLogin; import view.FrmMenu;`). A dependência aponta na direção errada — o módulo de persistência depende do módulo de apresentação, e não de uma abstração. Consequência prática: é impossível escrever um teste automatizado de login sem que uma janela Swing seja aberta na tela.

*OCP:* a cadeia `if/else if` compara strings literais de nível de acesso. Criar um perfil "Gerente" ou "Estoquista" exige **editar** este método e recompilar a classe — o comportamento não é extensível sem modificação. Pior: as permissões estão codificadas como manipulação direta de componentes Swing (`tela.menu_posicao.setEnabled(false)`), ou seja, a matriz de permissões do sistema está espalhada dentro de um `else if` do DAO.

**Proposta de refatoração:**

Separar em três colaboradores, invertendo a dependência com uma interface:

```java
// dao — responsabilidade única: buscar dados. Não conhece Swing.
public class DaoFuncionario implements FuncionarioRepository {
    @Override
    public Optional<Funcionario> autenticar(String email, String senha) throws DataAccessException {
        String sql = "select * from tb_funcionarios where email = ? and senha = ?";
        try (PreparedStatement stmt = con.prepareStatement(sql)) {
            stmt.setString(1, email);
            stmt.setString(2, senha);
            try (ResultSet rs = stmt.executeQuery()) {
                return rs.next() ? Optional.of(mapear(rs)) : Optional.empty();
            }
        } catch (SQLException e) {
            throw new DataAccessException("Falha ao autenticar", e);
        }
    }
}

// service — regra de negócio, sem UI e sem JDBC
public class ServicoAutenticacao {
    private final FuncionarioRepository repo;
    public ServicoAutenticacao(FuncionarioRepository repo) { this.repo = repo; }

    public Funcionario login(String email, String senha) {
        return repo.autenticar(email, senha)
                   .orElseThrow(() -> new CredenciaisInvalidasException());
    }
}

// view — única camada que conhece Swing
private void btnentrarActionPerformed(ActionEvent evt) {
    try {
        Funcionario logado = servico.login(txtemail.getText(), txtsenha.getText());
        FrmMenu menu = new FrmMenu();
        menu.aplicarPerfil(logado.getPerfil());   // ver refatoração do OCP abaixo
        menu.setVisible(true);
        this.dispose();
    } catch (CredenciaisInvalidasException e) {
        JOptionPane.showMessageDialog(this, "Dados incorretos!");
    }
}
```

Para o OCP, substituir a cadeia `if/else` por polimorfismo — cada perfil sabe configurar a si mesmo, e adicionar "Gerente" passa a ser **criar uma classe nova**, sem tocar no código existente:

```java
public interface Perfil {
    boolean podeAcessar(Funcionalidade f);
}

public enum PerfilPadrao implements Perfil {
    ADMIN   (EnumSet.allOf(Funcionalidade.class)),
    USUARIO (EnumSet.of(Funcionalidade.VENDAS, Funcionalidade.CADASTROS));

    private final Set<Funcionalidade> permissoes;
    PerfilPadrao(Set<Funcionalidade> p) { this.permissoes = p; }
    public boolean podeAcessar(Funcionalidade f) { return permissoes.contains(f); }
}
```

---

### Problema 2 — `Funcionario` e `Fornecedor` herdam de `Cliente`

**Arquivos:** `src/model/Funcionario.java:12` e `src/model/Fornecedor.java:12`

**Trecho do código:**

```java
public class Funcionario extends Cliente {
    private String senha;
    private String cargo;
    private String nivel_acesso;
    // ...
}

public class Fornecedor extends Cliente {
    private String cnpj;
    // ...
}
```

**Princípios violados:** LSP, ISP; secundariamente SRP.

**Justificativa:**

*LSP:* a herança aqui não modela "é um" — modela "tem os mesmos campos que". Um `Funcionario` **não é** um `Cliente` no domínio do sistema: são pessoas em papéis distintos, persistidas em tabelas distintas (`tb_funcionarios` × `tb_clientes`), com identificadores independentes. A consequência é diretamente demonstrável no código existente:

```java
// DaoVenda.java:40 — o método aceita qualquer Cliente
stmt.setInt(1, obj.getCliente().getId());
```

Como `Funcionario extends Cliente`, o compilador aceita `venda.setCliente(umFuncionario)`. Em tempo de execução, o `id` gravado em `tb_vendas.cliente_id` é o `id` de `tb_funcionarios`, e a chave estrangeira aponta para o cliente errado (ou inexistente). O subtipo não é substituível pelo supertipo sem quebrar a correção do programa — que é exatamente a definição de violação do LSP. O mesmo vale para `Fornecedor`, que também é aceito por `setCliente()`.

Note ainda que `Fornecedor` sobrescreve `toString()` para exibição em `JComboBox`; se algum ponto do código imprimisse um `Cliente` esperando o formato padrão, receberia um formato diferente — outra quebra de contrato do supertipo.

*ISP:* `Fornecedor` herda 26 métodos públicos de `Cliente`, dos quais `getRg()/setRg()` e `getCpf()/setCpf()` não fazem sentido algum para uma pessoa jurídica — ela tem CNPJ. A classe é obrigada a expor uma interface mais larga do que utiliza; clientes de `Fornecedor` veem métodos que jamais deveriam chamar. É o sintoma clássico de "interface gorda" imposta por herança.

*SRP:* como efeito colateral, `Cliente` acumula 14 atributos misturando três conceitos distintos — identidade (`nome`, `rg`, `cpf`), contato (`email`, `telefone`, `celular`) e endereço (`cep`, `endereco`, `numero`, `complemento`, `bairro`, `cidade`, `uf`).

**Proposta de refatoração:**

Trocar herança por **composição**, extraindo os conceitos compartilhados como *Value Objects*:

```java
public class Endereco {   // imutável, reutilizável
    private final String cep, logradouro, complemento, bairro, cidade, uf;
    private final int numero;
    // construtor + getters
}

public class Contato {
    private final String email, telefone, celular;
}

public class Cliente {
    private int id;
    private String nome, rg, cpf;
    private Contato contato;
    private Endereco endereco;
}

public class Funcionario {          // NÃO estende Cliente
    private int id;
    private String nome, rg, cpf, senha, cargo;
    private Perfil perfil;
    private Contato contato;
    private Endereco endereco;
}

public class Fornecedor {           // NÃO estende Cliente
    private int id;
    private String razaoSocial, cnpj;   // sem rg/cpf
    private Contato contato;
    private Endereco endereco;
}
```

Com isso `venda.setCliente(umFuncionario)` deixa de compilar — o erro é detectado em tempo de compilação, e não em produção. Se houver necessidade real de tratar os três de forma uniforme (ex.: para busca de CEP), extrai-se uma interface pequena e coesa, respeitando o ISP:

```java
public interface Enderecavel {
    Endereco getEndereco();
    void setEndereco(Endereco endereco);
}
```

---

### Problema 3 — `FrmPagamento.btnfinalizarActionPerformed()`: toda a regra de negócio da venda dentro de um listener

**Arquivo:** `src/view/FrmPagamento.java:212-284`

**Trecho do código:**

```java
private void btnfinalizarActionPerformed(java.awt.event.ActionEvent evt) {
    double pcartao, pcheque, pdinheiro, totalpago, totalvenda, troco;

    pcartao   = Double.parseDouble(txtcartao.getText());
    pcheque   = Double.parseDouble(txtcheque.getText());
    pdinheiro = Double.parseDouble(txtdinheiro.getText());
    totalvenda = Double.parseDouble(txttotal.getText());

    totalpago = pcartao + pcheque + pdinheiro;   // regra de negócio
    troco     = totalpago - totalvenda;          // regra de negócio
    txttroco.setText(String.valueOf(troco));

    Venda objv = new Venda();
    objv.setCliente(cliente);
    Date agora = new Date();
    SimpleDateFormat dataEUA = new SimpleDateFormat("yyyy-MM-dd");
    objv.setData_venda(dataEUA.format(agora));   // formatação de data p/ o MySQL
    objv.setTotal_venda(totalvenda);
    objv.setObs(txtobs.getText());

    DaoVenda dao_v = new DaoVenda();
    dao_v.cadastrarVenda(objv);
    objv.setId(dao_v.retornaUltimaVenda());      // recupera o id por max(id)

    for (int i = 0; i < carrinho.getRowCount(); i++) {
        int qtd_estoque, qtd_comprada, qtd_atualizada;
        Produto objp = new Produto();
        DaoProduto dao_produto = new DaoProduto();
        ItemVenda item = new ItemVenda();
        item.setVenda(objv);
        objp.setId(Integer.parseInt(carrinho.getValueAt(i, 0).toString()));
        item.setProduto(objp);
        item.setQtd(Integer.parseInt(carrinho.getValueAt(i, 2).toString()));
        item.setSubtotal(Double.parseDouble(carrinho.getValueAt(i, 4).toString()));

        qtd_estoque    = dao_produto.retornaEstoqueAtual(objp.getId());   // baixa de estoque
        qtd_comprada   = Integer.parseInt(carrinho.getValueAt(i, 2).toString());
        qtd_atualizada = qtd_estoque - qtd_comprada;
        dao_produto.baixaEstoque(objp.getId(), qtd_atualizada);

        DaoItemVenda daoitem = new DaoItemVenda();
        daoitem.cadastraItem(item);
    }
    JOptionPane.showMessageDialog(null, "Venda Registrada com Sucesso!");
}
```

**Princípios violados:** SRP; Code Smells: *Long Method*, *Primitive Obsession*, *Feature Envy*.

**Justificativa:**

Um único método de 72 linhas concentra a operação mais crítica do sistema. Ele acumula: leitura e conversão de campos de tela; cálculo de total pago e troco; formatação de data no padrão do MySQL; montagem dos objetos `Venda` e `ItemVenda`; persistência em três tabelas; cálculo e baixa de estoque; e exibição de mensagem ao usuário. São, no mínimo, seis responsabilidades.

Os efeitos práticos são graves e vão além da estética:

1. **A regra de negócio é intestável.** Não há como verificar o cálculo do troco ou a baixa de estoque sem instanciar um `JFrame` e um banco MySQL real.
2. **Não há transação.** `cadastrarVenda`, `baixaEstoque` e `cadastraItem` executam em conexões distintas e com *auto-commit*. Se a aplicação falhar no meio do laço (um item com quantidade inválida, por exemplo), o banco fica com uma venda registrada, parte do estoque baixado e apenas alguns itens gravados — **inconsistência permanente**, sem possibilidade de *rollback*.
3. **`DefaultTableModel` como modelo de negócio.** O carrinho é lido por índices numéricos mágicos (`getValueAt(i, 0)`, `(i, 2)`, `(i, 4)`). Reordenar uma coluna na tela corrompe silenciosamente os dados gravados no banco.
4. **Ausência de validação.** Não se verifica se `totalpago >= totalvenda`, nem se o estoque é suficiente. `qtd_atualizada` pode ficar negativa — o sistema aceita vender produto que não existe.
5. **`Double.parseDouble` sem tratamento.** Um campo vazio lança `NumberFormatException` não capturada.
6. **`double` para dinheiro.** Erros de arredondamento acumulam no total e no troco; o correto é `BigDecimal`.

**Proposta de refatoração:**

Extrair um serviço de aplicação transacional e reduzir o listener a três linhas:

```java
// service
public class ServicoVenda {
    private final VendaRepository vendaRepo;
    private final ItemVendaRepository itemRepo;
    private final ProdutoRepository produtoRepo;
    private final ConnectionFactory factory;

    public Venda finalizar(Venda venda, List<ItemVenda> itens, Pagamento pagamento) {
        pagamento.validarContra(venda.getTotal());   // lança se insuficiente

        try (Connection con = factory.getConnection()) {
            con.setAutoCommit(false);
            try {
                int idVenda = vendaRepo.inserir(con, venda);   // retorna GENERATED_KEYS
                venda.setId(idVenda);
                for (ItemVenda item : itens) {
                    produtoRepo.baixarEstoque(con, item.getProduto().getId(), item.getQtd());
                    item.setVenda(venda);
                    itemRepo.inserir(con, item);
                }
                con.commit();
                return venda;
            } catch (Exception e) {
                con.rollback();     // tudo ou nada
                throw new VendaNaoConcluidaException(e);
            }
        }
    }
}

// model — cálculo de troco onde ele pertence, testável isoladamente
public class Pagamento {
    private final BigDecimal cartao, cheque, dinheiro;

    public BigDecimal total()               { return cartao.add(cheque).add(dinheiro); }
    public BigDecimal troco(BigDecimal tot) { return total().subtract(tot); }
    public void validarContra(BigDecimal tot) {
        if (total().compareTo(tot) < 0) throw new PagamentoInsuficienteException();
    }
}

// view — apenas orquestra
private void btnfinalizarActionPerformed(ActionEvent evt) {
    try {
        Pagamento pg = lerPagamentoDaTela();
        Venda venda  = servicoVenda.finalizar(montarVenda(), lerCarrinho(), pg);
        txttroco.setText(formatador.format(pg.troco(venda.getTotal())));
        JOptionPane.showMessageDialog(this, "Venda Registrada com Sucesso!");
    } catch (PagamentoInsuficienteException e) {
        JOptionPane.showMessageDialog(this, "Valor pago insuficiente.");
    } catch (VendaNaoConcluidaException e) {
        JOptionPane.showMessageDialog(this, "Venda não registrada: " + e.getMessage());
    }
}
```

Além disso, substituir a leitura por índices do `DefaultTableModel` por uma `List<ItemVenda>` mantida como estado do carrinho, com o `TableModel` apenas refletindo essa lista.

---

### Problema 4 — Camada de dados exibindo caixas de diálogo Swing

**Arquivos:** todos os DAOs. Exemplos: `DaoCliente.java:71,74,113,141,192,236,280,333,360`; `DaoFuncionario.java:65,68,112,132,184,227,276,299,332`; `DaoVenda.java:50,117`; `DaoItemVenda.java:53`; `DaoProduto.java`; `DaoFornecedor.java`.

**Trecho do código:**

```java
public void cadastrarCliente(Cliente obj) {
    try {
        // ... monta e executa o INSERT ...
        JOptionPane.showMessageDialog(null, "Cadastrado com Sucesso!");   // (1)
    } catch (SQLException erro) {
        JOptionPane.showMessageDialog(null, "Erro: " + erro);             // (2)
    }
}

public List<Cliente> listarClientes() {
    try {
        // ...
    } catch (SQLException erro) {
        JOptionPane.showMessageDialog(null, "Erro :" + erro);
        return null;                                                      // (3)
    }
}
```

**Princípios violados:** SRP, DIP. Code Smells: *retorno `null`*, *exceção engolida*.

**Justificativa:**

Há três defeitos encadeados no mesmo trecho:

*(1) e (2) — SRP/DIP:* a classe de persistência decide **como o usuário é notificado**. Ela tem dois motivos para mudar: alteração no acesso a dados e alteração na forma de comunicação com o usuário. Se o sistema for portado para web, expuser uma API REST ou for executado em modo *batch*, todo DAO precisa ser reescrito — e, num servidor sem interface gráfica, `JOptionPane` lança `HeadlessException`, derrubando a operação. O DAO deveria depender de uma abstração de erro (uma exceção de domínio), nunca de um detalhe de apresentação.

*(3) — retorno `null` silencioso:* ao capturar a exceção e retornar `null`, o DAO informa o usuário mas **não informa o chamador**. O código cliente segue como se nada tivesse acontecido:

```java
// FrmCliente.java:640-647 — não há verificação de null
List<Cliente> lista = dao.buscaClientePorNome(nome);
for (Cliente c : lista) { ... }        // NullPointerException se a consulta falhou
```

O usuário vê primeiro a caixa "Erro: ..." e, em seguida, uma `NullPointerException` não tratada. O mesmo padrão aparece em `FrmVenda.java:532-534`, onde `dao.buscaporcpf()` pode retornar `null` e o resultado é usado direto em `obj.getNome()`.

Além disso, `JOptionPane.showMessageDialog(null, "Erro: " + erro)` expõe ao usuário final o *stack trace* e o SQL da aplicação — problema de segurança e de usabilidade.

**Proposta de refatoração:**

O DAO lança; a *view* decide o que mostrar. Além disso, usar *try-with-resources* (hoje o `stmt.close()` nunca executa no caminho de exceção — vazamento de recursos):

```java
// dao
public void cadastrar(Cliente obj) {
    String sql = "insert into tb_clientes (...) values (?,?,...)";
    try (PreparedStatement stmt = con.prepareStatement(sql)) {
        preencher(stmt, obj);
        stmt.executeUpdate();
    } catch (SQLException e) {
        throw new DataAccessException("Não foi possível cadastrar o cliente", e);
    }
}

public List<Cliente> listar() {
    // ...
    // nunca retorna null: em caso de vazio, retorna Collections.emptyList()
}

// view
private void btnsalvarActionPerformed(ActionEvent evt) {
    try {
        servico.cadastrar(montarClienteDaTela());
        JOptionPane.showMessageDialog(this, "Cadastrado com Sucesso!");
        limparCampos();
    } catch (DataAccessException e) {
        logger.log(Level.SEVERE, "Falha ao cadastrar cliente", e);   // detalhe vai pro log
        JOptionPane.showMessageDialog(this, "Não foi possível salvar. Tente novamente.");
    }
}
```

---

### Problema 5 — `ConnectionFactory` com credenciais fixas e sem abstração

**Arquivo:** `src/jdbc/ConnectionFactory.java:16-37`

**Trecho do código:**

```java
public class ConnectionFactory {
    private final String ip   = "127.0.0.1";
    private final String port = "3306";
    private final String user = "usuario";
    private final String pass = "123";
    private final String bd   = "BDVENDAS";

    public Connection getConnection() {
        try {
            return DriverManager.getConnection("jdbc:mysql://" + ip + ":" + port + "/" + bd, user, pass);
        } catch (SQLException erro) {
            System.err.println(erro);
            throw new RuntimeException(erro);
        }
    }
}
```

**Princípios violados:** DIP, OCP. Code Smells: *hardcoded configuration*, *credencial em código-fonte*.

**Justificativa:**

*OCP:* mudar de máquina, de porta, de banco ou de senha exige **editar e recompilar** a classe. Não existe ambiente de desenvolvimento, homologação e produção — existe um só, gravado no `.class` e versionado no Git (a senha `123` está no repositório, exposta a qualquer pessoa com acesso ao código).

*DIP:* como não há interface, os seis DAOs instanciam `new ConnectionFactory()` diretamente. Não é possível injetar um banco em memória (H2) para testes, nem um *pool* de conexões (HikariCP, C3P0). Hoje cada DAO abre uma conexão nova no construtor e **nunca a fecha** — como cada handler de botão faz `new DaoCliente()`, cada clique vaza uma conexão até esgotar o limite do servidor MySQL.

**Proposta de refatoração:**

```java
public interface ConnectionFactory {
    Connection getConnection() throws SQLException;
}

public class MySqlConnectionFactory implements ConnectionFactory {
    private final String url, user, pass;

    public MySqlConnectionFactory(Properties config) {
        this.url  = config.getProperty("db.url");
        this.user = config.getProperty("db.user");
        this.pass = config.getProperty("db.pass");
    }

    @Override
    public Connection getConnection() throws SQLException {
        return DriverManager.getConnection(url, user, pass);
    }
}
```

Com as credenciais em `config.properties` (fora do controle de versão, listado no `.gitignore`) ou em variáveis de ambiente. Os DAOs passam a receber a fábrica pelo construtor (injeção de dependência), e cada operação abre e fecha sua conexão via *try-with-resources* — ou obtém uma do *pool*.

---

### Problema 6 — `FrmCliente`, `FrmFornecedor` e `FrmFuncionario` são a mesma classe copiada três vezes

**Arquivos:** `src/view/FrmCliente.java` (896 linhas), `src/view/FrmFornecedor.java` (858), `src/view/FrmFuncionario.java` (991) — 2.745 linhas no total.

**Trecho do código** (`FrmCliente.java:677-703` e `FrmFuncionario.java:746-776` — estruturalmente idênticos):

```java
// FrmCliente.btnsalvarActionPerformed
Cliente obj = new Cliente();
obj.setNome(txtnome.getText());
obj.setRg(txtrg.getText());
obj.setCpf(txtcpf.getText());
obj.setEmail(txtemail.getText());
obj.setTelefone(txtfixo.getText());
// ... mais 8 setters idênticos ...
DaoCliente dao = new DaoCliente();
dao.cadastrarCliente(obj);
new Utilitarios().LimpaTela(painel_dados);

// FrmFuncionario.btnsalvarActionPerformed — mesmo bloco + 3 setters
Funcionario obj = new Funcionario();
obj.setNome(txtnome.getText());
obj.setRg(txtrg.getText());
obj.setCpf(txtcpf.getText());
obj.setEmail(txtemail.getText());
obj.setSenha(txtsenha.getText());          // ← única diferença real
obj.setCargo(txtcargo.getText());
obj.setNivel_acesso(cbnivel.getSelectedItem().toString());
obj.setTelefone(txtfixo.getText());
// ... mesmos 8 setters ...
DaoFuncionario dao = new DaoFuncionario();
dao.cadastrarFuncionarios(obj);
new Utilitarios().LimpaTela(painel_dados);
```

**Princípio violado:** DRY. Code Smells: *Duplicated Code*, *Large Class*, *Shotgun Surgery*.

**Justificativa:**

As três telas implementam o mesmo caso de uso — CRUD de uma entidade com nome, documento, contato e endereço — e possuem exatamente os mesmos sete handlers, com os mesmos nomes (`btnsalvar`, `jButton3` = editar, `jButton4` = excluir, `btnbusca`, `btnpesquisar`, `btnnovo`, `txtpesquisaKeyPressed`) e a mesma lógica linha a linha. As diferenças resumem-se ao tipo do objeto, ao DAO chamado e a três campos extras em `Funcionario` / um em `Fornecedor`.

O sintoma clássico do DRY quebrado é a **cirurgia com espingarda**: corrigir o `Integer.parseInt(txtnumero.getText())` — que lança `NumberFormatException` quando o campo está vazio — exige localizar e alterar **seis** blocos idênticos (salvar e editar, em três formulários). Basta esquecer um para o sistema ficar com comportamento inconsistente entre telas. Note que os nomes `jButton3` e `jButton4` foram copiados junto com o código, evidenciando que sequer houve renomeação após a cópia.

Some-se a isso o *Large Class*: com 896 a 991 linhas, cada formulário concentra construção de UI, validação, conversão de tipos, acesso a DAO e tratamento de erro.

**Proposta de refatoração:**

Extrair a estrutura comum para um formulário-base genérico (*Template Method*), deixando às subclasses apenas o que de fato varia:

```java
public abstract class FrmCadastroBase<T> extends JFrame {

    protected abstract CrudRepository<T> repositorio();
    protected abstract T lerDaTela();          // varia por entidade
    protected abstract void escreverNaTela(T entidade);
    protected abstract Object[] paraLinha(T entidade);

    // handlers implementados UMA única vez
    protected final void salvar() {
        try {
            repositorio().cadastrar(lerDaTela());
            notificar("Cadastrado com sucesso!");
            limparCampos();
            recarregarTabela();
        } catch (DataAccessException | ValidacaoException e) {
            notificarErro(e);
        }
    }

    protected final void editar()  { /* idem, uma vez só */ }
    protected final void excluir() { /* idem, uma vez só */ }
    protected final void pesquisar(String termo) { /* idem */ }
}

public class FrmCliente extends FrmCadastroBase<Cliente> {
    @Override protected CrudRepository<Cliente> repositorio() { return new DaoCliente(); }
    @Override protected Cliente lerDaTela() { /* só o mapeamento específico */ }
    // ...
}
```

Alternativa mais simples, sem herança: extrair um `FormularioPessoaPanel` reutilizável (composição) contendo os campos de contato e endereço, embutido nas três telas.

---

### Problema 7 — `baixaEstoque()` e `adicionarEstoque()` são o mesmo método

**Arquivo:** `src/dao/DaoProduto.java:252-296`

**Trecho do código:**

```java
public void baixaEstoque(int id, int qtd_nova) {
    try {
        String sql = "update tb_produtos  set qtd_estoque= ?  where id=?";
        PreparedStatement stmt = con.prepareStatement(sql);
        stmt.setInt(1, qtd_nova);
        stmt.setInt(2, id);
        // ...
    } catch (SQLException erro) { ... }
}

public void adicionarEstoque(int id, int qtd_nova) {
    try {
        String sql = "update tb_produtos  set qtd_estoque= ?  where id=?";   // idêntico
        PreparedStatement stmt = con.prepareStatement(sql);
        stmt.setInt(1, qtd_nova);
        stmt.setInt(2, id);
        // ...
    } catch (SQLException erro) { ... }
}
```

**Princípio violado:** DRY. Code Smells: *Duplicated Code*, *nome enganoso*.

**Justificativa:**

Os dois métodos têm corpos **byte a byte idênticos** — mesmo SQL, mesmos parâmetros, mesma ordem. A duplicação existe apenas porque os nomes sugerem semânticas opostas, mas nenhum dos dois soma ou subtrai: ambos apenas **sobrescrevem** `qtd_estoque` com o valor recebido. O cálculo real está espalhado nas telas (`FrmPagamento.java:271` faz `qtd_estoque - qtd_comprada`; `FrmEstoque.java:314` faz `qtd_estoque + qtd`), o que é *Feature Envy*: a regra de estoque vive na UI, não no domínio.

Pior, esse desenho cria uma **condição de corrida**: entre o `SELECT` de `retornaEstoqueAtual()` e o `UPDATE` de `baixaEstoque()`, outro caixa pode ter vendido o mesmo produto. A segunda escrita sobrescreve a primeira e o estoque fica errado — problema que desaparece se o cálculo for feito pelo próprio banco.

**Proposta de refatoração:**

Um único método, com o cálculo atômico no SQL e a semântica expressa pelo sinal do parâmetro:

```java
/** Ajusta o estoque de forma atômica. Delta negativo = baixa; positivo = entrada. */
public void ajustarEstoque(Connection con, int produtoId, int delta) {
    String sql = "update tb_produtos set qtd_estoque = qtd_estoque + ? "
               + " where id = ? and qtd_estoque + ? >= 0";
    try (PreparedStatement stmt = con.prepareStatement(sql)) {
        stmt.setInt(1, delta);
        stmt.setInt(2, produtoId);
        stmt.setInt(3, delta);
        if (stmt.executeUpdate() == 0) {
            throw new EstoqueInsuficienteException(produtoId);
        }
    } catch (SQLException e) {
        throw new DataAccessException("Falha ao ajustar estoque", e);
    }
}
```

A cláusula `qtd_estoque + ? >= 0` impede estoque negativo no próprio banco, e `qtd_estoque = qtd_estoque + ?` elimina a corrida.

---

### Problema 8 — Mapeamento `ResultSet → objeto` repetido em cada método de cada DAO

**Arquivos:** `DaoCliente.java:170-183, 217-230, 261-274, 311-324` (4 repetições de 14 linhas); `DaoFuncionario.java:157-175, 203-221, 249-267` (3 repetições de 17 linhas); padrão idêntico em `DaoFornecedor` e `DaoProduto`.

**Trecho do código** (`DaoCliente`, bloco que aparece quatro vezes na mesma classe):

```java
Cliente obj = new Cliente();
obj.setId(rs.getInt("id"));
obj.setNome(rs.getString("nome"));
obj.setRg(rs.getString("rg"));
obj.setCpf(rs.getString("cpf"));
obj.setEmail(rs.getString("email"));
obj.setTelefone(rs.getString("telefone"));
obj.setCelular(rs.getString("celular"));
obj.setCep(rs.getString("cep"));
obj.setEndereco(rs.getString("endereco"));
obj.setNumero(rs.getInt("numero"));
obj.setComplemento(rs.getString("complemento"));
obj.setBairro(rs.getString("bairro"));
obj.setCidade(rs.getString("cidade"));
obj.setUf(rs.getString("estado"));
```

O mesmo vale para o preenchimento do `PreparedStatement`: `cadastrarCliente` e `alterarCliente` repetem os 13 `stmt.setXxx()` na mesma ordem (`DaoCliente.java:53-65` e `94-106`).

**Princípio violado:** DRY.

**Justificativa:**

Adicionar uma coluna (por exemplo, `data_nascimento`) exige alterar **seis** pontos apenas em `DaoCliente`: dois SQLs, dois blocos de `setXxx` e quatro blocos de mapeamento. A chance de esquecer um é alta, e o erro só aparece em tempo de execução — um campo que fica nulo em uma consulta e preenchido em outra. Repare também na armadilha já presente: a coluna do banco chama-se `estado`, mas o atributo é `uf`; essa tradução está replicada em todos os pontos e qualquer divergência passa despercebida.

**Proposta de refatoração:**

Extrair um único mapeador privado por entidade:

```java
private Cliente mapear(ResultSet rs) throws SQLException {
    Cliente obj = new Cliente();
    obj.setId(rs.getInt("id"));
    obj.setNome(rs.getString("nome"));
    // ... um único lugar ...
    obj.setUf(rs.getString("estado"));
    return obj;
}

private void preencher(PreparedStatement stmt, Cliente obj) throws SQLException {
    stmt.setString(1, obj.getNome());
    // ... um único lugar ...
}

// uso
while (rs.next()) {
    lista.add(mapear(rs));
}
```

Em um passo seguinte, considerar um `RowMapper<T>` genérico compartilhado entre os DAOs, ou a adoção de um ORM (JPA/Hibernate) ou de um utilitário como JdbcTemplate.

---

### Problema 9 — Ausência total de interfaces: dependências concretas em todas as camadas

**Arquivos:** todo o projeto — não existe uma única `interface` declarada fora de `WebServiceCep`.

**Trecho do código:**

```java
// FrmVenda.java:530, 539, 556, 571 — quatro instanciações diretas na mesma classe
DaoCliente dao = new DaoCliente();
DaoProduto dao = new DaoProduto();

// FrmPagamento.java:245, 258, 275 — três DAOs instanciados dentro de um laço
DaoVenda dao_v = new DaoVenda();
DaoProduto dao_produto = new DaoProduto();      // dentro do for!
DaoItemVenda daoitem = new DaoItemVenda();      // dentro do for!

// DaoCliente.java:35 — DAO instanciando a fábrica concreta
this.con = new ConnectionFactory().getConnection();
```

**Princípio violado:** DIP.

**Justificativa:**

O DIP enuncia que módulos de alto nível não devem depender de módulos de baixo nível — ambos devem depender de abstrações. Aqui não há abstração alguma: cada `Frm*` cria com `new` a implementação concreta de que precisa, e cada `Dao*` cria a `ConnectionFactory` concreta. O grafo de dependências é totalmente rígido.

Consequências concretas neste projeto:

- **Impossível testar.** Não há como substituir `DaoCliente` por um dublê em memória; qualquer teste de `FrmVenda` exige um MySQL rodando em `127.0.0.1:3306` com o schema `BDVENDAS`.
- **Impossível trocar a persistência.** Migrar para PostgreSQL ou para uma API REST implica alterar todas as classes de `view`, não apenas as de `dao`.
- **Vazamento de conexões.** Como cada `new DaoProduto()` abre uma conexão no construtor e o laço de `FrmPagamento.java:258` está dentro do `for`, uma venda com 20 itens abre **41 conexões** que nunca são fechadas.

**Proposta de refatoração:**

Declarar interfaces no pacote de domínio e injetar as implementações pelo construtor:

```java
// dominio/repository — a abstração pertence à camada de alto nível
public interface ClienteRepository {
    void cadastrar(Cliente c);
    void alterar(Cliente c);
    void excluir(int id);
    List<Cliente> listar();
    Optional<Cliente> buscarPorCpf(String cpf);
    List<Cliente> buscarPorNome(String nome);
}

// dao — a implementação depende da abstração
public class DaoCliente implements ClienteRepository {
    private final ConnectionFactory factory;
    public DaoCliente(ConnectionFactory factory) { this.factory = factory; }
    // ...
}

// view — recebe a abstração, não a cria
public class FrmVenda extends JFrame {
    private final ClienteRepository clientes;
    private final ProdutoRepository produtos;

    public FrmVenda(ClienteRepository clientes, ProdutoRepository produtos) {
        this.clientes = clientes;
        this.produtos = produtos;
        initComponents();
    }
}
```

A montagem do grafo de objetos passa a ocorrer em um único ponto (o `main`, ou uma classe `AppContext`), o que também elimina a instanciação de DAOs dentro de laços.

---

### Problema 10 — `Funcionario.getSenhaCriptografada()` não criptografa nada

**Arquivo:** `src/model/Funcionario.java:24-26`

**Trecho do código:**

```java
public String getSenhaCriptografada() {
    return "*****";
}
```

**Princípios violados:** YAGNI; Code Smell: *código enganoso / método morto*.

**Justificativa:**

O método não é chamado em lugar nenhum do projeto (verificação por busca em todo o código-fonte) e não faz o que seu nome promete: retorna uma constante literal, sem qualquer relação com o valor de `senha`. É um método que **mente** — o pior tipo de código morto, porque um desenvolvedor futuro pode usá-lo confiando que há criptografia real, e mascarar assim uma falha de segurança grave.

O problema de fundo é maior: as senhas são armazenadas **em texto puro** no banco (`DaoFuncionario.java:48`), consultadas em texto puro no login (`where email = ? and senha = ?`, linha 286) e — o mais grave — **exibidas na tabela da tela de funcionários** (`FrmFuncionario.java:869`, coluna 5 do `JTable`, alimentada por `c.getSenha()`). Qualquer usuário com acesso à tela vê a senha de todos os colegas.

**Proposta de refatoração:**

Remover o método e implementar hashing de verdade:

```java
public class Funcionario {
    private String senhaHash;   // nunca a senha em claro

    public void definirSenha(String senhaEmClaro) {
        this.senhaHash = BCrypt.hashpw(senhaEmClaro, BCrypt.gensalt());
    }

    public boolean verificarSenha(String tentativa) {
        return BCrypt.checkpw(tentativa, senhaHash);
    }
}
```

E ajustar a autenticação para buscar o funcionário **apenas pelo e-mail**, comparando o hash em memória — nunca enviando a senha no `WHERE`. Remover também a coluna de senha do `JTable` de `FrmFuncionario`.

---

### Problema 11 — `Utilitarios`: classe sem coesão, dentro do pacote errado

**Arquivo:** `src/model/Utilitarios.java`

**Trecho do código:**

```java
package model;                       // ← pacote de domínio

import view.FrmMenu;                 // ← importa a view
import javax.swing.JPanel;
import javax.swing.JTextField;

public class Utilitarios {

    public void LimpaTela(JPanel container) {       // nome fora da convenção Java
        Component components[] = container.getComponents();
        for (Component component : components) {
            if (component instanceof JSplitPane) {
                System.out.println("-> " + ((JTextField) ((JSplitPane) component)
                        .getLeftComponent()).getText());          // debug esquecido
                ((JTextField) ((JSplitPane) component).getLeftComponent()).setText(null);
            }
            if (component instanceof JTextField) {
                ((JTextField) component).setText(null);
            }
        }
    }

    public boolean verificaLimpo(JPanel container) {
        // ...
        System.out.println("->" + component.getName());           // debug esquecido
        if (component instanceof JTextField && component.getName() != null
                && (component.getName().equals("cod"))) {         // string mágica
            // ...
        }
    }
}
```

**Princípios violados:** SRP, DIP (dependência model → view). Code Smells: *classe utilitária genérica*, *cadeia de casts*, *`System.out.println` de depuração*, *string mágica*, *código comentado*.

**Justificativa:**

O nome "Utilitarios" já denuncia a ausência de responsabilidade definida — é um depósito de funções sem lar. Somam-se a isso:

- **Pacote errado:** está em `model` (domínio) mas manipula exclusivamente componentes Swing e importa `view.FrmMenu`. O domínio passa a depender da apresentação, invertendo a direção correta da dependência.
- **Método de instância sem estado:** `new Utilitarios().LimpaTela(...)` é chamado em todos os formulários — cria-se um objeto apenas para invocar um método que não usa nenhum campo.
- **Cadeia de casts frágil:** `((JTextField) ((JSplitPane) component).getLeftComponent())` assume que o componente à esquerda de todo `JSplitPane` é um `JTextField`. Qualquer alteração no layout provoca `ClassCastException`.
- **Não é recursivo:** só varre o primeiro nível de componentes; campos dentro de painéis aninhados nunca são limpos — bug silencioso.
- **`System.out.println` de depuração** deixado em produção, imprimindo o conteúdo dos campos no console.
- **String mágica `"cod"`** determinando a regra de validação.
- **Código morto:** o método `adicionaImagem()` está inteiramente comentado (linhas 55-68), inclusive com chaves desbalanceadas comentadas.

**Proposta de refatoração:**

Mover para `view.util`, tornar `static`, corrigir a recursão e remover o resto:

```java
package view.util;

public final class ComponentesSwing {
    private ComponentesSwing() { }

    /** Limpa recursivamente todos os JTextField contidos no container. */
    public static void limparCampos(Container container) {
        for (Component c : container.getComponents()) {
            if (c instanceof JTextField) {
                ((JTextField) c).setText("");
            } else if (c instanceof Container) {
                limparCampos((Container) c);      // agora entra nos painéis aninhados
            }
        }
    }
}
```

A validação de "campo obrigatório preenchido" deve sair daqui e virar responsabilidade do objeto de domínio ou de um validador dedicado, e não depender do `name` de um componente gráfico.

---

### Problema 12 — `DaoVenda.retornaUltimaVenda()` recupera o ID com `max(id)`

**Arquivo:** `src/dao/DaoVenda.java:57-79`, usado em `FrmPagamento.java:249`

**Trecho do código:**

```java
public int retornaUltimaVenda() {
    int idvenda = 0;
    String sql = "select max(id) id from tb_vendas";
    PreparedStatement ps = con.prepareStatement(sql);
    ResultSet rs = ps.executeQuery();
    if (rs.next()) {
        Venda p = new Venda();
        p.setId(rs.getInt("id"));
        idvenda = p.getId();
    }
    return idvenda;
}
```

**Code Smells:** *acoplamento temporal*, *condição de corrida*, *objeto instanciado sem necessidade*.

**Justificativa:**

O método só produz o resultado correto se for chamado **imediatamente** após `cadastrarVenda()` e se nenhum outro caixa registrar uma venda no intervalo. Essa dependência de ordem não está expressa em nenhuma assinatura — é acoplamento temporal puro, invisível ao compilador.

Em operação com dois pontos de venda simultâneos, o cenário de falha é trivial: o Caixa A insere a venda 100; o Caixa B insere a venda 101; o Caixa A chama `retornaUltimaVenda()` e recebe **101**. Todos os itens da venda do Caixa A são gravados em `tb_itensvendas` vinculados à venda do Caixa B. A venda 100 fica sem itens e a 101 fica com itens duplicados — corrupção silenciosa de dados fiscais.

Há ainda o detalhe menor de instanciar um objeto `Venda` apenas para transportar um `int` entre duas linhas.

**Proposta de refatoração:**

Obter a chave gerada na própria operação de inserção, eliminando a segunda consulta e a corrida:

```java
public int inserir(Connection con, Venda venda) {
    String sql = "insert into tb_vendas (cliente_id, data_venda, total_venda, observacoes) "
               + "values (?,?,?,?)";
    try (PreparedStatement stmt =
             con.prepareStatement(sql, Statement.RETURN_GENERATED_KEYS)) {
        stmt.setInt(1, venda.getCliente().getId());
        stmt.setDate(2, Date.valueOf(venda.getData()));
        stmt.setBigDecimal(3, venda.getTotal());
        stmt.setString(4, venda.getObservacoes());
        stmt.executeUpdate();

        try (ResultSet keys = stmt.getGeneratedKeys()) {
            if (keys.next()) return keys.getInt(1);
            throw new DataAccessException("Venda inserida sem ID gerado");
        }
    } catch (SQLException e) {
        throw new DataAccessException("Falha ao inserir venda", e);
    }
}
```

O método `retornaUltimaVenda()` deixa de existir.

---

### Problema 13 — Comunicação entre telas via campos públicos

**Arquivos:** `src/view/FrmPagamento.java:337`, `src/view/FrmMenu.java:391-392`, uso em `FrmVenda.java:463-467` e `DaoFuncionario.java:314-315`

**Trecho do código:**

```java
// FrmPagamento
public javax.swing.JTextField txttotal;     // componente Swing exposto

// FrmMenu
public javax.swing.JMenuItem menu_controlevendas;
public javax.swing.JMenuItem menu_posicao;

// FrmVenda — passa dados escrevendo dentro de outra tela
FrmPagamento telap = new FrmPagamento();
telap.txttotal.setText(String.valueOf(total));   // valor trafega como String de UI
telap.cliente = obj;
telap.carrinho = carrinho;                       // DefaultTableModel compartilhado
telap.setVisible(true);

// DaoFuncionario — a camada de dados mexe nos menus
tela.menu_posicao.setEnabled(false);
tela.menu_controlevendas.setVisible(false);
```

**Princípios violados:** Encapsulamento; DIP; *dependências diretas entre classes*.

**Justificativa:**

Os campos foram tornados `public` (alterando o código gerado pelo NetBeans) unicamente para permitir que outra classe escreva neles. O resultado é que o estado interno da tela de pagamento é manipulável por qualquer classe do projeto — inclusive por um DAO, como se vê em `DaoFuncionario`.

Além da quebra de encapsulamento, há um problema de modelagem: o **valor total da venda trafega como texto de um `JTextField`**. `FrmVenda` converte `double → String`, e `FrmPagamento` converte `String → double` de volta (linha 220). Qualquer diferença de *locale* (vírgula × ponto decimal) quebra a conversão em tempo de execução. O dado de negócio está viajando dentro de um widget.

Não existe contrato algum: renomear `txttotal` para `txtTotalVenda` compila em `FrmPagamento` e só falha ao abrir `FrmVenda`.

**Proposta de refatoração:**

Passar os dados por construtor, com tipos de domínio, mantendo os componentes privados:

```java
public class FrmPagamento extends JFrame {
    private final Venda venda;
    private final List<ItemVenda> itens;
    private final ServicoVenda servico;

    public FrmPagamento(Venda venda, List<ItemVenda> itens, ServicoVenda servico) {
        this.venda   = venda;
        this.itens   = itens;
        this.servico = servico;
        initComponents();
        txttotal.setText(formatador.format(venda.getTotal()));   // campo volta a ser private
    }
}

// FrmVenda
new FrmPagamento(venda, carrinho.getItens(), servico).setVisible(true);
```

Para os menus de `FrmMenu`, expor um método de intenção em vez dos componentes:

```java
public void aplicarPerfil(Perfil perfil) {
    menu_posicao.setEnabled(perfil.podeAcessar(Funcionalidade.POSICAO_ESTOQUE));
    menu_controlevendas.setVisible(perfil.podeAcessar(Funcionalidade.CONTROLE_VENDAS));
}
```

---

### Problema 14 — Código morto e classes sem propósito

**Arquivos:** `src/jdbc/TestaConexao.java` (29 linhas); `src/model/Utilitarios.java:55-68`; handlers vazios espalhados pelos formulários.

**Trecho do código:**

```java
// TestaConexao.java — "teste" manual que só funciona com interface gráfica
public class TestaConexao {
    public static void main(String[] args) {
        try {
            new ConnectionFactory().getConnection();
            JOptionPane.showMessageDialog(null, "Conectado com sucesso!");
        } catch (HeadlessException erro) {     // captura a exceção errada
            JOptionPane.showMessageDialog(null, "Ops aconteceu o erro: " + erro);
        }
    }
}

// FrmVenda.java:474-478 — botão que não faz nada
private void btncancelarActionPerformed(ActionEvent evt) {
    // botao cancelar venda
}

// FrmVenda.java:480-502 e FrmEstoque.java:290-296 — 8 handlers vazios
private void txtnomeActionPerformed(ActionEvent evt) {
    // TODO add your handling code here:
}
```

**Princípios violados:** YAGNI; Code Smells: *Dead Code*, *Speculative Generality*.

**Justificativa:**

`TestaConexao` aparenta ser um teste, mas não é: não usa framework algum, exige interação humana e captura `HeadlessException` — que é lançada pelo `JOptionPane`, e **não** pela conexão. Se `getConnection()` falhar, o `RuntimeException` lançado por `ConnectionFactory` não é capturado e a aplicação quebra com stack trace no console. Ou seja, o "teste de conexão" não testa o caso de conexão falha.

O botão **Cancelar Venda** de `FrmVenda` existe na interface e não faz nada — o usuário clica e o sistema não responde, com o carrinho permanecendo carregado. É pior que ausência de funcionalidade: é funcionalidade prometida e não entregue.

Os oito handlers `ActionPerformed` vazios são ruído gerado pelo editor visual: aumentam o tamanho das classes e obrigam quem lê o código a verificar um por um se há lógica ali.

`Utilitarios.adicionaImagem()` está integralmente comentado, incluindo chaves, o que desalinha a indentação do restante do arquivo.

**Proposta de refatoração:**

- Excluir `TestaConexao`; substituir por um teste JUnit real com banco em memória (H2) ou Testcontainers.
- Implementar `btncancelarActionPerformed` (limpar carrinho, zerar total, pedir confirmação) ou remover o botão da interface.
- Remover todos os handlers vazios e desconectar os *listeners* correspondentes no editor visual.
- Excluir o bloco comentado de `Utilitarios`; o histórico do Git preserva o código, caso volte a ser necessário.

---

### Problema 15 — Credenciais de acesso irrestrito codificadas no login

**Arquivo:** `src/dao/DaoFuncionario.java:323-329`

**Trecho do código:**

```java
else if (email.equals("admin") && senha.equals("admin")) {
    JOptionPane.showMessageDialog(null, "Seja bem vindo ao Sistema");
    FrmMenu tela = new FrmMenu();
    tela.setUsuarioLogado("Admin");
    tela.setVisible(true);
}
```

**Princípios violados:** OCP; Code Smells: *regra de negócio hardcoded*, *credencial embutida*, *backdoor*.

**Justificativa:**

Trata-se de uma credencial mestra `admin/admin` embutida no código-fonte, que concede acesso total ao sistema **sem passar pelo banco de dados**. Não pode ser desativada, alterada ou auditada sem recompilar a aplicação — violação direta do OCP, já que o comportamento de autenticação não é configurável nem extensível.

Do ponto de vista de segurança, é o pior cenário possível: a credencial está versionada no Git, é a combinação mais testada em qualquer ataque de força bruta, e o acesso resultante não fica registrado em lugar algum (não há usuário real associado — `setUsuarioLogado("Admin")` recebe uma string literal). Nenhuma auditoria consegue identificar quem entrou.

Observe também que este `else if` só é avaliado quando a consulta ao banco **não** retorna linhas, o que torna o comportamento ainda menos previsível: criar um usuário real com e-mail `admin` altera silenciosamente o fluxo.

**Proposta de refatoração:**

Remover o bloco. A necessidade legítima por trás dele — ter um administrador disponível na primeira execução — resolve-se com um *seed* controlado:

```sql
-- migration inicial: usuário criado no banco, com hash e senha temporária
INSERT INTO tb_funcionarios (nome, email, senha, nivel_acesso, senha_expirada)
VALUES ('Administrador', 'admin@empresa.com', '$2a$10$...', 'Admin', true);
```

Com `senha_expirada = true`, o sistema exige a troca da senha no primeiro acesso. O administrador passa a ser um registro auditável como qualquer outro, e o fluxo de autenticação tem um único caminho.

---

## 4. Panorama consolidado

### Violações por princípio

| Princípio | Ocorrências identificadas | Caso mais representativo |
|---|---|---|
| **SRP** | 5 | `DaoFuncionario.efetuaLogin()` — 5 responsabilidades em 1 método |
| **OCP** | 3 | Cadeia `if/else` de níveis de acesso |
| **LSP** | 2 | `Funcionario`/`Fornecedor extends Cliente` |
| **ISP** | 1 | `Fornecedor` herda `getRg()`/`getCpf()` que não usa |
| **DIP** | 6 | `dao` importando `view`; ausência total de interfaces |
| **DRY** | 3 | Três formulários CRUD copiados (2.745 linhas) |
| **YAGNI** | 3 | `getSenhaCriptografada()`, `TestaConexao`, handlers vazios |

### Code smells por categoria

| Smell | Onde ocorre |
|---|---|
| Métodos longos | `btnfinalizarActionPerformed` (72 linhas), `efetuaLogin` (60 linhas) |
| Classes grandes | `FrmFuncionario` (991), `FrmCliente` (896), `FrmFornecedor` (858) |
| Código duplicado | 3 formulários CRUD; 2 métodos de estoque idênticos; mapeamento `ResultSet` ×4 por DAO |
| Excesso de `if/else` | `efetuaLogin` — 4 ramos decidindo permissões |
| Dependências diretas | `new Dao*()` em 15+ pontos; `new ConnectionFactory()` em 6 DAOs |
| Interfaces extensas | `Cliente` impõe 26 métodos públicos a seus dois "subtipos" |
| Vazamento de recursos | conexões e `PreparedStatement` nunca fechados no caminho de exceção |
| Falta de transação | venda gravada em 3 tabelas sem `commit`/`rollback` |
| Retorno de `null` | 8 métodos de DAO retornam `null` em erro, sem verificação no chamador |

### Diagnóstico da causa raiz

Os quinze problemas não são independentes — três decisões estruturais os produzem:

**(a) Ausência de camada de serviço.** Não existe lugar para a regra de negócio morar. Ela se acomoda onde couber: no listener do botão (cálculo de troco, baixa de estoque) ou no DAO (decisão de permissões). Daí decorrem as violações de SRP e a impossibilidade de testar.

**(b) Ausência de abstrações.** Sem uma única interface, toda dependência é concreta e criada com `new` no ponto de uso. Daí decorrem as violações de DIP, os vazamentos de conexão e o acoplamento entre `view` e `dao` nos dois sentidos.

**(c) Herança usada para reaproveitar campos.** `Funcionario extends Cliente` não expressa uma relação de subtipo, apenas evita redigitar atributos. Daí decorrem as violações de LSP e ISP.

### Roteiro de refatoração sugerido

Ordenado por relação custo/benefício, com os passos iniciais servindo de base para os seguintes:

| Etapa | Ação | Princípios recuperados |
|---|---|---|
| 1 | Extrair interfaces `*Repository` e injetar dependências pelo construtor | DIP |
| 2 | Remover `JOptionPane` dos DAOs; introduzir `DataAccessException` | SRP, DIP |
| 3 | Criar `ServicoVenda` e `ServicoAutenticacao` com controle transacional | SRP |
| 4 | Substituir herança por composição (`Endereco`, `Contato` como Value Objects) | LSP, ISP |
| 5 | Extrair `FrmCadastroBase<T>` e unificar os três formulários CRUD | DRY |
| 6 | Substituir `if/else` de perfis por `enum` polimórfico | OCP |
| 7 | Externalizar credenciais; adotar pool de conexões; remover backdoor `admin/admin` | DIP, OCP, segurança |
| 8 | Remover código morto (`TestaConexao`, `getSenhaCriptografada`, handlers vazios) | YAGNI |
| 9 | Migrar valores monetários de `double` para `BigDecimal` | correção |
| 10 | Cobrir os serviços com testes automatizados (viabilizado pela etapa 1) | — |

---

## 5. Conclusão

O *Sistema Vendas* apresenta uma separação de camadas apenas nominal: os pacotes `model`, `dao` e `view` existem, mas as dependências entre eles fluem nos dois sentidos, com `DaoFuncionario` importando `view.FrmMenu` e formulários instanciando DAOs concretos. Identificamos **15 problemas**, cobrindo os cinco princípios SOLID e sete categorias de code smell.

Três achados merecem destaque pelo impacto além do desenho: a **ausência de transação** ao registrar uma venda (`FrmPagamento`), que pode deixar o banco permanentemente inconsistente; o **`max(id)` para recuperar a chave da venda** (`DaoVenda`), que vincula itens à venda errada em operação concorrente; e as **senhas em texto puro exibidas na tela de funcionários**, acompanhadas de um backdoor `admin/admin` no código-fonte.

O ponto de partida da refatoração é a etapa 1 do roteiro — extrair interfaces e inverter as dependências. Sozinha, ela não corrige nenhuma regra de negócio, mas torna o sistema testável, e é a testabilidade que permite executar as etapas seguintes com segurança. Esse é, no fim, o argumento prático a favor do SOLID que este projeto ilustra por contraste: o custo de não aplicá-lo não aparece na escrita do código, e sim na primeira vez que é preciso mudá-lo.
