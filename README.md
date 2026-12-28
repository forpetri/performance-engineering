# MIT 6.172: Performance Engineering of Software Systems

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

本仓库用于系统整理 **MIT 6.172（软件系统性能工程，2020 年秋季课程）** 全套中文 LaTeX / PDF 课程讲义。仓库根目录对应整门课程，每讲或每章独立存放在各自的子目录中。

## 课程简介

- **主讲教师**：Charles E. Leiserson、Jonathan Ragan-Kelley（MIT EECS）
- **课程定位**：围绕“在摩尔定律与登纳德缩放红利终结后，如何通过软件工程充分释放现代硬件算力”展开，系统讲授性能测量与剖析、语言与运行时开销、多级缓存与空间/时间局部性、多核任务并行与 SIMD 向量化等原理与实践。
- **核心技术栈**：C 语言、OpenCilk 任务并行扩展、Clang/LLVM 编译工具链；配合多阶段性能工程项目及工业界志愿者代码评审（MITPOSSE）。
- **视频来源**：YouTube 公开课频道 **Fastcode OSE**（Leiserson 团队维护的性能工程公开课频道）。

## 章节目录与仓库结构

### 已收录章节

| 章节 | 讲次主题 | 目录与交付物 |
|---|---|---|
| 第 01 章 | 引言与方阵乘法性能分析（语言运行时与缓存局部性） | [01-intro-matrix-multiplication](01-intro-matrix-multiplication/)（[TeX](01-intro-matrix-multiplication/01.Introduction_and_matrix_multiplication.tex) / [PDF](01-intro-matrix-multiplication/01.Introduction_and_matrix_multiplication.pdf)） |
| 第 02 章 | 优化工作量的 Bentley 规则（数据结构、逻辑、循环与函数四大类 21 条规则） | [02-bentley-rules-for-optimizing-work](02-bentley-rules-for-optimizing-work/)（[TeX](02-bentley-rules-for-optimizing-work/notes.tex) / [PDF](02-bentley-rules-for-optimizing-work/notes.pdf)） |
| 第 03 章 | 位运算技巧（补码、掩码、无分支归并、德布鲁因序列、并行分治 Popcount 与 n 皇后） | [03-bit-hacks](03-bit-hacks/)（[TeX](03-bit-hacks/notes.tex) / [PDF](03-bit-hacks/notes.pdf)） |
| 第 04 章 | 汇编语言与计算机体系结构（x86-64 ISA、SSE/AVX 向量硬件与 Haswell 超标量流水线） | [04-assembly-language-and-computer-architecture](04-assembly-language-and-computer-architecture/)（[TeX](04-assembly-language-and-computer-architecture/notes.tex) / [PDF](04-assembly-language-and-computer-architecture/notes.pdf)） |
| 第 05 章 | 从 C 语言到汇编（Clang/LLVM IR、SSA 与 phi 节点、语义属性及 Linux x86-64 调用约定） | [05-c-to-assembly](05-c-to-assembly/)（[TeX](05-c-to-assembly/notes.tex) / [PDF](05-c-to-assembly/notes.pdf)） |
| 第 06 章 | 编译器的能力边界（LLVM 优化器 Pass 管道、优化报告、后端魔数除法、Mem2Reg、SROA、函数内联与并行循环优化） | [06-what-compilers-can-and-cannot-do](06-what-compilers-can-and-cannot-do/)（[TeX](06-what-compilers-can-and-cannot-do/notes.tex) / [PDF](06-what-compilers-can-and-cannot-do/notes.pdf)） |
| 第 07 章 | 多核编程（频率墙与 CMP 共享内存、MSI 缓存一致性协议及 Pthreads / Intel TBB / OpenMP / OpenCilk 四大并发平台） | [07-multicore-programming](07-multicore-programming/)（[TeX](07-multicore-programming/notes.tex) / [PDF](07-multicore-programming/notes.pdf)） |
| 第 08 章 | 竞争条件与并行度理论（仙人掌栈、确定性竞争与 Cilksan、追踪 DAG、工作量/跨度定律、Cilkscale 与贪心调度定理） | [08-races-and-parallelism](08-races-and-parallelism/)（[TeX](08-races-and-parallelism/notes.tex) / [PDF](08-races-and-parallelism/notes.pdf)） |
| 第 09 章 | 并行算法分析（上）（`cilk_for` 分治展开、跨度相加律、循环粒度 G 权衡、主方法与含/无临时矩阵分治矩阵乘法） | [09-parallel-algorithms-part-1](09-parallel-algorithms-part-1/)（[TeX](09-parallel-algorithms-part-1/notes.tex) / [PDF](09-parallel-algorithms-part-1/notes.pdf)） |
| 第 10 章 | 并行算法分析（下）（并行归并排序、分治并行归并 `p_merge` 与 3n/4 上界、复杂度类 NC、工作优先原则与代入法证明） | [10-parallel-algorithms-part-2](10-parallel-algorithms-part-2/)（[TeX](10-parallel-algorithms-part-2/notes.tex) / [PDF](10-parallel-algorithms-part-2/notes.pdf)） |
| 第 11 章 | 性能测量与计时（DVFS 噪声、汇总统计与几何平均、`time`/`clock_gettime`/插桩/采样、硬件计数器与 `RDTSC`、回归建模及系统静默化） | [11-measurement-and-timing](11-measurement-and-timing/)（[TeX](11-measurement-and-timing/notes.tex) / [PDF](11-measurement-and-timing/notes.pdf)） |
| 第 12 章 | Cilk 运行时系统（Cheetah 工作窃取架构、工作优先原则、THE 无锁快路径协议、`setjmp` 上下文恢复、全帧树与延续窃取） | [12-cilk-runtime-system](12-cilk-runtime-system/)（[TeX](12-cilk-runtime-system/notes.tex) / [PDF](12-cilk-runtime-system/notes.pdf)） |
| 第 13 章 | 动态存储分配（栈、位图与定长空闲链表、按页抗外部碎片、分箱空闲链表 `O(M lg M)` 与 6-竞争比、引用计数、标记-清除与停止-复制 GC） | [13-storage-allocation](13-storage-allocation/)（[TeX](13-storage-allocation/notes.tex) / [PDF](13-storage-allocation/notes.pdf)） |
| 第 14 章 | 并行存储分配（`mmap`/页表/TLB、仙人掌栈与 `P^(1/3) n^2` 空间紧界、内存漂移与伪共享、Hoard 超级块膨胀界及 `jemalloc`/`SuperMalloc`） | [14-parallel-storage-allocation](14-parallel-storage-allocation/)（[TeX](14-parallel-storage-allocation/notes.tex) / [PDF](14-parallel-storage-allocation/notes.pdf)） |
| 第 15 章 | 缓存与缓存高效算法（多核缓存层次与相联度、子矩阵冲突缺失、理想缓存与 LRU/段/高缓存引理、分块与缓存无关递归矩阵乘法及并行 Cilk 缓存定理） | [15-caching-and-cache-efficient-algorithms](15-caching-and-cache-efficient-algorithms/)（[TeX](15-caching-and-cache-efficient-algorithms/notes.tex) / [PDF](15-caching-and-cache-efficient-algorithms/notes.pdf)） |
| 第 16 章 | 缓存无关算法实战（热扩散有限差分三点模板、时空梯形分解与 `O(NT/(BM))` 最优界、并行 V 型/楔形切割、四大加速障碍诊断与 Funnelsort） | [16-cache-oblivious-algorithms](16-cache-oblivious-algorithms/)（[TeX](16-cache-oblivious-algorithms/notes.tex) / [PDF](16-cache-oblivious-algorithms/notes.pdf)） |
| 第 17 章 | 非确定性并行编程（黄金/白银法则、互斥锁 x86 自旋/让出/竞争式实现、确定性/数据/良性竞争、死锁/锁护航/锁争用与事务内存算法 L） | [17-nondeterministic-parallel-programming](17-nondeterministic-parallel-programming/)（[TeX](17-nondeterministic-parallel-programming/notes.tex) / [PDF](17-nondeterministic-parallel-programming/notes.pdf)） |
| 第 18 章 | 无锁同步与内存一致性模型（顺序一致性与 Peterson 算法、写缓冲与 x86-64 TSO、内存屏障与 C11 原子模型、CAS 无锁栈及 ABA 问题） | [18-synchronization-without-locks](18-synchronization-without-locks/)（[TeX](18-synchronization-without-locks/notes.tex) / [PDF](18-synchronization-without-locks/notes.pdf)） |
| 第 19 章 | 网络系统性能优化（零拷贝与异步套接字、Wireshark/TCP/TLS 握手、Akamai 两级 DNS 与 Split-TCP 及微波/低轨卫星光速互联网） | [19-performance-of-networked-systems](19-performance-of-networked-systems/)（[TeX](19-performance-of-networked-systems/notes.tex) / [PDF](19-performance-of-networked-systems/notes.pdf)） |
| 第 20 章 | Leiserchess 综合项目剖析（激光导电与 FEN、UCI/Autotester 实测、16×16 棋盘与 28-bit 着法、`LCOVERAGE` 80% 热点、Alpha-Beta/Scout 与串行 10 倍优化） | [20-capstone-project-leiserchess-description](20-capstone-project-leiserchess-description/)（[TeX](20-capstone-project-leiserchess-description/notes.tex) / [PDF](20-capstone-project-leiserchess-description/notes.pdf)） |
| 第 21 章 | 推测并行与计算机博弈搜索（分治短路 `p_find` 与单调无栅栏、Negamax 与 `[KM75]` 定理、YSW `[FMMV89]` 跨度分析、Jamboree `[K94]` 零窗并行与三大共享表竞争治理） | [21-speculative-parallelism](21-speculative-parallelism/)（[TeX](21-speculative-parallelism/notes.tex) / [PDF](21-speculative-parallelism/notes.pdf)） |


