## Table description

```json
{
  "Table": {
    "AttributeDefinitions": [
      {
        "AttributeName": "id",
        "AttributeType": "S"
      },
      {
        "AttributeName": "name",
        "AttributeType": "S"
      }
    ],
    "TableName": "B1imeTable",
    "KeySchema": [
      {
        "AttributeName": "id",
        "KeyType": "HASH"
      },
      {
        "AttributeName": "name",
        "KeyType": "RANGE"
      }
    ],
    "TableStatus": "ACTIVE",
    "CreationDateTime": 1539928838.415,
    "ProvisionedThroughput": {
      "LastIncreaseDateTime": 0.0,
      "LastDecreaseDateTime": 0.0,
      "NumberOfDecreasesToday": 0,
      "ReadCapacityUnits": 1,
      "WriteCapacityUnits": 1
    },
    "TableSizeBytes": 0,
    "ItemCount": 0,
    "TableArn": "arn:aws:dynamodb:ddblocal:000000000000:table/B1imeTable"
  }
}

```

## Data entities

### User

유저의 경우에는 `모든 유저 조회` 기능이 불필요하므로 소셜로그인 시 넘어오는 `user_id` 를 그대로 hash key 에 저장.  
Range Key 에는 `name` 이랑 `id` 를 `slugify` 해서 저장.

별도로 다른 필드는 필요 없음.

### Room

방의 경우에는 `모든 방 조회` 뿐만 아니라 특정 방 조회, 범위 조회 등 다양한 쿼리 옵션이 필요함. 따라서,

- Hash key 같은 경우 `ROOM` 으로 통일. 전체 조회를 위해서
- Range key 같은 경우 `timestamp-name` 형식으로 저장. 이름에 의한 검색도 가능하고 시간에 따른 정렬도 가능.

별도로 필요한 필드에는,

- 방 이름
- 방장(만든사람) (user id 를 적으면 될 듯)
- 약속 시작 시간
- 장소
- 현재 참여인원
- 최대 참여인원
- 배경색
- 참여자들 (JSON object 로 user object 를 넣을까 생각중) (추가로 위치 정보까지?)

JSON 형식으로 나타내면,

```json
{
  "id": "ROOM",
  "name": "12637788-미니프로젝트-3팀",
  "title": "미니프로젝트 3팀",
  "owner": "123781378979",
  "startTime": "12637788",
  "place": "공덕 서울창업허브",
  "currentPeople": "3",
  "maxPeople": "6",
  "color": "FFFF00",
  "participants": [
    {
      "id": "123781378979",
      "name": "최병규"
    },
    {
      "id": "1174989898324",
      "name": "이동현"
    }
  ]
}
```
