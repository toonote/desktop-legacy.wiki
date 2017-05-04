# 架构说明

## 数据流

- state
    - currentNote（带content）
    - currentNotebook
    - notebooks
- getters
    - allNotes（来自notebooks）
    - allNotesWithCategories（来自notebooks）

更新笔记时，需要同时更新 3 处 `state` ，并同步使用`modules/note`和`modules/meta`更新存储。

（对，这个数据流有点恶心，正在准备重构中……）