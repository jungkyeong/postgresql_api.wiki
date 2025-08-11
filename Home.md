## 버전 관리

version_001: json message read DB management


## DB 설치 세팅

1. libpq 설치
* sudo apt install libpq-dev

2. 데이터베이스 생성 및 접근
* CREATE DATABASE test_db;
* \c test_db

3. 기본 테이블 생성
* CREATE TABLE users (id SERIAL PRIMARY KEY, username VARCHAR(32) NOT NULL, position VARCHAR(32), created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP);

## Json 구조
 {
         "info" : 
        {
                 "position" : "ST",
                "username" : "alice"
         },
        "tablename" : "users"
 }


* 해당 API 내에서 DB 등록 시, Bool, int, binary 등 안 보고 무조건 string으로 저장하도록 되어 있음
