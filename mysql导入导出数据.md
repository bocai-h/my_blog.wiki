## mysql数据导入导出
 ```
  # 1. 安装数据库
     sudo apt-get install -y mysql-server mysql-client libmysqlclient-dev

  # 2. 创建账户
    create user 'username'@'localhost' identified by 'secret';
    grant all privileges on database_name to 'username'@'localhost';

  # 3. 导入导出数据
   # 数据库的数据和表结构导出
   mysqldump -u user -p my_database >output.sql

   # 数据库的数据导出
   mysqldump -u user -p my_database --no-create-info >output.sql

   # 数据库的导入
   mysql -u username -p -h localhost target_database < output.sql
 ```
  