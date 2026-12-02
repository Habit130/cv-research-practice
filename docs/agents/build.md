# Build and Verification

没有仓库级 build、lint、test、typecheck 或 packaging 命令。不要发明命令，也不要为文档维护启动训练。文档变更核对 Markdown 引用、路径、术语，以及与 [CONTEXT.md](../../CONTEXT.md) 和[相关 ADR](../adr/README.md) 的一致性。任务代码在对应上游实现与实际环境中检查；CPU 检查不得写成 MPS/CUDA 验证。

## Report build and product smoke

[作者报告编译说明](../../example/report/README.md)列出源码、宏包、字体与已知字体警告。在仓库根目录使用带 XeLaTeX 和 latexmk 的 TeX Live 或 MacTeX；读取页数还需要 Poppler 的 pdfinfo。验证时使用对应提交的新临时 worktree，因为复制步骤会覆盖该 worktree 内的报告。

```sh
mkdir -p example/report/build
latexmk -norc -xelatex -interaction=nonstopmode -halt-on-error \
  -synctex=1 -outdir=example/report/build example/report/main.tex
cp example/report/build/main.pdf example/report/report.pdf
pdfinfo example/report/report.pdf
```

Initialize 前在提交 `dd27de016684aeffa270c2bbb3b4469c485ea021` 验证：建目录、编译、复制和读取 PDF 四步均成功，pdfinfo 报告两页。合并后在确切的 squash commit 上重新执行；每步成功且 PDF 可读取、为两页才通过。此项只验证报告构建。

## CI

- **governance-gate**：面向 main 的 PR 打开、编辑、推送或重新打开时运行，无路径筛选；从 Initialize 合并后的首个 PR 起是唯一 required check。它检查治理要求，不运行上述报告命令。
- **merge-watch**：main 收到 push 或该分支其他 workflow 运行结束时审计治理结果，无路径筛选，不是 required check。
- 默认分支没有产品构建或测试 job；两项治理 workflow 均不提供 product smoke。

## Actions secrets

两个 workflow 仅使用 GitHub 自动签发的运行令牌，无需配置 Actions secret。
