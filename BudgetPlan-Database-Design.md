<pre>Tables: every field name with 'id' in it will be key, all fields without mark will be char
User:  id(6), email(30), pw(8), security_q, answer(30)
Item:  user_id(6), item_id, type, amount(int), comment(30)
Types: id, content_id, content(30)

Type table:
0,1,question
0,2,plan
0,3,item
1,1,What's your pet's name?
1,2,In what city were you born?
1,3,What is the name of your first school?
2,1,weekly
2,2,biweekly
2,3,monthly
2,4,annually
3,1,income
3,2,expends
3,3,saving

Relationships:
User.id = Item.user_id
User.security_q = select content_id from Type where id = 1;
Item.type = select content_id from Type where id = 3;
</pre>