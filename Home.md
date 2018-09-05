## zhihu user Rest API v1
### 查询知乎用户属性接口
-----------

### 1. 查询指定项目属性

#### 接口功能

> 获取知乎用户的对应信息

>  POST [/api/v1/user/]()


#### 请求参数

|参 数| 必 选 (Required)  | 类 型 |  说 明  |默认值  |
|:----- |:-------|:-----|----- |----|
|token|true|string|Authentication token bearing;Present your token in your request's Authorization header ||
|url_token |false |string|请求的指定url_token ||
|user_name|false|string|user name||
|total_limit |false |int |返回所有的条目数限制|99999|
|sortby|false|string|以哪个字段来排序|voteup_count|
|order|false|string|排序顺序 (asc;  desc)|desc|
|page|false|int|指定第几页|1|
|per_page|false|int|每页记录数|15|
|gender|false|int|指定性别(1:male;0:female)| |
|||||-|


#### 返回字段

|返回字段|字段类型|说明 |
|:----- |:------|:----------------------------- |
|status | int |返回结果状态。0：正常；1：错误。 |
|update_time| date | 更新日期时间 |
|url_token | string | url_token |
|result | list |返回结果数据|
|voteup_count| int | 获得的赞数量|
|thanked_count| int | 获得的感谢数量|

#### 接口示例

> curl -H "Authorization: token OAUTH-TOKEN"    -d '{"token":"xxx", "url_token": "mikolaj"}'  [http://localhost.com/api/v1/user/]()

Response Example:

```json
{
"status": 0,
"url_token": "mikolaj",
"user_name": "dennis",
"total": 1,
"total_limit": 99999,
"sortby": "voteup_count",
"order": "desc",
"page": 1,
"per_page": 15,

"result": [{
		"url_token": "mikolaj",
		"user_name":"xx",
		"gender": 1,
		"voteup_count": 1000,
                "thanked_count": 10,
		"follower_count": 100,
		"following_count": 99,
		"answer_count": 10,
		"educations": "xxx",
		"business": "xxx",
		"employment": "xxx",
		"locations": "xx",	
		"update_time": "2018-06-14"
	}]
}
```

