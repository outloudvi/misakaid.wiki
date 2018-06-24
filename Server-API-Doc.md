## /get
### /get/peer/new - 新增 peer</h3>
* 参数：
  * c （可选）: 备注
* 返回：JSON
```
uuid: peer 的 UUID
enable: true（永远为真）
ip: 请求发送者 IP
comment: 备注（即输入的 c 参数）
createTime: 创建时间
lastQueryTime: 最后一次请求的时间
```

### /get/peer/destroy/:id - 删除 peer
删除 peer 时，服务端会验证请求的来源 IP 。如果 IP 与新增 peer 时的记录不同，则会返回 403。
* 参数：
  * id（必选）: peer 的 UUID
* 返回：
  * 成功：HTTP 200
  * 未找到 UUID：HTTP 404
  * 验证身份失败：HTTP 403

### /get/event/new/:via/to/:dest - 新增事件
* 参数：
  * via: 源用户 UUID
  * dest: 目标用户 UUID
  * c （可选）: 备注
* 返回：JSON
```
uuid: 事件的 UUID
via: 源用户 UUID>
dest: 目标用户 UUID
content: 内容>
createTime: 创建时间
read: 是否已读（这种情况下是 false）
```