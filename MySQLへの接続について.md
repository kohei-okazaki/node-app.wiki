# Node.jsでMySQL 8.0へ接続時のエラー  

## 原因  
MySQL8.0でパスワードの認証形式が変更されているが、  
Node.jsの「mysql」にはまだ実装されていないため(2019/09/08時点の情報)  

## 解決策  
認証方法を「mysql_native_password」に変更することで解決  
以下のSQLをMySQLで流す。  

`ALTER USER '${userName}'@'localhost' IDENTIFIED WITH mysql_native_password BY '${password}'` 

ユーザー名(${userName})とパスワード(${password})は各自のMySQLの情報に置き換えること  

## 参考サイト  
1. https://qiita.com/monga3/items/6583c07a9b275b469608
2. stackoverflow.com