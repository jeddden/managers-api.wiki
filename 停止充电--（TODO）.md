> ## 停止充电：

#### 接口地址 :

```http
/machine/stopCharge
```

## 提交参数说明 :

| 参数项    | 类型 | 说明               |
| :-------- | ---- | ------------------ |
| deviceCode| String | 设备号 。（必须） |
| port| number | 设备端口号（必须） |


## 请求方式 :

POST

### 请求时发送的数据结构 :

```json
{
	"deviceCode":"YK0001",
        "port":"0"
}

```

------

## 返回参数说明:

正常参数返回

| 参数项 | 类型       | 说明                     |
| ------ | ---------- | ------------------------ |
| message| String     | 消息通知，报告异常的原因 |
| status| String     | 状态码 正常返回状态：200|
| data| String     | 返回接口数据        |






```json
成功时返回：
{
    "status": 200,
    "message": "请求成功",
    "data": "开门成功"
}

```

## 失败时返回 :

```json
{
    "status": 500,
    "message": "Password error",
    "data": null   
}
```