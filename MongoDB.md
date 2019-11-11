# 更新
## 批量修改字段
```sql
db.getCollection('overtime.dayoff.pay').find().forEach(
    function(elem) {
        db.overtime.dayoff.pay.update({_id:elem._id}, {$set:{day:elem.created_time}});
    }
);
```