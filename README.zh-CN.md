# 校园计价系统

[English](README.md)

校园计价系统面向高校实训中心，把图纸上传、机加工询价、机床可用时段和加工工单串成一套流程。申请教师提交加工需求，管理员审图核价和派工，加工老师查看任务并回报工时和结果。

![报价工作台实跑截图](media/02-quotation.png)

- **图纸和参数**支持同一工件的 3D 模型与 2D 图纸切换，可设置材料、数量、表面处理和公差。
- **试算和核价**按材料、装夹与占机时间等分项试算，管理员审图后发出最终账单。
- **模型检查**支持 STEP 模型旋转、尺寸标注和双模型对比，显示多余材料与缺失材料的差异体积。
- **加工跟踪**记录派工、完工回报和验收。新动态可以跳转到对应消息或进度。管理员可导出工单概览、逐件明细和过程记录。

运行画面取自 Docker 版，使用独立的演示账号和合成样件。[登录页](media/01-sign-in.png) · [加工参数](media/03-machining-options.png) · [模型对比](media/04-model-comparison.png) · [管理员工作台](media/05-order-desk.png) · [教师工单](media/06-teacher-work-order.png) · [三维预览操作录屏](media/07-preview-walkthrough.webm?raw=1)

前端采用 Vue 3、Vite 和 Three.js，后端采用 FastAPI 和 SQLAlchemy。Docker 演示使用 SQLite 和本地附件存储。试算根据几何和配置费率估计加工时间，最终价格经管理员复核。

本应用为闭源项目。公开仓库提供项目说明、演示截图和[少量 Excel 导出代码节选](examples/report_cell_formatting.py)。应用与代码节选 © huozhiyizhi67，保留所有权利。
