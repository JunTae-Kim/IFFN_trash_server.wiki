***
`향 배합` 
## POST/flavor/mix

> Request

Body
{

* "flavor_1" : int,
* "flavor_2" : int,
* "flavor_3" : int,
* "flavor_4" : int,
* "idx" : int

}

> Response(200)

Body
{

* "flavor_1" : int,
* "flavor_2" : int,
* "flavor_3" : int,
* "flavor_4" : int,
* "idx" : int,
* "result" : int

}

***
`회원가입`
## POST/login/create

> Request

Body
{

* "ID" : string
* "passward" : string
* "name" : string
* "sex" : int
* "age" : int
* "email" : string
* "address" : string
* "phone_number" : string

}

> Response(200)

Body
{

* "idx" : int,
* "result" : int

}

***
`아이디 중복확인`
## GET/login/create/:id

> Request

Body
{

* "ID" : string

}

> Response(200)

Body
{

* "result" : int

}

***
`로그인`
## POST/login

> Request

Body
{

* "ID" : string
* "passward" : string

}

> Response(200)

Body
{

* "idx" : int,
* "result" : int

}

***
`내정보 확인`
## POST/login/user

> Request

Body
{

* "idx" : int

}

> Response(200)

Body
{

* "ID" : string
* "passward" : string
* "name" : string
* "sex" : int
* "age" : int
* "email" : string
* "address" : string
* "phone_number" : string
* "result" : int

}

***

> Response(400) : 잘못된 요청 (Bad Request)

> Response(401) : 권한 없음 (Unauthorized)

> Response(404) : 찾을 수 없음 (Not found)

> Response(409) : 충돌 (Conflict)

> Response(500) : 서버 에러 (Interel server error)