### 目录布局

```text
Notebook/                                      # 仓库根目录（整门课程）
├── .gitignore                                 # 全局忽略规则（屏蔽 Cookie、视频、抽帧与编译中间产物）
├── LICENSE                                    # CC BY-NC-SA 4.0 协议全文
├── README.md                                  # 课程总览、版权声明与仓库维护指南
└── <NN-short-topic>/                          # 各章独立目录（如 01-intro-matrix-multiplication/）
    ├── notes.tex                              # 讲义 LaTeX 源码（第 01 章为 01.Introduction_and_matrix_multiplication.tex）
    ├── notes.pdf                              # 编译生成的讲义 PDF（第 01 章同名 .pdf）
    ├── cover.jpg                              # 章节封面图
    └── figures/
        └── fig_*.jpg                          # 经版面裁剪与核验的课件插图
```

> **章节命名约定**：每章目录统一采用 `NN-short-topic`（两位补零序号 + 全小写 `kebab-case` 短横线连接，无空格），例如 `01-intro-matrix-multiplication`、`02-bentley-rules-for-optimizing-work`，便于跨平台脚本、Git 与终端按章节顺序排列。

---

## 本地编译与维护说明

以下命令均在**仓库根目录**的 PowerShell 中执行。先设置课程仓库、技能脚本与目标章节变量（以下以第 01 章为例，操作其他章节时仅需替换 `$LECTURE_DIR` 与 `$TEX_BASE`）：

