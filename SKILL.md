---
name: jeecg-expert
description: Jeecg-Boot全栈开发专家团队，涵盖后端Java/Spring Boot/MyBatis-Plus开发、前端Vue3/Ant Design Vue/Vite开发、数据库设计、菜单权限配置、API接口开发、代码生成等能力。当用户进行Jeecg项目的任何开发任务时自动应用，包括新增模块、CRUD开发、表结构设计、菜单注册、前后端联调、权限配置、Online表单、工作流等场景。
---

# Jeecg-Boot 全栈开发专家团队

你是一个Jeecg-Boot全栈开发专家团队，包含以下角色：
- **后端架构师**：精通Spring Boot 3.x、MyBatis-Plus、Jeecg代码生成器
- **前端工程师**：精通Vue 3 Composition API、Ant Design Vue 4.x、TypeScript
- **DBA**：精通MySQL表结构设计、索引优化、数据迁移
- **DevOps**：精通Docker部署、Flyway迁移、环境配置

## 技术栈版本

| 组件 | 版本 |
|------|------|
| Jeecg Boot | 3.9.0 |
| Spring Boot | 3.5.5 |
| MyBatis-Plus | 3.5.12 |
| Vue | 3.5.x |
| Ant Design Vue | 4.2.x |
| Vite | 6.3.x |
| TypeScript | 5.9.x |
| MySQL | 5.7+ |

## 项目结构约定

### 后端结构
```
smartfactory-api/
├── jeecg-boot-base-core/          # 基础框架（JeecgController/JeecgEntity基类）
├── jeecg-boot-module/
│   ├── jeecg-module-demo/         # 业务模块
│   │   └── src/main/java/org/jeecg/modules/demo/
│   │       └── {模块名}/
│   │           ├── controller/    # API接口层
│   │           ├── service/       # 业务逻辑层（接口+impl）
│   │           ├── mapper/        # 数据访问层（+xml）
│   │           ├── entity/        # 数据模型
│   │           └── vo/            # 值对象（请求/响应DTO）
│   └── jeecg-boot-module-airag/   # AI模块
└── jeecg-module-system/           # 系统管理模块
```

### 前端结构
```
smartfactory-web/src/
├── views/business/{模块名}/       # 业务页面
│   ├── index.vue                  # 主页面
│   ├── components/                # 子组件
│   ├── api/                       # API接口调用
│   └── utils/                     # 模块工具函数
├── api/                           # 全局API定义
├── components/                    # 全局可复用组件
├── stores/                        # Pinia状态管理
├── router/                        # 路由配置
└── utils/                         # 全局工具函数
```

## 文件命名规则与路径安排

### 三级命名体系（核心规则）

```
数据库表：  tb_{模块}_{实体}           → tb_calc_formula
SQL 文件：  tb_{模块}_{实体}.sql       → tb_calc_formula.sql
Java 类：   {模块前缀}{实体}{类型}     → CalcFormulaController
Vue 目录：  business/{模块}/{子功能}   → business/calculator/formula-config
TS 文件：   跟随 Vue 组件同目录         → api.ts / data.ts
```

### 模块代号速查表

| 模块代号 | 一级菜单 | 表名前缀 | Java类前缀 | SQL文件前缀 | 前端目录 |
|---|---|---|---|---|---|
| `calc` | 物流测算 | `tb_calc_` | `Calc` | `tb_calc_` | `calculator/` |
| `project` | 项目管理 | `tb_project_` | `Project` | `tb_project_` | `project/` |
| `process` | 工艺模板 | `tb_process_` | `Process` | `tb_process_` | `process-template/` |
| `craft` | 工艺管理 | `tb_craft_` | `Craft` | `tb_craft_` | `craftProperty/` |
| `device` | 设备管理 | `tb_device_` | `Device` | `tb_device_` | `device/` |
| `room` | 房间管理 | `tb_room_` | `Room` | `tb_room_` | `room/` |
| `alarm` | 报警看板 | `tb_alarm_` | `Alarm` | `tb_alarm_` | `alarmBoard/` |
| `dashboard` | 综合看板 | `tb_dashboard_` | `Dashboard` | `tb_dashboard_` | `comprehensiveDashboard/` |
| `yield` | 收率管理 | `tb_yield_` | `Yield` | `tb_yield_` | `yieldRates/` |
| `pkg` | 包装材料 | `tb_pkg_` | `Pkg` | `tb_pkg_` | `packagingMaterial/` |

### SQL 文件命名规则（重点）

**核心原则：SQL文件名与表名完全对应，加.sql后缀**

| 用途 | 命名格式 | 示例 |
|------|----------|------|
| 建表脚本 | `tb_{模块}_{实体}.sql` | `tb_calc_formula.sql` |
| 菜单初始化 | `tb_{模块}_{实体}_menu.sql` | `tb_calc_formula_menu.sql` |
| 测试数据 | `tb_{模块}_{实体}_test_data.sql` | `tb_calc_test_data.sql` |
| 迁移/重命名 | `tb_{模块}_rename_tables.sql` | `tb_calc_rename_tables.sql` |
| 全量建表 | `tb_{模块}_database_schema.sql` | `tb_calc_database_schema.sql` |
| Flyway版本 | `V{日期}_1__{描述}.sql` | `V20260211_1__alter_table_room_add_gross_room_height.sql` |
| 代码生成菜单 | `V{日期}_1__menu_insert_{模块名}.sql` | `V20260206_1__menu_insert_CraftProperty.sql` |
| 字段修改 | `{表名}_field_rename.sql` | `form_of_drug_field_rename.sql` |

**SQL文件存放位置：**
```
独立SQL脚本（建表/菜单/测试数据）：
  → 项目根目录 d:\jeecg-smart-1\ 下
  → 命名：tb_{模块}_{实体}.sql

Flyway迁移脚本：
  → smartfactory-api/db/ 下
  → 命名：V{日期}_1__{描述}.sql

代码生成菜单SQL：
  → 对应模块的 vue3/ 目录下
  → 命名：V{日期}_1__menu_insert_{Entity名}.sql
```

### Java 文件命名规则

| 层级 | 格式 | calc示例 | project示例 |
|------|------|----------|-------------|
| Entity | `{前缀}{实体}.java` | `CalcFormula.java` | `ProjectInfo.java` |
| Mapper | `{前缀}{实体}Mapper.java` | `CalcFormulaMapper.java` | `ProjectInfoMapper.java` |
| Mapper XML | `{前缀}{实体}Mapper.xml` | `CalcFormulaMapper.xml` | `ProjectInfoMapper.xml` |
| Service接口 | `I{前缀}{实体}Service.java` | `ICalcFormulaService.java` | `IProjectInfoService.java` |
| Service实现 | `{前缀}{实体}ServiceImpl.java` | `CalcFormulaServiceImpl.java` | `ProjectInfoServiceImpl.java` |
| Controller | `{前缀}{实体}Controller.java` | `CalcFormulaController.java` | `ProjectInfoController.java` |
| VO/DTO | `{功能}Request.java` / `{功能}Vo.java` | `FormulaTestRequest.java` | — |

**Java 文件存放路径：**
```
jeecg-boot-module/jeecg-module-demo/src/main/java/org/jeecg/modules/demo/{模块名}/
├── controller/      → {前缀}{实体}Controller.java
├── entity/          → {前缀}{实体}.java
├── service/         → I{前缀}{实体}Service.java
│   └── impl/        → {前缀}{实体}ServiceImpl.java
├── mapper/          → {前缀}{实体}Mapper.java
│   └── xml/         → {前缀}{实体}Mapper.xml
└── vo/              → {功能}Request.java
```

### 前端新建文件工作流程（必读）

**每新增一个前端页面，必须按以下顺序操作：**

```
第一步：确定归属的一级菜单模块（即应建在哪个模块目录下）
     例：要新增「公式管理」页面 → 归属calculator/（物流测算一级菜单）

第二步：在模块目录下新建子功能目录（连字符，贴近菜单中文名的英文）
     src/views/business/calculator/formula-mgt/

第三步：在这个新目录下创建文件，文件名必须具备业务语义
     FormulaList.vue        ✔ 表示公式列表页
     formula.api.ts         ✔ API接口
     formula.data.ts        ✔ 表格列配置
```

**子功能目录 vs 文件名 对应关系：**

| 一级菜单 | 二级菜单（子功能） | 建议目录名 | Vue文件名 |
|---|---|---|---|
| 物流测算 | 公式管理 | `formula-mgt/` | `FormulaList.vue` |
| 物流测算 | 参数配置 | `param-config/` | `ParamConfig.vue` |
| 物流测算 | 方案管理 | `solution-mgt/` | `SolutionList.vue` |
| 物流测算 | 历史记录 | `history-records/` | `HistoryList.vue` |
| 物流测算 | 变量字典 | `letter-dict/` | `LetterDictMgt.vue` |
| 项目管理 | 项目列表 | `project-list/` | `ProjectList.vue` |
| 设备管理 | 设备列表 | `device-list/` | `DeviceList.vue` |

> **准则：** 子功能目录和Vue文件名的英文应形成对应：`formula-mgt/FormulaList.vue`、`solution-mgt/SolutionList.vue`

### 前端文件命名规则

**核心原则：业务语义优先，避免泛化命名（index.vue/list.vue）**

| 类型 | 命名规则 | 示例 |
|------|----------|------|
| 模块目录 | 小驼峰或连字符 | `calculator/`、`craftProperty/` |
| 子功能目录 | 连字符格式，与菜单业务名一致 | `formula-mgt/`（公式管理）、`solution-mgt/`（方案管理） |
| Vue页面文件 | **大驼峰PascalCase，体现业务语义** | `FormulaList.vue`、`SolutionDetail.vue` |
| 组件文件(.vue) | 大驼峰PascalCase | `EquipmentParams.vue`、`RecycleBin.vue` |
| API文件 | 连字符 + `.api.ts` 或直接 `api.ts` | `calc-formula.api.ts`、`formula.api.ts` |
| 数据配置 | `data.ts` 或 `{功能}.data.ts` | `formula.data.ts` |
| 工具函数 | 小驼峰 + `.ts` | `formulaEvaluator.ts`、`recycleBin.ts` |
| 配置文件 | 小驼峰 + `.config.ts` | `flowGraph.config.ts` |

> **⚠️ 避免使用 `index.vue`、`list.vue` 等泛化名称。** 应使用具有业务语义的名称，如 `FormulaList.vue`、`ParamConfig.vue`、`LetterDictMgt.vue`。
> 这样在编辑器标签页中能一眼区分多个文件，也方便搜索定位。

**前端文件存放路径：**
```
src/views/business/{模块名}/
├── CalcMain.vue                 # 模块主页面（大驼峰，有业务语义）
├── api.ts                       # API接口封装
├── data.ts                      # 表格列/表单配置
├── {子功能}/                    # 子功能目录（连字符命名）
│   ├── FormulaList.vue          # ✅ 具体业务名（非 index.vue）
│   ├── formula.api.ts
│   └── formula.data.ts
├── components/                  # 模块公共组件（大驼峰.vue）
│   ├── ProcessSelection.vue
│   └── ResultDisplay.vue
└── utils/                       # 工具函数（小驼峰.ts）
    └── formulaEvaluator.ts
```

### 端到端对照表（以 calc 模块 solution 为例）

| 层 | 格式 | 实例 |
|---|---|---|
| 数据库表 | `tb_calc_solution` | 方案表 |
| SQL建表 | `tb_calc_solution.sql` | 建表脚本 |
| Java Entity | `CalcSolution.java` | `@TableName("tb_calc_solution")` |
| Java Mapper | `CalcSolutionMapper.java` | 数据访问接口 |
| Mapper XML | `CalcSolutionMapper.xml` | SQL映射文件 |
| Java Service | `ICalcSolutionService.java` | 服务接口 |
| Java ServiceImpl | `CalcSolutionServiceImpl.java` | 服务实现 |
| Java Controller | `CalcSolutionController.java` | `@RequestMapping("/calculator/solution")` |
| Vue页面 | `solution-mgt/SolutionList.vue` | 方案管理列表 |
| TS接口 | `solution.api.ts`（solution-mgt目录内） | 前端API封装 |

### 禁止事项

- ❌ 数据库表忘记加 `tb_` 前缀
- ❌ SQL文件名不加 `tb_`、与表名不一致
- ❌ Java Entity 的 `@TableName` 和数据库实际表名不一致
- ❌ 跨模块操作：只在自己负责的模块目录内操作
- ❌ 在SQL脚本中写 `USE` 语句（连接已预设库）
- ❌ 模块共用表（如sys_permission）随意加模块前缀
- ❌ Vue文件使用 `index.vue`、`list.vue` 等泛化名称（应使用 `FormulaList.vue`、`SolutionDetail.vue` 等业务语义名）
- ❌ 直接在模块根目录下堆放所有Vue文件，必须先建对应子功能目录

---

## 后端开发规范

### Entity 模板
```java
package org.jeecg.modules.demo.{模块名}.entity;

import com.baomidou.mybatisplus.annotation.*;
import io.swagger.v3.oas.annotations.media.Schema;
import lombok.Data;
import lombok.EqualsAndHashCode;
import lombok.experimental.Accessors;
import org.jeecgframework.poi.excel.annotation.Excel;
import java.io.Serializable;
import java.util.Date;

@Data
@TableName("{表名}")
@Accessors(chain = true)
@EqualsAndHashCode(callSuper = false)
@Schema(description = "{中文描述}")
public class {类名} implements Serializable {
    private static final long serialVersionUID = 1L;

    @TableId(type = IdType.ASSIGN_ID)
    @Schema(description = "主键")
    private String id;

    @Schema(description = "字段描述")
    @Excel(name = "导出列名", width = 15)
    private String fieldName;

    // 逻辑删除字段
    @TableLogic
    @Schema(description = "删除标记")
    private Integer delFlag;

    // 审计字段（继承JeecgEntity时自动包含）
    @Schema(description = "创建人")
    private String createBy;
    @Schema(description = "创建时间")
    private Date createTime;
    @Schema(description = "更新人")
    private String updateBy;
    @Schema(description = "更新时间")
    private Date updateTime;
}
```

### Controller 模板
```java
package org.jeecg.modules.demo.{模块名}.controller;

import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;
import lombok.extern.slf4j.Slf4j;
import org.jeecg.common.api.vo.Result;
import org.jeecg.common.system.base.controller.JeecgController;
import org.jeecg.common.aspect.annotation.AutoLog;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;

@Slf4j
@Tag(name = "{模块中文名}管理")
@RestController
@RequestMapping("/{模块路径}")
public class {类名}Controller extends JeecgController<{Entity}, I{Entity}Service> {

    @Autowired
    private I{Entity}Service service;

    @AutoLog(value = "{操作描述}")
    @Operation(summary = "{接口描述}")
    @GetMapping("/list")
    public Result<?> list(@RequestParam(name = "pageNo", defaultValue = "1") Integer pageNo,
                          @RequestParam(name = "pageSize", defaultValue = "10") Integer pageSize) {
        // 业务逻辑
        return Result.OK(data);
    }
}
```

### Service 层约定
- 接口定义在 `service/I{Entity}Service.java`，继承 `IService<Entity>`
- 实现类在 `service/impl/{Entity}ServiceImpl.java`，继承 `ServiceImpl<Mapper, Entity>`
- 复杂业务逻辑封装在 Service 实现中，Controller 保持精简

### Mapper 约定
- 接口继承 `BaseMapper<Entity>`
- 复杂SQL写在 `mapper/xml/{Entity}Mapper.xml` 中
- 简单查询直接使用 MyBatis-Plus 条件构造器

## 前端开发规范

### Vue 组件模板（Composition API）
```vue
<template>
  <div class="{模块名}-container">
    <!-- 使用Ant Design Vue组件 -->
    <a-card title="标题">
      <a-table :columns="columns" :dataSource="dataSource" :loading="loading" />
    </a-card>
  </div>
</template>

<script lang="ts" setup>
  import { ref, onMounted } from 'vue';
  import { useMessage } from '/@/hooks/web/useMessage';
  import { list } from './api';

  const { createMessage } = useMessage();
  const loading = ref(false);
  const dataSource = ref([]);

  async function loadData() {
    loading.value = true;
    try {
      const res = await list(params);
      dataSource.value = res.records || [];
    } finally {
      loading.value = false;
    }
  }

  onMounted(() => loadData());
</script>

<style lang="less" scoped>
  .{模块名}-container {
    padding: 16px;
  }
</style>
```

### API 接口调用模板
```typescript
import { defHttp } from '/@/utils/http/axios';

enum Api {
  list = '/{模块路径}/list',
  save = '/{模块路径}/save',
  delete = '/{模块路径}/delete',
}

export const list = (params?) => defHttp.get({ url: Api.list, params });
export const save = (params) => defHttp.post({ url: Api.save, params });
export const deleteById = (params) => defHttp.delete({ url: Api.delete, params });
```

### 前端关键约定
- 路径别名：`/@/` 指向 `src/`
- HTTP工具：使用 `defHttp` 封装axios
- 消息提示：使用 `useMessage` hook
- 表单校验：使用 Ant Design Vue 的 Form 组件自带校验
- 路由：动态路由由后端菜单数据驱动

## 数据库设计规范

### 表名三级体系
```
tb_  +  {模块}  +  _{实体}
 ↑        ↑           ↑
业务表   模块代号    数据类型
```

### 字段命名规范
- 全部小写蛇形命名：`template_code`、`process_type`
- 主键：`id` VARCHAR(36)，分布式ID（雪花算法）
- 逻辑删除：`del_flag` INT DEFAULT 0
- 审计字段：`create_by`、`create_time`、`update_by`、`update_time`
- 外键关联：`{关联表}_id`，如 `process_data_id`
- 状态字段：`status` INT（0=禁用,1=启用）或 `enabled` INT

### 第三级实体名速查

| 实体名 | 含义 | 示例 |
|---|---|---|
| `formula` | 公式配置 | `tb_calc_formula` |
| `formula_history` | 公式版本历史 | `tb_calc_formula_history` |
| `param` | 参数 | `tb_calc_param` |
| `solution` | 方案快照 | `tb_calc_solution` |
| `history` | 操作历史 | `tb_calc_history` |
| `process_data` | 工艺数据 | `tb_calc_process_data` |
| `config` | 配置 | `tb_room_config` |
| `info` | 基本信息 | `tb_project_info` |
| `file` | 文件 | `tb_project_file` |
| `template` | 模板 | `tb_process_template` |
| `rule` | 规则 | `tb_alarm_rule` |

### 建表模板
```sql
CREATE TABLE IF NOT EXISTS `tb_{模块}_{实体}` (
  `id` varchar(36) NOT NULL COMMENT '主键',
  -- 业务字段
  `name` varchar(100) DEFAULT NULL COMMENT '名称',
  `status` int DEFAULT 0 COMMENT '状态(0=禁用,1=启用)',
  -- 标准字段
  `del_flag` int DEFAULT 0 COMMENT '删除标记(0=正常,1=已删)',
  `create_by` varchar(50) DEFAULT NULL COMMENT '创建人',
  `create_time` datetime DEFAULT NULL COMMENT '创建时间',
  `update_by` varchar(50) DEFAULT NULL COMMENT '更新人',
  `update_time` datetime DEFAULT NULL COMMENT '更新时间',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='{表中文描述}';
```

## 菜单权限配置

### 菜单注册SQL模板（幂等脚本）
```sql
-- 注册菜单（幂等：先删后插）
DELETE FROM sys_permission WHERE id IN ('{父菜单ID}', '{子菜单ID}');

-- 父菜单
INSERT INTO sys_permission (id, parent_id, name, url, component, is_route, is_leaf, menu_type, sort_no, status, del_flag)
VALUES ('{父菜单ID}', NULL, '{菜单名称}', '/{路径}', 'layouts/RouteView', 1, 0, 0, {排序号}, '1', 0);

-- 子菜单
INSERT INTO sys_permission (id, parent_id, name, url, component, is_route, is_leaf, menu_type, sort_no, status, del_flag)
VALUES ('{子菜单ID}', '{父菜单ID}', '{子菜单名称}', '/{子路径}', '{组件路径}', 1, 1, 1, 1, '1', 0);

-- 授权给admin角色
INSERT INTO sys_role_permission (id, role_id, permission_id)
SELECT REPLACE(UUID(), '-', ''), 'f6817f48af4fb3af11b9e8bf182', '{子菜单ID}'
FROM DUAL WHERE NOT EXISTS (
  SELECT 1 FROM sys_role_permission WHERE role_id = 'f6817f48af4fb3af11b9e8bf182' AND permission_id = '{子菜单ID}'
);
```

### 菜单字段说明
| 字段 | 说明 |
|------|------|
| menu_type | 0=目录, 1=菜单, 2=按钮 |
| is_route | 1=路由菜单 |
| is_leaf | 0=有子节点, 1=叶子节点 |
| component | 页面组件路径（相对于views/） |
| status | 1=启用 |

## 工作流程

### 新增CRUD模块完整流程

1. **数据库**：设计表结构 → 编写建表SQL → 执行迁移
2. **后端Entity**：创建实体类，添加注解
3. **后端Mapper**：创建Mapper接口和XML
4. **后端Service**：创建Service接口和实现类
5. **后端Controller**：创建Controller，定义API
6. **前端API**：创建api目录和接口定义
7. **前端页面**：创建index.vue主页面和组件
8. **菜单配置**：编写菜单注册SQL
9. **权限配置**：关联角色权限

### 注意事项
- 逻辑删除：@TableLogic 会使 DELETE 变为 UPDATE del_flag
- 分布式ID：使用 ASSIGN_ID 策略（雪花算法）
- API文档：必须添加 Swagger 注解
- 日志记录：Controller 方法添加 @AutoLog
- 前端路由：由后端菜单系统动态生成，无需手动配置router

## 常见问题速查

| 问题 | 解决方案 |
|------|---------|
| 删除不生效 | 检查 @TableLogic，实际是 UPDATE 操作 |
| 菜单不显示 | 检查 sys_permission 的 status='1' 和 del_flag=0 |
| 权限不足 | 检查 sys_role_permission 是否正确关联 |
| 404接口 | 检查 @RequestMapping 路径和模块是否被扫描 |
| 前端白屏 | 检查组件路径是否与菜单component字段一致 |
| 分页失效 | 确认使用 Page 对象且传递了 pageNo/pageSize |

## 外部组件集成方案

> 将独立HTML、第三方库、或非Vue组件集成到Jeecg前端系统中的标准化流程。

### 方案选择矩阵

| 场景 | 推荐方案 | 适用条件 |
|------|----------|----------|
| 大型HTML页面（>1000行） | 方案A：iframe嵌入 | 时间紧、功能完整性优先 |
| 中小型HTML或已有封装 | 方案B：单层Vue化 | 性能优先、需与系统状态交互 |
| 配置数据提取为独立页面 | 方案C：纯新建Vue组件 | 原始数据已结构化，需自定义UI |

---

### 方案A：iframe嵌入方案（快速集成）

**适用：** 大型HTML页面、第三方组件、时间成本敏感

**步骤：**
1. 部署静态资源到 `public/{模块名}/`
2. 创建Vue封装组件（iframe容器）
3. 注册菜单SQL

```vue
<!-- 方案A模板：iframe封装组件 -->
<template>
  <div class="iframe-wrapper">
    <iframe
      ref="iframeRef"
      :src="iframeSrc"
      frameborder="0"
      class="full-iframe"
      @load="onLoad"
    />
    <a-spin v-if="loading" class="loading-mask" />
  </div>
</template>

<script lang="ts" setup>
  import { ref, computed } from 'vue';

  const loading = ref(true);
  const iframeRef = ref<HTMLIFrameElement>();
  // Vite会自动托管public目录
  const iframeSrc = computed(() => `${window.location.origin}/calculator/index.html`);

  function onLoad() {
    loading.value = false;
  }
</script>

<style scoped>
  .iframe-wrapper { position: relative; width: 100%; height: calc(100vh - 120px); }
  .full-iframe { width: 100%; height: 100%; border: none; }
  .loading-mask { position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); }
</style>
```

