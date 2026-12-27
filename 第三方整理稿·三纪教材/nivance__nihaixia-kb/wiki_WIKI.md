<!-- id: 37491 | repo: nivance/nihaixia-kb | path: wiki/WIKI.md | source: GitHub nivance/nihaixia-kb · wiki/WIKI.md | chars: 233 | typ: 第三方整理稿·知识库原始文档 -->
<!-- 第三方整理稿，is_nihaixia=false，非倪海厦原创 -->
# 维基维护工具

> 维基维护辅助工具和检查清单

## 统计查询

### 按类型统计

```bash
grep -r "^type:" . --include="*.md" | sed 's/.*type: //' | sort | uniq -c | sort -rn
```

---

## 维护记录

| 日期 | 操作 | 备注 |
|------|------|------|
| 2026-05-12 | 知识库重构 | 建立维基双层架构 |
