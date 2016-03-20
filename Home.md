* Rode o script createTable para gerar sua tabela localizado em `sw_solution/scripts`. 
O SQL Server foi o banco de dados utilizizado na aplicação.




* Em seguida, modifique se necessário a configuração do seu banco de dados no arquivo `hibernate.cfg.xml` localizado em `sw_solution/projeto/projeto/Models/NHibernate` alterando os dados da tag abaixo:

>     <property name="connection.connection_string">
      Server=localhost;database=localhost;Integrated Security=SSPI;
    </property>


* Feito isso, basta rodar o projeto e digitar no seu browser preferido a url `localhost:61608/produto`

(: