# PR 审查工具包

一套专业的代码审查命令集合，用于全面的 Pull Request 审查，涵盖代码注释、测试覆盖率、错误处理、类型设计、代码质量和代码简化等方面。

## 概述

本工具包包含 6 个专业审查命令和 1 个综合 PR 审查命令，每个命令专注于代码质量的特定方面。可以单独使用进行针对性审查，也可以组合使用进行全面分析。

## 命令列表

### 1. comment-analyzer（注释分析器）
**关注点**：代码注释的准确性和可维护性

**分析内容：**
- 注释与实际代码的准确性对比
- 文档完整性
- 注释腐化和技术债务
- 误导性或过时的注释

**使用时机：**
- 添加文档后
- 在完成包含注释变更的 PR 之前
- 审查现有注释时

**使用方法：**
```
/comment-analyzer
/comment-analyzer src/components/Button.tsx
/comment-analyzer --all
```

### 2. pr-test-analyzer（PR 测试分析器）
**关注点**：测试覆盖率的质量和完整性

**分析内容：**
- 行为覆盖率 vs 行覆盖率
- 测试覆盖率中的关键缺口
- 测试质量和健壮性
- 边界情况和错误条件

**使用时机：**
- 创建 PR 后
- 添加新功能时
- 验证测试完整性时

**使用方法：**
```
/pr-test-analyzer
/pr-test-analyzer --pr 123
/pr-test-analyzer src/components/
```

### 3. silent-failure-hunter（静默失败检测器）
**关注点**：错误处理和静默失败

**分析内容：**
- catch 块中的静默失败
- 不充分的错误处理
- 不恰当的降级行为
- 缺失的错误日志

**使用时机：**
- 实现错误处理后
- 审查 try/catch 块时
- 在完成包含错误处理的 PR 之前

**使用方法：**
```
/silent-failure-hunter
/silent-failure-hunter src/api/client.ts
/silent-failure-hunter --all
```

### 4. type-design-analyzer（类型设计分析器）
**关注点**：类型设计的质量和不变式

**分析内容：**
- 类型封装性（评分 1-10）
- 不变式表达（评分 1-10）
- 类型实用性（评分 1-10）
- 不变式执行（评分 1-10）

**使用时机：**
- 引入新类型时
- 在创建包含数据模型的 PR 时
- 重构类型设计时

**使用方法：**
```
/type-design-analyzer
/type-design-analyzer src/models/User.ts
/type-design-analyzer --all
```

### 5. code-reviewer（代码审查器）
**关注点**：项目指南的通用代码审查

**分析内容：**
- 项目指南合规性
- 风格违规
- 错误检测
- 代码质量问题

**使用时机：**
- 编写或修改代码后
- 提交更改之前
- 创建 Pull Request 之前

**使用方法：**
```
/code-reviewer
/code-reviewer src/components/Button.tsx
/code-reviewer --staged
```

### 6. code-simplifier（代码简化器）
**关注点**：代码简化和重构

**分析内容：**
- 代码清晰度和可读性
- 不必要的复杂性和嵌套
- 冗余代码和抽象
- 与项目标准的一致性
- 过于紧凑或巧妙的代码

**使用时机：**
- 编写或修改代码后
- 通过代码审查后
- 代码能工作但感觉复杂时

**使用方法：**
```
/code-simplifier
/code-simplifier src/utils/api.ts
/code-simplifier --all
```

**注意**：此命令在改进代码结构和可维护性的同时保留所有功能。

### 7. review-pr（PR 审查）
**关注点**：使用多个专业命令进行综合 PR 审查

**使用方法：**
```
/review-pr                    # 完整审查（默认）
/review-pr tests errors       # 特定方面
/review-pr comments          # 仅审查注释
/review-pr simplify          # 简化代码
/review-pr all parallel       # 并行运行所有审查
```

## 使用模式

### 单独命令使用

使用特定命令进行针对性审查：

```
/code-reviewer                # 通用代码审查
/pr-test-analyzer            # 测试覆盖率分析
/silent-failure-hunter       # 错误处理审查
/comment-analyzer            # 注释准确性检查
/type-design-analyzer        # 类型设计审查
/code-simplifier             # 代码简化
```

### 综合 PR 审查

进行全面 PR 审查时，使用主审查命令：

```
/review-pr                   # 运行所有适用的审查
/review-pr tests errors     # 审查特定方面
/review-pr all parallel     # 并行运行所有审查
```

### 工作流集成

