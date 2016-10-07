Opsætning af Database til ISBN af //Simon Smith:

Database stregkode
Table books
¬	Id
¬	Author
¬	Price
¬	Titel
¬	ISBN
¬	release
¬	
Table education
¬	Id
¬	Ename
¬	year
Table users
¬	id
¬	Username
¬	Password
¬	Name
¬	Email
¬	Phone
¬	type
Table Semesterlist
¬	id
¬	education
¬	period
kode

create database stregkode;

create table books(id int(11) unsigned primary key auto_increment, titel varchar(255) not null, author varchar(255) not null, release int(11));

create table education(id int(11) primary key auto_increment, ename varchar(255) not null, year int(11) not null);

create table users(id int(11) primary key auto_increment, name varchar(255) not null, username varchar(255) not null, password varchar(255) not null, email varchar(255) not null, phone int(11) not null, type int(1)not null default ‘2’);

create table semesterlist(id int(11) primary key auto_increment, education varchar(255) not null, period int(1));

