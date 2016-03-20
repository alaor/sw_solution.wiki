* Rode o script createTable para gerar sua tabela localizado em `sw_solution/scripts`.

* Em seguida, modifique se necessário a configuração do seu banco de dados no arquivo hibernate.cfg.xml localizado em `sw_solution/projeto/projeto/Models/NHibernate` alterando os dados da tag abaixo:

>     <property name="connection.connection_string">
      Server=localhost;database=localhost;Integrated Security=SSPI;
    </property>

* Feito isso, basta rodar o projeto e digitar no seu browser preferido a url `localhost:61608/produto`

(: