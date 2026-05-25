# Jeecg-Expert 技能说明书

> **技能名称**：jeecg-expert  
> **技能定位**：Jeecg-Boot 全栈开发专家团队，自动应用  
> **安装位置**：`~/.qoder/skills/jeecg-expert/SKILL.md`

---

## 一、技能简介

jeecg-expert 是一个内置了 **4 个专家角色** 的智能助手技能，专门为 SmartFactory-Jeecg 项目服务。每当你在这个项目中进行任何开发任务时，它会自动激活，确保代码符合项目既定的命名规范、目录结构和开发流程。

**团队构成：**

| 角色 | 职责 |
|------|------|
| 🔧 后端架构师 | Spring Boot 3.5.5 / MyBatis-Plus 3.5.12 / 代码生成器 |
| 🎨 前端工程师 | Vue 3.5 + Ant Design Vue 4.2 + Vite 6.3 + TypeScript |
| 🗄️ DBA | MySQL 5.7+ 表设计 / 索引优化 / Flyway 迁移 |
| 🚀 DevOps | Docker 部署 / 菜单权限配置 / 环境管理 |

---

## 二、技能覆盖的能力领域

### 2.1 新建 CRUD 模块（全栈流程）
说一句「帮我新建一个 XX 管理模块」，技能会按照标准 9 步流程自动执行：
```
建表SQL → Entity → Mapper → Service → Controller → 前端API → Vue页面 → 菜单注册 → 权限授权
```

### 2.2 外部组件集成（3 种方案）
| 方案 | 适用场景 | 示例 |
|------|---------|------|
| A: iframe 嵌入 | 大型 HTML、第三方库 | 物流计算器 4842 行 HTML 集成 |
| B: 单层 Vue 化 | 长期维护页、需系统交互 | 计算器从 iframe 升级为 Vue SFC |
| C: 纯新建组件 | 结构化数据变独立页面 | 变量字典 (55 个输入参数 + 50 个中间量) |

### 2.3 菜单权限配置
自动生成幂等 SQL 脚本，包含菜单注入 + admin 角色授权，支持跨菜单一级菜单挂载。

### 2.4 文件上传 / Excel 导入导出 / 字典配置 / 定时任务 等高级功能
详见 [reference.md](./reference.md)。

---

## 三、核心三件套：一定要知道的命名规则

整个项目遵循 **三级命名体系**，文件中所有命名必须一致：

```
数据库表：  tb_{模块}_{实体}           → tb_calc_formula
SQL 文件：  tb_{模块}_{实体}.sql       → tb_calc_formula.sql
Java 类：   {模块前缀}{实体}{类型}     → CalcFormulaController
Vue 页面：  {子功能目录}/{业务名}.vue  → solution-mgt/SolutionList.vue
```

### 模块代号速查（你负责的所有模块）

| 代号 | 一级菜单 | 表前缀 | Java 前缀 | 前端目录 |
|------|---------|--------|----------|----------|
| `calc` | 物流测算 | `tb_calc_` | `Calc` | `calculator/` |
| `project` | 项目管理 | `tb_project_` | `Project` | `project/` |
| `process` | 工艺模板 | `tb_process_` | `Process` | `process-template/` |
| `craft` | 工艺管理 | `tb_craft_` | `Craft` | `craftProperty/` |
| `device` | 设备管理 | `tb_device_` | `Device` | `device/` |
| `room` | 房间管理 | `tb_room_` | `Room` | `room/` |
| `alarm` | 报警看板 | `tb_alarm_` | `Alarm` | `alarmBoard/` |
| `yield` | 收率管理 | `tb_yield_` | `Yield` | `yieldRates/` |
| `pkg` | 包装材料 | `tb_pkg_` | `Pkg` | `packagingMaterial/` |

---

## 四、新建页面必须遵守的入口流程

每新增一个前端页面，技能会严格按以下三步操作：

```
① 确定归属的一级菜单模块
   例: 「公式管理」→ 归属 calculator/

② 在模块下新建子功能目录（连字符，贴近中文菜单名）
   src/views/business/calculator/formula-mgt/

③ 在目录内创建文件（大驼峰，业务语义明确）
   FormulaList.vue       ← ✅ 有业务含义
   formula.api.ts        ← ✅ API 接口
   formula.data.ts       ← ✅ 表格配置
```

> ❌ 禁止使用 `index.vue`、`list.vue` 等泛化名称  
> ❌ 禁止直接在模块根目录堆放 Vue 文件  
> ❌ 禁止跨模块操作（不在自己负责的模块目录外新建文件）