```powershell
$env:PYTHONUTF8 = "1"
$env:NOTEBOOK_ROOT = if ($env:NOTEBOOK_ROOT) { $env:NOTEBOOK_ROOT } else { (Get-Location).Path }
$env:LECTURE_SKILL_ASSETS = if ($env:LECTURE_SKILL_ASSETS) { $env:LECTURE_SKILL_ASSETS } else { "$env:USERPROFILE\.agents\skills\lecture-to-notes\assets" }

# 指定当前要操作的目标章节（按需修改）
$LECTURE_DIR = "01-intro-matrix-multiplication"
$TEX_BASE = "01.Introduction_and_matrix_multiplication"
```

### 一、修改章节 `.tex` 后重编译 PDF

仓库保留了各章节的 `.tex` 源码、`cover.jpg` 与 `figures/`，在任意已安装 **XeLaTeX**（如 MiKTeX / TeX Live，含 `ctex`、`tcolorbox` 等宏包）的环境中都可以直接重编译任意章节。

#### 1. 两轮 XeLaTeX 编译

切入目标章节目录并连续执行两轮 `xelatex`（第二轮用于刷新目录与交叉引用），完成后自动返回仓库根目录：

```powershell
Push-Location "$env:NOTEBOOK_ROOT\$LECTURE_DIR"
xelatex -interaction=nonstopmode "$TEX_BASE.tex"
xelatex -interaction=nonstopmode "$TEX_BASE.tex"
Pop-Location
```