**提交前：**
```
1. 编写代码
2. 运行：/review-pr code errors
3. 修复所有关键问题
4. 提交
```

**创建 PR 前：**
```
1. 暂存所有更改
2. 运行：/review-pr all
3. 处理所有关键和重要问题
4. 再次运行特定审查以验证
5. 创建 PR
```

**PR 反馈后：**
```
1. 进行请求的更改
2. 根据反馈运行针对性审查
3. 验证问题已解决
4. 推送更新
```

## 安装

### 适用于 Cursor IDE

1. 将 `.cursor/commands/` 目录复制到项目根目录
2. 或者将本仓库克隆到项目中
3. 命令将在 Cursor 的命令面板中可用

**目录结构：**
```
your-project/
  └── .cursor/
      └── commands/
          ├── review-pr.md
          ├── code-reviewer.md
          ├── code-simplifier.md
          ├── comment-analyzer.md
          ├── pr-test-analyzer.md
          ├── silent-failure-hunter.md
          └── type-design-analyzer.md
```

## 命令详情

### 置信度评分

命令为其发现提供置信度评分：

**comment-analyzer**：以高置信度识别准确性检查中的问题

**pr-test-analyzer**：对测试缺口评分 1-10（10 = 关键，必须添加）

**silent-failure-hunter**：标记错误处理问题的严重程度（关键、高、中）

**type-design-analyzer**：在 1-10 分制上对 4 个维度进行评分

**code-reviewer**：对问题评分 0-100（91-100 = 关键）

**code-simplifier**：识别复杂性并建议简化方案

### 输出格式

所有命令都提供结构化、可操作的输出：
- 清晰的问题识别
- 具体的文件和行引用
- 解释为什么这是问题
- 改进建议
- 按严重程度排序

## 最佳实践

### 何时使用每个命令

**提交前：**
- code-reviewer（通用质量）
- silent-failure-hunter（如果更改了错误处理）

**创建 PR 前：**
- pr-test-analyzer（测试覆盖率检查）
- comment-analyzer（如果添加/修改了注释）
- type-design-analyzer（如果添加/修改了类型）
- code-reviewer（最终检查）

**通过审查后：**
- code-simplifier（提高清晰度和可维护性）

**PR 审查期间：**
- 针对提出的具体问题使用任何命令
- 修复后进行针对性重新审查

### 运行多个命令

可以顺序运行多个命令或使用综合审查命令：

**综合审查：**
```
/review-pr all              # 顺序运行所有适用的审查
/review-pr all parallel     # 并行运行所有审查
```

**针对性审查：**
```
/review-pr tests errors     # 运行特定的审查命令
```

## 提示

- **尽早运行**：在创建 PR 之前运行，而不是之后
- **关注更改**：命令默认分析 git diff
- **优先处理关键问题**：先修复高优先级问题，再处理低优先级
- **修复后重新运行**：验证问题已解决
- **使用特定命令**：当知道关注点时，针对特定方面

## 故障排除

### 命令不可用

**问题**：命令未出现在 Cursor 的命令面板中

**解决方案：**
- 确保项目根目录中存在 `.cursor/commands/` 目录
- 检查命令文件是否为带有 frontmatter 的有效 Markdown
- 如需要，重启 Cursor IDE

### 命令分析错误的文件

**问题**：命令审查了太多或错误的文件

**解决方案：**
- 在参数中指定要关注的文件
- 引用 PR 编号或分支
- 提及"最近的更改"或"git diff"

## 工作流集成

本工具包可与以下工具很好地配合使用：
- **构建验证器**：在审查前运行构建/测试
- **项目特定规则**：与您的 `.cursorrules` 文件结合使用
- **Git 钩子**：集成到 pre-commit 或 pre-push 钩子中

**推荐工作流：**
1. 编写代码 → `/code-reviewer`
2. 修复问题 → `/silent-failure-hunter`（如果涉及错误处理）
3. 添加测试 → `/pr-test-analyzer`
4. 编写文档 → `/comment-analyzer`
5. 审查通过 → `/code-simplifier`（优化）
6. 创建 PR → `/review-pr all`

## 贡献

发现问题或有建议？这些命令在以下位置维护：
- 项目命令：项目中的 `.cursor/commands/` 目录
- 您可以通过编辑 Markdown 文件来自定义命令

## 许可证

MIT

## 作者

Daisy (daisy@anthropic.com)

---

**快速开始**：使用 `/review-pr` 进行综合审查，或使用单独的命令进行针对性分析！
