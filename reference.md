# Jeecg-Boot 高级开发参考

## 代码生成器使用

### Online代码生成步骤
1. 系统管理 → 代码生成 → 新增数据表
2. 配置表名、实体名、包路径
3. 配置字段属性（是否查询、表单类型、字典编码）
4. 生成代码 → 下载ZIP → 合并到项目

### 生成后自定义调整
- Entity：添加业务校验注解、自定义字段
- Service：覆盖默认方法，添加业务逻辑
- Controller：添加自定义接口（非CRUD）
- Vue页面：调整布局、添加自定义操作列

## 一对多（主子表）开发

### 后端结构
```java
// 主表Entity继承JeecgEntity
@Data
@TableName("tb_order")
public class Order extends JeecgEntity {
    private String orderNo;
    private String customerName;
}

// 子表Entity
@Data
@TableName("tb_order_item")
public class OrderItem implements Serializable {
    @TableId(type = IdType.ASSIGN_ID)
    private String id;
    private String orderId; // 关联主表
    private String productName;
    private Integer quantity;
}
```

### 前端主子表模式
```vue
<template>
  <a-card>
    <!-- 主表表单 -->
    <a-form ref="formRef" :model="formState">
      <a-form-item label="订单号" name="orderNo">
        <a-input v-model:value="formState.orderNo" />
      </a-form-item>
    </a-form>
    <!-- 子表列表 -->
    <a-table :columns="itemColumns" :dataSource="formState.items">
      <template #bodyCell="{ column, record, index }">
        <template v-if="column.dataIndex === 'action'">
          <a @click="removeItem(index)">删除</a>
        </template>
      </template>
    </a-table>
    <a-button @click="addItem">新增明细</a-button>
  </a-card>
</template>
```

## 字典使用

### 后端字典注解
```java
@Dict(dicCode = "status_type")  // 普通字典
private String status;

@Dict(dictTable = "sys_user", dicText = "realname", dicCode = "username") // 表字典
private String createBy;
```

### 前端字典组件
```vue
<!-- 下拉选择 -->
<j-dict-select-tag v-model:value="formState.status" dictCode="status_type" />

<!-- 搜索选择（大数据量） -->
<j-search-select-tag v-model:value="formState.userId" dict="sys_user,realname,id" />
```

## 文件上传

### 后端接口
```java
@PostMapping("/upload")
public Result<?> upload(HttpServletRequest request) {
    MultipartFile file = ((MultipartHttpServletRequest) request).getFile("file");
    String filePath = CommonUtils.upload(file, uploadpath);
    return Result.OK(filePath);
}
```

### 前端上传组件
```vue
<j-upload v-model:value="formState.filePath" :maxCount="1" />
<!-- 图片上传 -->
<j-image-upload v-model:value="formState.avatar" />
```

## 导入导出

### 后端Excel导出
```java
@GetMapping("/exportXls")
public ModelAndView exportXls(HttpServletRequest request, {Entity} entity) {
    return super.exportXls(request, entity, {Entity}.class, "导出文件名");
}

@PostMapping("/importExcel")
public Result<?> importExcel(HttpServletRequest request) {
    return super.importExcel(request, {Entity}.class);
}
```

### Entity中的Excel注解
```java
@Excel(name = "姓名", width = 15)
private String name;

@Excel(name = "性别", width = 10, dicCode = "sex")
private String sex;

@Excel(name = "生日", width = 20, format = "yyyy-MM-dd")
private Date birthday;
```

## 自定义查询

### QueryWrapper构建
```java
// Service中构建复杂查询
QueryWrapper<Entity> queryWrapper = new QueryWrapper<>();
queryWrapper.eq("status", 1)
            .like(StringUtils.isNotBlank(name), "name", name)
            .between("create_time", startDate, endDate)
            .orderByDesc("create_time");
Page<Entity> page = new Page<>(pageNo, pageSize);
IPage<Entity> result = mapper.selectPage(page, queryWrapper);
```

### 自定义SQL（Mapper XML）
```xml
<select id="selectByCondition" resultType="com.example.entity.Entity">
    SELECT t1.*, t2.name as dept_name
    FROM tb_table t1
    LEFT JOIN sys_depart t2 ON t1.dept_id = t2.id
    WHERE t1.del_flag = 0
    <if test="name != null and name != ''">
        AND t1.name LIKE CONCAT('%', #{name}, '%')
    </if>
    ORDER BY t1.create_time DESC
</select>
```

## 权限控制

### 数据权限
```java
// Controller方法上添加数据权限注解
@PermissionData(pageComponent = "business/order/OrderList")
@GetMapping("/list")
public Result<?> list() { ... }
```

### 按钮权限
```vue
<!-- 前端按钮权限控制 -->
<a-button v-auth="'order:add'" @click="handleAdd">新增</a-button>
<a-button v-auth="'order:edit'" @click="handleEdit">编辑</a-button>
<a-button v-auth="'order:delete'" @click="handleDelete">删除</a-button>
```

### 后端接口权限
```java
// 在菜单中配置按钮权限编码
// sys_permission表中 menu_type=2 的记录
// perms字段: "order:add", "order:edit", "order:delete"
```

## 消息通知和WebSocket

### 后端推送消息
```java
@Autowired
private ISysBaseAPI sysBaseAPI;

// 发送系统消息
sysBaseAPI.sendSysAnnouncement(
    fromUser, toUser, "消息标题", "消息内容", "2" // 2=消息
);
```

## 定时任务

### 后端定时任务
```java
@Component("sampleJob")
@Slf4j
public class SampleJob implements Job {
    @Override
    public void execute(JobExecutionContext context) {
        log.info("定时任务执行: {}", DateUtils.now());
        // 业务逻辑
    }
}
```
在系统管理 → 定时任务中配置：任务类名填 `sampleJob`

## 多租户

### 表结构要求
```sql
ALTER TABLE tb_table ADD COLUMN tenant_id INT DEFAULT 0 COMMENT '租户ID';
```

### Entity配置
```java
@TableField(fill = FieldFill.INSERT)
private Integer tenantId;
```

## 常用工具类

| 类名 | 用途 |
|------|------|
| `Result<T>` | 统一响应封装 |
| `QueryGenerator` | 自动查询条件生成器 |
| `ConvertUtils` | 类型转换工具 |
| `oConvertUtils` | 字符串/集合判空工具 |
| `JwtUtil` | JWT Token工具 |
| `RedisUtil` | Redis缓存工具 |
| `CommonUtils` | 文件上传等通用工具 |
| `DateUtils` | 日期格式化工具 |
