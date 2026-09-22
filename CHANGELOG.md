# 变更日志

这里记录 SolidWorks Automation Skill 的重要修复、功能和能力变更。

## 2026-09-22

### 修复

- 修复 `scripts/sw_motion.py` 在枚举 `swmotionstudy.tlb` 时缺少 `pathlib.Path` 导入导致的 `NameError`。
- 恢复 `solidworks_health_check` 对 SolidWorks Motion Study 类型库的探测与健康状态返回。

### 验证

- `python scripts/validate_mcp.py`：45 个 MCP 工具正常可见。
- `solidworks_health_check`：`status=ok`，检测到 SolidWorks Revision `34.3.2` 和 `swmotionstudy.tlb`。
