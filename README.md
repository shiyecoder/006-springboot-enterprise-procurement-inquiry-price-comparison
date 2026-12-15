# 企业采购询价比价与审批管理系统

**项目编号** `006`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 006，企业采购询价比价与审批管理系统」。具体材料以回复为准。

## 项目简介

系统用于企业从部门采购需求到询价、供应商报价、比价、审批、生成采购单和到货验收的流程管理。

#### 适用角色

- **需求申请人**　提交物料、数量、预算、需求日期和用途。
- **部门负责人**　审核必要性、预算和需求优先级。
- **采购专员**　归并需求、发布询价、录入报价、制作比价单和采购单。
- **审批人**　按金额审批定标结果和采购单。
- **仓管/验收人**　登记到货、检验结果和退货情况。

#### 核心功能

**需求与询价**

维护物料分类、编码、名称、规格、单位和参考价。需求单可包含多个明细，部门审批后由采购专员合并或拆分为询价单。询价单选择至少两家供应商，设置报价截止时间、税率、交货要求和附件。采购专员录入含税单价、交期、账期、质保和备注，截止后锁定报价。

**比价与定标**

比价表横向对比各供应商总价、交期、付款条件和历史评级。支持最低价、综合评分和人工选择，非最低价中标必须填写原因。定标可按明细分配给不同供应商，系统校验数量不超过需求。根据金额区间选择审批人，审批通过后生成一张或多张采购单。

**业务闭环**

- **需求**　草稿→待部门审批→待采购→已询价→已完成。
- **询价**　草稿→报价中→待比价→待审批→已定标/已作废。
- **采购单**　待下单→执行中→部分到货→待结单→已完成。
- 任何取消、作废或数量变更都必须填写原因并保留关联关系。

普通业务人员仅查看本人创建、本人负责或被明确共享的数据。部门负责人查看本部门范围。管理员按授权组织范围查看。

除报价总额外，系统将交付周期、历史质量、售后响应和付款条件统一标准化后计算综合得分。比价页同时显示最低价方案与综合最优方案，定标人偏离建议结果时必须填写说明。

图表颜色从主色、辅助色、强调色和中性灰派生，同一含义在不同页面保持一致。状态不能只靠颜色表达，必须同时显示中文标签或图标。

**关键页面设计**

- **供应商报价台**　顶部展示编号、状态和负责人，中部使用分组信息，底部用时间轴呈现审批、执行和异常记录。
- **综合比价矩阵**　单独呈现“可解释的综合比价”的输入依据、计算结果、等级说明和人工调整记录，不能只显示一个分数。

接口统一返回业务码、提示信息、数据和请求编号。分页接口返回总数、页码、每页条数和数据列表。金额、数量、评分等重要值均由后端校验和计算。

#### 业务流程与规则

- **主流程**　需求申请→预算审批→发布询价→供应商报价→比价定标→采购完成。

#### 系统设计

**技术要求**

Excel 报价附件、验收图片和采购单扫描件必须通过文件上传。金额使用 DECIMAL 保存，所有金额计算由后端完成并校验。

#### 可演示的业务场景

**采购单与验收**

采购单管理供应商、明细、税额、交货日期、联系人和执行状态。支持分批到货，验收人登记合格数、不合格数、原因和图片。未足额交付的明细保持待到货，不合格数可转为退货记录。全部明细完成后申请结单，由采购专员确认关闭。

**统计与验收**

图表包含采购金额趋势、品类占比、部门需求、供应商中标率、节约金额和到货及时率。验收覆盖需求合并/拆分、多家报价、非最低价理由、金额审批、分批到货、退货和重复提交防护。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/006/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/006/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/006/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/006/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/006/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/006/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/006/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/006/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/006/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/006/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/006/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/006/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/006/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/006/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/006/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/006/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/006/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/006/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/006/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/006/10.jpg)

### 功能要点

- 需求与询价

- 比价与定标

- 采购单与验收

### 演示视频

原项目包含演示视频。联系时发送「领取项目 006」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