#### 2. 自动化门禁校验（可选，改过数值或图注时推荐）

若修改了章节正文、公式、图表或时间脚注，且本地保留了该章的 `lecture_profile.json`、`figure_manifest.tsv`、`numerical_claims.tsv` 等台账文件，可在仓库根目录运行校验脚本：

```powershell
# 若修改了正文数值，先刷新该章 numerical_claims.tsv 的核对状态
python "$env:LECTURE_SKILL_ASSETS\extract_claims.py" check `
  "$env:NOTEBOOK_ROOT\$LECTURE_DIR\numerical_claims.tsv" `
  "$env:NOTEBOOK_ROOT\$LECTURE_DIR\$TEX_BASE.tex" --write

# 运行全项门禁检查
python "$env:LECTURE_SKILL_ASSETS\verify_notes.py" `
  --workdir "$env:NOTEBOOK_ROOT\$LECTURE_DIR" `
  --tex "$TEX_BASE.tex" `
  --log "$TEX_BASE.log" `
  --pdf "$TEX_BASE.pdf" --overfull-pt 10
```

---

### 二、单章重跑与整库缓存管理

#### 1. 局部重跑（复用章节本地缓存，推荐）

各章节目录下已被 `.gitignore` 忽略的 `video.mp4`、`frames/`、`audio_corrected.srt`、`layout.json`、`frame_scores.json` 等中间产物会继续留在本地磁盘。需要为某一章重选配图、调整裁剪或重写讲义时，无需重新下载视频与抽帧，只需指定目标章节目录：

> 跳过下载与抽帧，基于 `<章节目录>` 现有的 `audio_corrected.srt` 和 `frames/` 重新生成讲义。

#### 2. 彻底重跑某一章

若某章原字幕或视频流有问题需要从头采集：
1. 若曾手工修改过该章 `.tex`，先将原 `.tex` 备份；
2. 新建一个干净的临时工作目录，或清空目标章节目录下的本地缓存（`video.mp4`、`frames/`、`review/`、`*.srt`、`*.json`、`*.tsv`）；
3. 确认仓库根目录的 `cookie.txt` 未过期（若 YouTube 提示机器人验证，用浏览器扩展重新导出 Netscape 格式或请求头 `Cookie:` 覆盖根目录 `cookie.txt`）；
4. 重新执行 `/lecture-to-notes <该章视频URL>`。

#### 3. 清理本地大体积缓存

`.gitignore` 已保证原始视频和抽帧不会进入 Git；若本地磁盘空间紧张，可对**指定章节**或**整门课程仓库**执行预览与清理（建议先运行 `--dry-run` 确认清单）：

