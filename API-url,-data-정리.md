1차 공유
--------------------------------

```
card : 
       -view: [get {
	 url: /cards
	}]
       - create: [post {
	   url : /cards/{columnId}
	   data : { 
		"id": 1,
		"tilte": "titleSample",
		"contents": "contentsSample",
		"status": "TODO",
		"createdTime": "2021-04-08 14:12", 
		"columnId": 1
		}
	}]
       - update: [put {
	   url: /cards/{id}	
	}]	
       - delete: [delete {
	   url: /cards/{id}
	}]
       - move: [put {
	   url: /cards/{id}/move/{columnId}
	}]

history:
        -view: [get{
	   url: /historys
	}]
```

2차공유
--------------------------
```
* {columnId (1 = Todo, 2 = Doing, 3 = Done)}

card 

1. view : /card/{columnId} 
         columnId 별로 get사용. 
        ex) GET localhost:8080/card/2
=> 
[
    {
        "id": 20,
        "title": "updateTitles",
        "contents": "updatecontents",
        "columnId": 2
    },
    {
        "id": 54,
        "title": "newCard",
        "contents": "newContents",
        "columnId": 2
    }
]

2. create : /card/{columnId}
         columnId 별로 card 생성
        ex) POST localhost:8080/card/2 , BODY {title: test, contents: test}
=>
{
    "id": 57,
    "title": "test",
    "contents": "test",
    "columnId": 2
}
(id 자동생성)

3. update : /card/{id}
         create와 마찬가지로 BODY는 title과 contents로만 구성
         Id가 card의 기본키이므로 id별로 수정, 삭제, 이동
        ex) PUT localhost:8080/card/57, BODY {title: updatetitle, contents: updatecontents}
=>
{
    "id": 57,
    "title": "updatetitle",
    "contents": "updatecontents",
    "columnId": 2
}         

4. delete : /card/{id}
         ex) DELETE localhost:8080/card/57

5. move : /card/{id}/move/{columnId}/{index}
        Id로 card 지정후 columnId 로 이동, 
        그 column 의 몇번 째로 이동하는 지 index로 받는다.
        ex) PUT localhost:8080/card/54/move/3/2 
         (54번 카드의 columnId를 3으로 변경, 두번째 위치로 삽입한다.)
=>
{
    "id": 54,
    "title": "newCard",
    "contents": "newContents",
    "columnId": 3,
    "flag": 15.0
}
기존의 flag 가 10.0 20.0 30.0 순으로 정렬되어 있는 상태에서 두번째로 이동시키려면 flag 값을 15.0 으로 설정해준다.
=> 10.0 15.0 20.0 30.0  순으로 15.0이 삽입되었다.

history 

1. view : /hitory
         ex) localhost:8080/history
=>
[
    {
        "id": 1,
        "action": "UPDATE",
        "title": "titletitle",
        "fromColumnId": 1,
        "toColumnId": null
    },
    {
        "id": 2,
        "action": "ADD",
        "title": "titletitle",
        "fromColumnId": 2,
        "toColumnId": null
    },
    {
        "id": 3,
        "action": "REMOVE",
        "title": "titletitle",
        "fromColumnId": 2,
        "toColumnId": null
    },
    {
        "id": 4,
        "action": "MOVE",
        "title": "newCard",
        "fromColumnId": 3,
        "toColumnId": 2
    }
]
(id 자동생성) 

```	
* history에 createdTime 컬럼 추가 완료
```	
[
    {
        "id": 1,
        "action": "ADD",
        "title": "test",
        "fromColumnId": 3,
        "toColumnId": null,
        "createdTime": "2021-04-09 15:10"
    }
]
```	

data 구조 변경(2021-04-15)
```
{
    "cards": [
        {
            "id": 1,
            "title": "test",
            "contents": "test",
            "columnId": 2,
            "createdTime": "2021-04-15 17:18",
            "flag": 10.0
        }
    ]
}

===================================
{
    "history": [
        {
            "id": 1,
            "action": "ADD",
            "title": "test",
            "fromColumnId": 2,
            "toColumnId": 0,
            "createdTime": "2021-04-15 17:18"
        }
    ]
}

```