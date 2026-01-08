## 버전 관리

* version_001: json message read DB management
* version_002: offset, count 조회
* version_003: 기간 조회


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

## jsoncpp 예시
* 생성
`    // make json file`

    `Json::Value resroot;`

    `resroot["tablename"] = "users";`

    `Json::Value info_obj;`

    `info_obj["username"] = "alice";`

    `info_obj["position"] = "ST";`

    `resroot["info"] = info_obj;`

    `Json::StreamWriterBuilder abuilder;`

    `std::string create_json_file = Json::writeString(abuilder, resroot);`


* 수정
`    // make json file`

    `Json::Value resroot_a;`

    `resroot_a["tablename"] = "users";`

    `resroot_a["switch_target_key"] = "username";`

    `resroot_a["switch_target_value"] = "alice";`

    `Json::Value info_obj_a;`

    `info_obj_a["username"] = "Bob";`

    `info_obj_a["position"] = "ST";`

    `resroot_a["info"] = info_obj_a;`

    `Json::StreamWriterBuilder abuilder_a;`

    `std::string modify_json_file = Json::writeString(abuilder_a, resroot_a);`


* 조회
`    // make json file`

    `Json::Value resroot_c;`

    `resroot_c["tablename"] = "users";`

    `resroot_c["wild_card"] = "true"; // wild card search`

    `resroot_c["count"] = "1";`


    `resroot_c["offset"] = "1";`


    `resroot_c["date_label"] = "date_coulmn";`


    `resroot_c["start_date"] = "2025-08-11 00:00:00";`


    `resroot_c["end_date"] = "2025-08-20";`


    `Json::Value info_obj_c;`

    `info_obj_c["position"] = "ST";`

    `resroot_c["info"] = info_obj_c;`

    `Json::StreamWriterBuilder abuilder_c;`

    `std::string search_json_file = Json::writeString(abuilder_c, resroot_c);`

* 조회 출력 예시

`[`

  `{"key1": "value1", "key2": "value2"}, `

  `{"key1": "value3", "key2": "value4"}`

`]`



* 삭제
`    // make json file`

    `Json::Value resroot_d;`

    `resroot_d["tablename"] = "users";`

    `Json::Value info_obj_d;`

    `info_obj_d["position"] = "ST";`

    `resroot_d["info"] = info_obj_d;`

    `Json::StreamWriterBuilder abuilder_d;`

    `std::string remove_json_file = Json::writeString(abuilder_d, resroot_d);`

### 참고
- DBeaver로 테이블 조회
- 좌측 단의 Database Navigator 클릭 -> keycloak -> Database -> keycloak -> Schemas -> public -> Tables 접근하여 조회




