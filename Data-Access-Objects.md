# Introdução

Esta secção é dedicada à explicação do funcionamento dos _Data Access Objects_. 

No projeto em questão, os _Data Access Objects_, ou DAO's, serão utilizados para aceder à Base de Dados em SQL cuja _schema_ encontramos [aqui](https://github.com/ProjetoLI4-TP1-G3-19-20/LI4/blob/master/BD/trabalholi4.mwb). Para aceder às respetivas tabelas na BD, utilizam-se os seguintes objetos:

* [VisitanteDAO](https://github.com/ProjetoLI4-TP1-G3-19-20/LI4/tree/master/Codigo/BackEnd/TrabalhoLI4/VisitanteDAO.cs)
* [VisitasDAO](https://github.com/ProjetoLI4-TP1-G3-19-20/LI4/tree/master/Codigo/BackEnd/TrabalhoLI4/VisitasDAO.cs)
* [PedidoVisitaDAO](https://github.com/ProjetoLI4-TP1-G3-19-20/LI4/tree/master/Codigo/BackEnd/TrabalhoLI4/PedidoVisitaDAO.cs)
* [InstituicaoDAO](https://github.com/ProjetoLI4-TP1-G3-19-20/LI4/tree/master/Codigo/BackEnd/TrabalhoLI4/InstituicaoDAO.cs)
* [DepartamentoDAO](https://github.com/ProjetoLI4-TP1-G3-19-20/LI4/tree/master/Codigo/BackEnd/TrabalhoLI4/DepartamentoDAO.cs)
* [ColaboradorDAO](https://github.com/ProjetoLI4-TP1-G3-19-20/LI4/tree/master/Codigo/BackEnd/TrabalhoLI4/ColaboradorDAO.cs)
* [AdministradorDAO](https://github.com/ProjetoLI4-TP1-G3-19-20/LI4/tree/master/Codigo/BackEnd/TrabalhoLI4/AdministradorDAO.cs)
* [PessoaDeInteresseDAO](https://github.com/ProjetoLI4-TP1-G3-19-20/LI4/tree/master/Codigo/BackEnd/TrabalhoLI4/PessoaDeInteresseDAO.cs)

# Funcionamento
Cada um dos objetos listados implementa um conjunto de funcionalidades semelhante, as quais passamos a esclarecer.

Todos os construtores de classe são parametrizados e o único parâmetro que recebem trata-se de uma _string_ que representa a conexão à base de dados em questão.

## VisitanteDAO
* **_void put(Visitante v)_**: Guardar o objeto v na Base de Dados;
* **_boolean emailExiste(string emailEntrada)_**: Verificar a existência do emailEntrada na Base de Dados, na tabela _Visitante_;
* **_Visitante Get(string email)_**: Devolve um objeto _Visitante_ cuja entrada _email_ na tabela é a mesma que a passada como input;
* **_Visitante Get(int id)_**: Devolve um objeto _Visitante_ cuja entrada _id_ na tabela é a mesma que a passada como input;
* **_ICollection\<Visitante\> getAll()_**: Devolve uma coleção com todos os objetos _Visitante_ guardados na BD.
* **_string getNome(int id)_**: Dado um ID, devolve o nome do Visitante com esse ID.

## VisitasDAO
* **_void Put(Visita visit)_**:
* **_Visita Get(int id_visit, int id_inst, DateTime data_inicio)_**:
* **_void finishVisita(string user, DateTime begin, string aval)_**
* **_void initVisita(string user, DateTime begin)_**
* **_public void Update(Visita visit, int id_inst,int iduser)_**
* **_List\<Visita\> GetAllByUser(int id_user)_**
* **_ICollection\<Visita\> GetAll(int id_user, int id_inst, DateTime data_inicio)_**
* **_List\<Vaga\> getVagas(string nome)_**
* **_void deleteVaga(string nome, DateTime inicio)_**
* **_void putVaga(DateTime inicio, DateTime fim, string nome)_**
* **_List\<Visita\> getFutureVisits(String visitado)_**