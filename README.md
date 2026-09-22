# 智慧园区日报 PC Web V1

## 功能
- 今日工作台：办公地 / 时间 / 项目 / 对象支持下拉、手输、清除、自学习素材库
- 工作类型、状态、事项、成果、难点、下一步
- 单条工作支持最多 5 张图片附件，浏览器端压缩
- 钉钉模板固定输出：办公地 / 今日工作总结 / 明日工作计划
- 本地规则润色 + DeepSeek 网页辅助
- 日报中心、钉钉提交状态标记
- 历史日报多条件筛选
- 周报 / 月报按项目归并
- 素材库管理
- 工作日 20:00 设置
- JSON 备份 / 恢复
- PC 优先、手机响应式、PWA

## 当前数据
V1 使用浏览器 localStorage。下一阶段接 Supabase 后，PC 与手机共享同一数据库。

## 上传到现有 GitHub / Vercel
1. 解压 ZIP。
2. 将根目录文件上传到现有 `smart-park-daily` GitHub 仓库根目录并覆盖同名文件。
3. Vercel 已绑定 `main` 分支时会自动部署。

## 未来 Supabase 表
`work_items`, `daily_reports`, `projects`, `contacts`, `locations`, `attachments`, `report_templates`, `settings`
