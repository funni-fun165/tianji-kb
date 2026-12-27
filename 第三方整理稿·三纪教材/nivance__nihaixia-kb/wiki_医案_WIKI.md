<!-- id: 39407 | repo: nivance/nihaixia-kb | path: wiki/医案/WIKI.md | source: GitHub nivance/nihaixia-kb · wiki/医案/WIKI.md | chars: 422 | typ: 第三方整理稿·知识库原始文档 -->
<!-- 第三方整理稿，is_nihaixia=false，非倪海厦原创 -->
# wiki

> 维基维护辅助工具和检查清单

## 统计查询

### 按类型统计页面数量

```
grep -r "^type:" . --include="*.md" | sed 's/.*type: //' | sort | uniq -c | sort -rn
```

### 按标签统计页面数量

```
grep -r "^tags:" . --include="*.md" | sed 's/.*tags: \[\([^]]*\)\].*/\1/' | tr ',' '\n' | sed 's/^ *//' | sort | uniq -c | sort -rn
```

---

## 维护记录

| 日期 | 操作 | 备注 |
|------|------|------|
| 2026-04-26 | 补充病人011~030维基知识页面 | 创建症状51、病机17、治法15、方剂11、药物35、穴位24 |
