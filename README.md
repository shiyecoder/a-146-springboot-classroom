# 基于SpringBoot+Vue的智能课堂互动系统的设计与实现

**项目编号** `A-146`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-146，基于SpringBoot+Vue的智能课堂互动系统的设计与实现」。具体材料以回复为准。

## 项目简介

**项目名称**　基于Spring Boot的智能课堂互动系统。

**技术栈**　后端 Spring Boot + MyBatis + MySQL，前端 Vue 3 + Element Plus。

**角色**　管理员(admin)、教师(teacher)、学生(student)。

后端由 AssignmentSubmitController、GradeController 承载，对应前端页面 1 个。

#### 适用角色

- 角色列表表格，展示角色名称、角色标识、描述、状态、创建时间。

#### 核心功能

用户登录（支持管理员、教师、学生）。

**管理员功能**

- **用户管理**　查看、添加、编辑、删除系统用户，分配角色。
- **角色管理**　创建、编辑、删除角色，为角色分配菜单权限。
- **菜单管理**　管理系统菜单（树形结构），支持增删改查（对外隐藏）。
- **首页仪表盘**　5-7个统计图表（用户统计、课程统计、作业提交率、考勤率、成绩分布、活跃度趋势、资源上传统计）。

**教师端功能**

- **课程管理**　创建、编辑、删除课程，上传课程封面。
- **课堂管理**　创建、管理和重新发起课堂。
- **学生管理**　添加、编辑和删除学生信息，查看课程学生。
- **作业管理**　创建作业、查看学生提交和评分。
- **考勤管理**　记录和编辑学生出勤状态（出勤/迟到/缺勤/请假）。
- **公告管理**　发布、查看和删除课堂公告。
- **评价管理**　对学生进行多维度评价和评分（课堂表现、学习态度、作业质量、团队协作）。
- **课程资料管理**　上传、管理和下载多种类型的课程资料。
- **成绩管理**　录入、管理和统计学生成绩，提供成绩分布图表。

**学生端功能**

- **作业提交**　查看和提交作业（支持文件上传）。
- **公告查看**　查看所属课程的课堂公告。
- **个人学习计划**　设置学习目标和管理学习任务。
- **课程资料**　查看和下载教师上传的课程资料。
- **成绩查询**　查看个人成绩记录和成绩趋势图表。

**系统特点**

- **教学流程完整**　覆盖课程创建、课堂管理、作业发布与提交、考勤记录、成绩录入、学生评价等完整教学流程。
- **数据可视化**　提供多维度统计图表（用户分布、课程学生数、作业提交率、考勤统计、成绩分布、资源统计），辅助教学决策。

ID、用户名、姓名、角色（标签显示，管理员蓝色/教师绿色/学生橙色）、手机号、邮箱、性别、状态（启用/禁用标签）、创建时间、操作（编辑/删除）。

- **表格字段**　课堂名称、所属课程、教师姓名、状态（未开始黄色/进行中蓝色/已结束灰色）、开始时间、结束时间、操作。

- **表格字段**　学生姓名、课堂名称、课程名称、考勤状态（出勤绿色/迟到橙色/缺勤红色/请假蓝色）、记录时间、操作。

- **表格字段**　计划标题、学习目标、状态（进行中蓝色/已完成绿色）、开始日期、结束日期、创建时间、操作（查看任务/编辑/删除）。

教师为课堂中的学生记录考勤状态，支持出勤(1)、迟到(2)、缺勤(0)、请假(3)四种状态。

- **教师可以对学生进行四个维度的评价**　课堂表现、学习态度、作业质量、团队协作。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

## 界面截图

[![演示视频 00:10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-146/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-146/01.jpg)
[![演示视频 00:12](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-146/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-146/02.jpg)

[![演示视频 01:17](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-146/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-146/03.jpg)
[![演示视频 01:30](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-146/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-146/04.jpg)

[![演示视频 01:43](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-146/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-146/05.jpg)
[![演示视频 01:53](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-146/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-146/06.jpg)

[![演示视频 02:06](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-146/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-146/07.jpg)
[![演示视频 02:29](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-146/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-146/08.jpg)

图片来自演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-146」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
