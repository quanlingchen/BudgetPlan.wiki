         String sql="**create** table **type** (id int, type_id int, content CHAR(40) NOT NULL, primary key (id, type_id) )";
         //exe(stmt,sql);
         sql="**INSERT INTO type** (id, type_id, content) VALUES (0,1,'question' ),(0,2,'plan' ),(0,3,'item' ),(1,1,'What''s your pet''s name?' ),(1,2,'In what city were you born?' ),(1,3,'What is the name of your first school?'" +
            "),(2,1,'weekly' ),(2,2,'biweekly' ),(2,3,'monthly' ),(2,4,'annually' ),(3,1,'income' ),(3,2,'expends' ),(3,3,'saving')";
         exe(stmt,sql);
         sql="**create table users**(id VARCHAR(6) primary key, email VARCHAR(30), pw VARCHAR(8) not null, quiz int, answer VARCHAR(30))";
          exe(stmt,sql);
          sql="**create table plan**(user_id varchar(6) references users(id), id varchar(6) primary key, name varchar(30), type int,comment varchar(30))";
          exe(stmt,sql);
          sql="**create table item**(user_id varchar(6)references users(id),plan_id varchar(6) references plan(id), id varchar(6) primary key, name varchar(30), amount Decimal(5,2),c_date date, type int,comment varchar(30))";
          exe(stmt,sql);
          sql="**INSERT INTO users**(id, email, pw,quiz,answer)values('a',null,'1',1,'a1')";
         exe(stmt,sql);