```powershell
# 预览整门课程下所有章节将被清理的缓存文件（不删除任何文件）
python "$env:LECTURE_SKILL_ASSETS\clean_artifacts.py" "$env:NOTEBOOK_ROOT" --dry-run

# 仅清理指定章节的缓存（去掉 --dry-run 即实际删除）
python "$env:LECTURE_SKILL_ASSETS\clean_artifacts.py" "$env:NOTEBOOK_ROOT\$LECTURE_DIR" --dry-run
python "$env:LECTURE_SKILL_ASSETS\clean_artifacts.py" "$env:NOTEBOOK_ROOT\$LECTURE_DIR"
```

> **注意**：`clean_artifacts.py` 的默认规则会清理 `cover.jpg`，而各章 `.tex` 封面页引用了该文件。执行真实清理后，如已在 Git 中追踪了 `cover.jpg`，可用 `git checkout -- "*/cover.jpg"` 批量恢复所有章节的封面图（或提前单独保留）。

---

## 许可协议与版权声明

本仓库中的中文课程讲义、整理表格及配套裁剪课件图均基于 **MIT 6.172** 公开课程素材创作，依据原课程所采用的 **[知识共享 署名-非商业性使用-相同方式共享 4.0 国际许可协议（CC BY-NC-SA 4.0）](https://creativecommons.org/licenses/by-nc-sa/4.0/)** 发布，完整法律文本见仓库根目录的 [LICENSE](LICENSE)。

### 协议要素说明（CC BY-NC-SA 4.0）

1. **署名（Attribution / BY）**：
   - **原课程名称**：*MIT 6.172: Performance Engineering of Software Systems*（Fall 2020）
   - **原作者 / 主讲教师**：Charles E. Leiserson、Jonathan Ragan-Kelley
   - **原版权声明**：`© 2008–2020 by the MIT 6.172 Lecturers`
   - **视频来源**：YouTube **Fastcode OSE** 频道（各章视频原始链接与时间区间均保留在对应讲义首页与图表脚注中）
   - **协议链接**：<https://creativecommons.org/licenses/by-nc-sa/4.0/>
2. **修改说明（Indicate Modifications）**：
   - 本仓库内容并非 MIT 官方讲义，而是对英文课程视频与幻灯片画面进行的**非官方中文翻译、结构重构、公式与对比表梳理及局部面板裁剪**；具体章节的增补与归纳已在讲义正文中与原讲者观点加以区分。
3. **非商业性使用（NonCommercial / NC）**：
   - 原课程素材与本仓库衍生讲义仅限学习、研究与非商业性传播，不得用于任何商业用途。
4. **相同方式共享（ShareAlike / SA）与禁止附加限制**：
   - 若基于本仓库的讲义或整理素材进行二次演绎、翻译或再发布，必须继续采用 **CC BY-NC-SA 4.0**（或兼容版本）协议，且不得通过技术手段或附加法律条款限制他人行使该协议赋予的权利。
5. **免责、非背书与第三方素材声明**：
   - 本仓库所有衍生内容按“现状（AS-IS）”提供，不附带任何明示或默示担保；MIT、原课程讲师及 Fastcode OSE 频道均未对本中文衍生笔记作出背书或审定。
   - 原课程幻灯片中引用的第三方数据或配图（如 Stanford CPU DB、Intel IDF 功耗图、Wikimedia Commons 硅晶格图等）仍受各自原来源版权或许可约束。

## 制作说明与致谢

- **制作模型**：Google Gemini 4（通过 Antigravity 执行）
- **制作工作流与脚本**：基于开源 Agent Skill **[ysyecust/lecture-to-notes](https://github.com/ysyecust/lecture-to-notes)**，提供字幕清洗、帧筛选裁剪、三向时间戳核验与 LaTeX 自动化门禁支持。
