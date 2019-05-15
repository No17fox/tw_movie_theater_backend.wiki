# 将 CSV 中的数据导入 MySQL 数据库

```sql
CREATE DATABASE tw_movie_theater;
USE tw_movie_theater;

-- id,alt,year,title,rating,original_title,directors,casts,genres,image
CREATE TABLE movie (
    id INT PRIMARY KEY,
    alt VARCHAR(50),
    year INT,
    title VARCHAR(100),
    rating DOUBLE,
    original_title VARCHAR(100),
    directors VARCHAR(100),
    casts VARCHAR(100),
    genres VARCHAR(100),
    image VARCHAR(100)
);

-- 路径需要修改成本地的路径
LOAD DATA INFILE 'D:/data/movies.csv'
INTO TABLE movie
FIELDS TERMINATED BY ','  OPTIONALLY ENCLOSED BY '"' ESCAPED BY '"'
LINES TERMINATED BY '\r\n'IGNORE 1 LINES IGNORE 1 LINES;

SELECT * FROM movie;

```