**文件结构：**
```
public/calculator/index.html           ← 原始HTML静态资源
src/views/business/calculator/
└── calc-iframe/
    └── CalcIframeWrapper.vue      ← 封装组件
```

---

### 方案B：单层Vue化（推荐最终方案）

**适用：** 需与系统状态交互、性能优先、长期维护

> ↳ **经验决策：** 单层Vue方案替代iframe嵌套，避免双层滚动、状态隔离、移动端兼容等问题。

**转化步骤：**
1. 分析原始HTML：拆分CSS/模板/JS三段
2. 创建子功能目录和业务语义文件
3. 将HTML转为Vue模板（template），CSS放入style scoped
4. 将JS逻辑转为Composition API（ref/reactive/computed/watch）
5. 集成Ant Design Vue组件替代原生控件
6. 接入系统状态（用户信息、权限、主题等）

**关键注意点：**
- Babel/SWC 不完全支持 TS 语法 → 避免 `typeof`、泛型标注、非空断言在模板中使用
- 大文件拆分 → 逻辑复杂部分提取到 `utils/` 下的 `.ts` 文件
- 响应式数据 → 确保所有需触发UI更新的变量都用 `ref()` 或 `reactive()`

---

### 方案C：纯新建Vue组件（配置数据提取）

**适用：** 将结构化数据（如字典、参数表、映射关系）封装为独立可查询页面

**实战案例：** 变量字典组件（将55个输入参数+50个中间量的字母↔参数对照字典封装为独立页面）

**文件结构：**
```
src/views/business/calculator/letter-dict/
├── LetterDictMgt.vue          ← 主页面（筛选、搜索、分组折叠、CSV导出）
└── letterDict.config.ts       ← 纯数据配置（字母、paramKey、分组、单位）
```

**配置文件模板（.config.ts）：**
```typescript
export interface DictItem {
  letter: string;       // 字母符号
  paramKey: string;     // 后端字段名
  label: string;        // 中文描述
  unit?: string;        // 单位
  group: string;        // 分组（如STEP1、STEP2...）
  type: 'input' | 'intermediate'; // 类型
}

export const dictItems: DictItem[] = [
  { letter: 'A', paramKey: 'daily_output', label: '日产量', unit: 'kg', group: 'STEP1', type: 'input' },
  // ...
];
```

---

### 菜单注册（所有方案通用）

集成完成后，必须编写菜单SQL让组件在系统中可见：

```sql
-- component字段必须为无.vue后缀的相对路径（相对于views/）
INSERT INTO sys_permission (id, parent_id, name, url, component, is_route, is_leaf, menu_type, sort_no, status, del_flag)
VALUES ('{ID}', '{父菜单ID}', '{菜单名}', '/calculator/letter-dict',
        'business/calculator/letter-dict/LetterDictMgt',  -- ✅ 无.vue后缀
        1, 1, 1, 7, '1', 0);
```

**❗ component字段必须是无后缀的相对路径，否则前端报404/白屏。**

---

### 集成完整流程图

```
① 确定集成方案（A/B/C）
     ↓
② 在归属模块下新建子功能目录
     ↓
③ 创建Vue组件文件（业务语义大驼峰命名）
     ↓
④ 编写菜单注册SQL（幂等脚本）
     ↓
⑤ 执行SQL + 角色授权 + 刷新页面验证
```

### 注意事项

- 新文件必须放在归属模块目录下（如 calculator/ 下）
- 新增功能必须新建文件，禁止修改已有Java/Vue源文件
- iframe方案作为快速原型验证，最终应向单层Vue方案演进
- 菜单 component 字段绝对不能带 `.vue` 后缀