---

## 五、SQL 文件专项规范

### 5.1 命名规则

| 用途 | 格式 | 示例 |
|------|------|------|
| 建表脚本 | `tb_{模块}_{实体}.sql` | `tb_calc_formula.sql` |
| 菜单初始化 | `tb_{模块}_{实体}_menu.sql` | `tb_calc_formula_menu.sql` |
| 测试数据 | `tb_{模块}_{实体}_test_data.sql` | `tb_calc_test_data.sql` |
| 迁移/重命名 | `tb_{模块}_rename_tables.sql` | `tb_calc_rename_tables.sql` |
| Flyway 版本 | `V{日期}_1__{描述}.sql` | `V20260211_1__alter_table_room_add_xxx.sql` |

### 5.2 存放位置

| 场景 | 路径 |
|------|------|
| 独立建表/菜单/测试数据 | 项目根目录 `d:\jeecg-smart-1\` |
| Flyway 迁移 | `smartfactory-api/db/` |
| 代码生成菜单 | 对应后端模块的 `vue3/` 目录 |

---

## 六、菜单注册快速模板

```sql
-- 幂等脚本：先删后插
DELETE FROM sys_permission WHERE id IN ('{子菜单ID}');

INSERT INTO sys_permission (id, parent_id, name, url, component, is_route, is_leaf, menu_type, sort_no, status, del_flag)
VALUES ('{子菜单ID}', '{父菜单ID}', '{菜单名}', '/{路径}',
        'business/{模块}/{子目录}/{Vue文件名}',  -- ⚠️ 必须无 .vue 后缀
        1, 1, 1, {排序号}, '1', 0);

-- 授权 admin 角色
INSERT INTO sys_role_permission (id, role_id, permission_id)
SELECT REPLACE(UUID(), '-', ''), 'f6817f48af4fb3af11b9e8bf182', '{子菜单ID}'
FROM DUAL WHERE NOT EXISTS (
  SELECT 1 FROM sys_role_permission
  WHERE role_id = 'f6817f48af4fb3af11b9e8bf182' AND permission_id = '{子菜单ID}'
);
```

---

## 七、常见坑位速查

| 现象 | 根因 | 解决 |
|------|------|------|
| 点删除没反应 | @TableLogic 机制 | 检查 `del_flag` 字段，实际是 UPDATE |
| 菜单不显示 | 权限未授权 | 检查 `sys_permission.status='1'` 和 `sys_role_permission` |
| 菜单点了白屏 | component 路径错误 | component 字段不能带 `.vue` 后缀 |
| 接口 404 | 路径或模块未扫描 | 检查 `@RequestMapping` 和 `@ComponentScan` |
| 分页返回全量 | 没用 Page 对象 | Controller 用 `Page<Entity> page = new Page<>(pageNo, pageSize)` |

---

## 八、端到端对照（以物流测算-方案管理为例）

| 层级 | 文件名 | 说明 |
|------|--------|------|
| 数据库表 | `tb_calc_solution` | 方案快照表 |
| SQL 建表 | `tb_calc_solution.sql` | 项目根目录 |
| Java Entity | `CalcSolution.java` | `@TableName("tb_calc_solution")` |
| Java Mapper | `CalcSolutionMapper.java` | 继承 `BaseMapper` |
| Java Service | `ICalcSolutionService.java` | 继承 `IService` |
| Java Controller | `CalcSolutionController.java` | `@RequestMapping("/calculator/solution")` |
| Vue 页面 | `calc-solution-mgt/SolutionMgt.vue` | `src/views/business/calculator/` |
| API 接口 | `calc-solution.api.ts` | `calculator/api/` |
| 菜单SQL | `tb_calc_solution_menu.sql` | 幂等脚本，含 admin 授权 |

---

## 九、配套参考文件

| 文件 | 内容 |
|------|------|
| [SKILL.md](file:///c:/Users/78703/.qoder/skills/jeecg-expert/SKILL.md) | 主规范文件（代码模板 + 命名 + 流程） |
| [reference.md](file:///c:/Users/78703/.qoder/skills/jeecg-expert/reference.md) | 高级参考（主子表、字典、导入导出、权限控制） |
| [命名规范总表.md](file:///d:/jeecg-smart-1/命名规范总表.md) | 项目原始命名规范文档 |
| [命名规范详解.md](file:///d:/jeecg-smart-1/命名规范详解.md) | 命名逐词解释（v2.0 全模块） |
